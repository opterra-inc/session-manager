# SCH-01: npm Dependency Audit -- Contextual Vulnerability Classification

## Executive Summary

Clave's dependency tree contains 943 packages. `npm audit` reports **13 vulnerabilities** (1 critical, 9 high, 3 moderate). When classified by runtime context using the lockfile's `dev` flag, the breakdown is:

- **3 runtime vulnerabilities:** simple-git@3.31.1 (CRITICAL -- 2 CVEs), picomatch@2.3.1 (HIGH ReDoS + MODERATE method injection)
- **18 Electron@39.5.2 CVEs:** All LOW or NOT EXPLOITABLE in Clave's architecture (no VideoFrame, no offscreen rendering, no moveToApplicationsFolder, hardcoded webPreferences)
- **10 dev-only vulnerabilities:** Affect build toolchain only; NONE ship in the packaged application

The most significant finding is **simple-git@3.31.1**, a direct production dependency with two command injection CVEs (CVE-2026-28292 CRITICAL CVSS 9.8, CVE-2026-28291 HIGH CVSS 8.1) that **compound Phase 2's finding** of zero-validation git IPC handlers. The combination of "renderer controls all arguments to git operations" (Phase 2) + "simple-git has option-injection bypass" (this finding) creates a concrete exploit chain from renderer to arbitrary command execution via git.

All dev-only vulnerabilities affect the developer's machine during `npm install` and `npm run build`, not end users running the packaged Clave application.

---

## 1. Methodology

**Per D-01:** Full dependency tree audit via `npm audit --json` against npm's advisory database. Deep-dive assessment on 6 security-sensitive packages: node-pty, ssh2, ws, simple-git, electron-updater, shiki.

**Per D-02:** Each vulnerability classified by runtime context using the lockfile's `dev` flag. Vulnerabilities rated in the context of Clave's actual attack surface (sandbox:false, 104 IPC channels, zero input validation), not in isolation.

**Per D-03:** Raw JSON output saved as companion artifact (`04-npm-audit-raw.json`). Human-readable summary tables below.

**Per D-09:** 1.5x severity multiplier from Phase 1 framework applied where the vulnerability is reachable from the renderer via IPC.

**Per D-11:** Cross-references to Phase 2 T1 coverage matrix and Phase 3 findings to demonstrate how dependency vulnerabilities chain with the existing attack surface.

**Classification script:** For each vulnerability, the lockfile `packages` entry was checked for the `dev` boolean flag. Packages with `dev: true` are build/dev-time only and do not ship in the packaged Electron app. Packages without the `dev` flag (or `dev: false`) are runtime dependencies included in the ASAR bundle.

---

## 2. Audit Summary Table

**Per D-03:** Human-readable summary of all 13 npm audit vulnerabilities.

| # | Package | Version | Severity | CVE/Advisory | Runtime Context | Exploitable in Clave? | Compounds Phase 2-3? |
|---|---------|---------|----------|-------------|-----------------|----------------------|----------------------|
| 1 | simple-git | 3.31.1 | CRITICAL | CVE-2026-28292 (GHSA-r275-fr43-pm7q) | RUNTIME | **YES** -- renderer controls git arguments | **YES** -- Phase 2 git handlers |
| 2 | simple-git | 3.31.1 | HIGH | CVE-2026-28291 (GHSA-jcxm-m3jx-f287) | RUNTIME | **YES** -- option-parsing bypass | **YES** -- Phase 2 git handlers |
| 3 | picomatch | 2.3.1 | HIGH | GHSA-c2c7-rcm5-vvqj (ReDoS) | RUNTIME | LOW -- hardcoded globs | No |
| 4 | picomatch | 2.3.1 | MODERATE | GHSA-3v7f-55p6-f55p (method injection) | RUNTIME | LOW -- hardcoded globs | No |
| 5 | picomatch | 4.0.3 | HIGH | GHSA-c2c7-rcm5-vvqj (ReDoS) | DEV-ONLY | NONE -- build-time | No |
| 6 | picomatch | 4.0.3 | MODERATE | GHSA-3v7f-55p6-f55p (method injection) | DEV-ONLY | NONE -- build-time | No |
| 7 | @xmldom/xmldom | 0.8.11 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 8 | flatted | 3.3.3 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 9 | lodash | 4.17.23 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 10 | minimatch | 10.1.2 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 11 | rollup | 4.57.1 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 12 | tar | 7.5.7 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| 13 | vite | 7.3.1 | HIGH | N/A | DEV-ONLY | NONE -- build-time | No |
| -- | ajv | 6.12.6 | MODERATE | N/A | DEV-ONLY | NONE -- build-time | No |
| -- | brace-expansion | 1.1.12 | MODERATE | N/A | DEV-ONLY | NONE -- build-time | No |
| -- | postcss | 8.5.6 | MODERATE | N/A | DEV-ONLY | NONE -- build-time | No |

**Note:** npm audit aggregates the two picomatch installations (2.3.1 RUNTIME + 4.0.3 DEV-ONLY) as one vulnerability entry. The table above separates them by runtime context for accurate classification. Electron's 18 CVEs are counted separately (one npm audit entry, 18 individual advisories) and documented in Section 4 below.

---

## 3. Finding: simple-git@3.31.1 -- CRITICAL (Compounds Phase 2 RCE Surface)

### 3a. Vulnerability Details

simple-git@3.31.1 is a **direct production dependency** (`package.json` line 54: `"simple-git": "^3.31.1"`) with two unpatched CVEs:

| CVE | Title | Severity | CVSS | Affected Range | Fix Version |
|-----|-------|----------|------|----------------|-------------|
| CVE-2026-28292 | blockUnsafeOperationsPlugin bypass via case-insensitive `protocol.allow` config key enables RCE | CRITICAL | 9.8 | >=3.15.0 <3.32.3 | 3.32.3 |
| CVE-2026-28291 | Command execution via option-parsing bypass | HIGH | 8.1 | <3.32.0 | 3.32.0 |

**Latest available version:** 3.36.0 (verified via npm registry)

**Advisory references:**
- GHSA-r275-fr43-pm7q (CVE-2026-28292)
- GHSA-jcxm-m3jx-f287 (CVE-2026-28291)

### 3b. Chain Trace (per D-11)

**Chain 1: git:commit-diff** -- Renderer-controlled `hash` and `filePath` reach `git.raw()`:

```
RENDERER -> window.electronAPI.gitCommitDiff(cwd, hash, filePath)
  -> ipcRenderer.invoke('git:commit-diff', cwd, hash, filePath)
    -> git-handlers.ts:47 -> gitManager.getCommitDiff(cwd, hash, filePath)
      -> git-manager.ts:406 -> git.raw(['diff', `${hash}~1`, hash, '--', filePath])
```

**Chain 2: git:commit-files** -- Renderer-controlled `hash` reaches `git.raw()`:

```
RENDERER -> window.electronAPI.gitCommitFiles(cwd, hash)
  -> ipcRenderer.invoke('git:commit-files', cwd, hash)
    -> git-handlers.ts:44 -> gitManager.getCommitFiles(cwd, hash)
      -> git-manager.ts:374 -> git.raw(['diff-tree', '--no-commit-id', '-r', '--numstat', '--diff-filter=AMDRTC', hash])
      -> git-manager.ts:375 -> git.raw(['diff-tree', '--no-commit-id', '-r', '--name-status', '--diff-filter=AMDRTC', hash])
```

**Chain 3: git:check-ignored** -- Renderer-controlled `paths` array reaches `git.raw()`:

```
RENDERER -> window.electronAPI.gitCheckIgnored(cwd, paths)
  -> ipcRenderer.invoke('git:check-ignored', cwd, paths)
    -> git-handlers.ts:6 -> gitManager.checkIgnored(cwd, paths)
      -> git-manager.ts:315 -> git.raw(['check-ignore', '--no-index', ...paths])
```

**Chain 4: Additional renderer-controlled git operations** -- `git:stage` passes renderer-controlled `files` array to `git.add(files)`, `git:unstage` passes renderer-controlled `files` to `git.raw(['reset', 'HEAD', '--', ...files])`, and `git:discard` passes renderer-controlled file objects to multiple `git.raw()` calls.

**Cross-reference to Phase 2 T1-COVERAGE-MATRIX.md:** 20 of 24 T1 channels (83%) have no effective validation. Git handlers are not in the T1 list (classified T2) but pass renderer-controlled arguments with zero validation to a library with known command injection CVEs.

### 3c. Exploit Scenario

**Scenario 1: Option injection via git:check-ignored paths array**

The `git:check-ignored` handler passes the renderer-controlled `paths` array directly to `git.raw(['check-ignore', '--no-index', ...paths])`. If the renderer supplies paths like `['-c', 'protocol.allow=always', '--', 'dummy']`, these are spread into the raw git command arguments.

Pre-3.32.0, simple-git's incomplete option filtering (CVE-2026-28291) may not block option-like values embedded in array arguments to `raw()`. The `-c` flag is accepted by git globally and could override security-critical configuration.

**Scenario 2: Hash parameter injection via git:commit-diff**

The `hash` parameter in `git:commit-diff` is string-interpolated into `${hash}~1` at git-manager.ts:406. If `hash` contains shell metacharacters or git option prefixes (e.g., `--output=/tmp/exfil`), the unvalidated value reaches git's argument parser.

### 3d. Open Question: Does git.raw() Pass Through Option Filtering?

**Per RESEARCH.md open question 1:** Whether `git.raw()` passes arguments through the same option-filtering logic as helper methods (`.clone()`, `.fetch()`, `.pull()`, `.push()`), or bypasses it entirely.

- **If raw() is filtered:** The CVE-2026-28291 option-parsing bypass is directly relevant -- the incomplete filter in versions <3.32.0 can be circumvented.
- **If raw() is unfiltered:** The CVE is irrelevant because `raw()` was ALWAYS unprotected -- which means ALL `raw()` calls in git-manager.ts were vulnerable to option injection regardless of the CVE. The fix must be at the IPC boundary (input validation), not just the library version.

**Either interpretation results in CRITICAL severity.** The CVE either directly enables exploitation, or its absence means the code was always vulnerable. The root cause is the same: renderer-controlled arguments reach git CLI with zero validation at the IPC boundary.

### 3e. Severity Rating

| Factor | Assessment |
|--------|-----------|
| Base CVE severity | CRITICAL (CVE-2026-28292 CVSS 9.8) |
| 1.5x multiplier applicability | The git operations execute in the main process. The 1.5x multiplier from Phase 1 applies to renderer-originating chains. The chain starts from the renderer via IPC with zero validation, making the end-to-end severity renderer-relevant. |
| Compound risk | Phase 2 documented that git IPC handlers pass renderer-controlled arguments with zero validation. This CVE converts that design gap from "theoretical option injection" to "known exploitable option injection." |
| **Overall** | **HIGH-CRITICAL** -- The compound risk of known CVEs + zero IPC validation is the most actionable finding in this phase. |

### 3f. Remediation

1. **Update simple-git to >=3.32.3** (addresses both CVEs)
2. **Validate renderer-controlled arguments at the IPC boundary in git-handlers.ts** -- the CVE fix does NOT replace the need for input validation. Even with a patched simple-git, the IPC handlers should:
   - Validate `hash` matches a commit hash pattern (`/^[0-9a-f]{4,40}$/i`)
   - Validate `filePath` does not contain option prefixes (`--`)
   - Validate `paths` array elements do not start with `-`
   - Validate `cwd` is an existing directory

---

## 4. Finding: Electron@39.5.2 -- 18 CVEs (LOW in Clave's Context)

**Per D-02:** Rate in context of Clave's actual API usage, not in isolation.

Electron 39.5.2 is flagged with 18 advisories. All are fixed in versions 39.8.0 through 39.8.5. While the raw count is alarming, **none are exploitable in Clave's architecture** because Clave does not use the affected APIs.

### 4a. Per-CVE Exploitability Assessment

| Advisory | Title | Severity | CVSS | Fix | Clave Impact | Rationale |
|----------|-------|----------|------|-----|-------------|-----------|
| GHSA-jfqg-hf23-qpw2 | Context Isolation bypass via contextBridge VideoFrame transfer | HIGH | 8.3 | 39.8.0 | **NOT EXPLOITABLE** | Clave does not pass VideoFrame objects through contextBridge [verified: src/preload/index.ts -- no VideoFrame usage] |
| GHSA-9wfr-w7mm-pc7f | Renderer command-line switch injection via commandLineSwitches webPreference | HIGH | 7.7 | 39.8.0 | **NOT EXPLOITABLE** | Clave uses hardcoded webPreferences at src/main/index.ts:34-37, not constructed from untrusted input |
| GHSA-532v-xpq5-8h95 | Use-after-free in offscreen child window paint callback | HIGH | 8.1 | 39.8.1 | **NOT EXPLOITABLE** | Clave does not use offscreen rendering [verified: no offscreen references in codebase] |
| GHSA-8337-3p73-46f4 | Use-after-free in fullscreen/pointer-lock/keyboard-lock callbacks | HIGH | 7.5 | 39.8.0 | LOW | Clave does not use these permission APIs; theoretical memory corruption requires specific timing |
| GHSA-jjp3-mq3x-295m | Use-after-free in PowerMonitor on Windows and macOS | HIGH | 7.0 | 39.8.1 | LOW | Theoretical memory corruption; requires specific timing and PowerMonitor usage |
| GHSA-5rqw-r77c-jp79 | AppleScript injection in moveToApplicationsFolder on macOS | MODERATE | 6.5 | 39.8.1 | **NOT APPLICABLE** | Clave does not call moveToApplicationsFolder [verified: no references in codebase] |
| GHSA-xwr5-m59h-vwqr | nodeIntegrationInWorker not correctly scoped in shared renderer process | MODERATE | 6.8 | 39.8.4 | **NOT APPLICABLE** | Clave does not use nodeIntegrationInWorker or shared renderer processes |
| GHSA-f3pv-wv63-48x8 | Named window.open targets not scoped to opener context | MODERATE | 6.0 | 39.8.5 | **NOT EXPLOITABLE** | Clave denies all window.open via setWindowOpenHandler at src/main/index.ts:71-80 |
| GHSA-xj5x-m3f3-5x3h | Service worker can spoof executeJavaScript IPC replies | MODERATE | 5.9 | 39.8.1 | LOW | Clave does not use executeJavaScript with untrusted content |
| GHSA-4p4r-m79c-wq3v | HTTP Response Header Injection in custom protocol handlers | MODERATE | 5.9 | 39.8.3 | LOW | Clave does not register custom protocol handlers that set response headers |
| GHSA-r5p7-gp4j-qhrx | Incorrect origin passed to permission request handler for iframes | MODERATE | 5.4 | 39.8.1 | LOW | Clave does not load untrusted iframes |
| GHSA-3c8v-cfp5-9885 | Out-of-bounds read in second-instance IPC on macOS/Linux | MODERATE | 5.3 | 39.8.1 | LOW | Clave does not use second-instance IPC for security-sensitive data |
| GHSA-9w97-2464-8783 | Use-after-free in download save dialog callback | MODERATE | 5.8 | 39.8.0 | LOW | Theoretical memory corruption in download dialog |
| GHSA-mwmh-mq4g-g6gr | Registry key path injection in setAsDefaultProtocolClient (Windows) | MODERATE | 4.7 | 39.8.1 | **NOT APPLICABLE** | Windows-only; Clave targets macOS |
| GHSA-jfqx-fxh3-c62j | Unquoted executable path in setLoginItemSettings (Windows) | LOW | 3.9 | 39.8.1 | **NOT APPLICABLE** | Windows-only |
| GHSA-9899-m83m-qhpj | USB device selection not validated against filtered list | LOW | 3.3 | 39.8.0 | **NOT APPLICABLE** | Clave does not use USB device APIs |
| GHSA-8x5q-pvf5-64mp | Use-after-free in offscreen shared texture release() | LOW | 2.3 | 39.8.5 | **NOT EXPLOITABLE** | Clave does not use offscreen rendering |
| GHSA-f37v-82c4-4x64 | Crash in clipboard.readImage() on malformed data | LOW | 2.8 | 39.8.5 | LOW | Theoretical crash; requires attacker control of clipboard data |

### 4b. Overall Assessment

| Category | Count | Clave Impact |
|----------|-------|-------------|
| NOT EXPLOITABLE (API not used) | 5 | NONE |
| NOT APPLICABLE (wrong platform/feature) | 5 | NONE |
| LOW (theoretical, timing-dependent) | 8 | NEGLIGIBLE |

**While 18 CVEs sounds alarming, none are exploitable in Clave's architecture.** The highest-severity CVEs (VideoFrame context isolation bypass CVSS 8.3, command-line switch injection CVSS 7.7, offscreen use-after-free CVSS 8.1) all require APIs that Clave does not use.

**Note on Electron as devDependency:** Electron is listed as a devDependency in package.json, but this is standard Electron practice -- Electron ships its own binary that IS included in the packaged app. The distinction between devDependency and production dependency does not apply to Electron the way it does to normal npm packages. These CVEs affect the distributed application binary.

### 4c. Remediation

Update Electron to 39.8.5+ as a hardening measure. While no CVEs are currently exploitable, reducing the advisory count eliminates theoretical risk surface. Latest 39.x is 39.8.9 (verified via npm registry).

---

## 5. Finding: picomatch@2.3.1 -- ReDoS + Method Injection (LOW in Clave's Context)

### 5a. Vulnerability Details

picomatch@2.3.1 is a **runtime transitive dependency** via the chain: `fast-glob@3.3.3 -> micromatch@4.0.8 -> picomatch@2.3.1`. It has two vulnerabilities:

| Advisory | Title | Severity | CVSS | Type |
|----------|-------|----------|------|------|
| GHSA-c2c7-rcm5-vvqj | ReDoS via extglob quantifiers | HIGH | 7.5 | Denial of Service |
| GHSA-3v7f-55p6-f55p | Method injection in POSIX character classes | MODERATE | 5.3 | Incorrect glob matching |

A second installation of picomatch@4.0.3 exists in the dev-only dependency tree (via tailwindcss build pipeline) with the same two vulnerability types. This dev-only instance has no impact on the shipped application.

### 5b. Exploitability in Clave

**LOW.** fast-glob is used in two locations:
- `src/main/file-manager.ts` -- file listing with hardcoded glob patterns (`**/*`)
- `src/main/claude-history.ts` -- history scanning with hardcoded glob patterns (`*.jsonl`)

The glob patterns are **hardcoded in source code**, not constructed from renderer input. The `cwd` argument is renderer-controlled (per Phase 2 file handler findings), but the glob pattern itself is fixed. A ReDoS attack against picomatch requires the attacker to control the glob pattern, which they cannot.

The only theoretical attack vector would be pathological directory names in the `cwd` path that trigger ReDoS during directory traversal, but this is extremely unlikely in practice and requires the attacker to first create such directories on the local filesystem.

### 5c. Severity Rating

| Factor | Assessment |
|--------|-----------|
| Base severity | HIGH (CVSS 7.5 for ReDoS) |
| Clave context | LOW -- glob patterns are hardcoded; renderer cannot control the pattern |
| 1.5x multiplier | Not applicable -- the vulnerability is not renderer-exploitable |
| **Overall** | **LOW** in Clave's context |

### 5d. Remediation

Update picomatch to >=2.3.2 (or >=4.0.4 for the dev-only copy) via fast-glob dependency resolution. LOW priority -- not exploitable in current usage patterns.

---

## 6. Security-Sensitive Package Status

**Per D-01 and D-04:** Individual assessment of each security-sensitive package.

| Package | Version | Latest | CVEs in Audit | Status | Notes |
|---------|---------|--------|--------------|--------|-------|
| node-pty | 1.1.0 | 1.1.0 | **0** | CLEAN | Latest version; no known CVEs for spawn-helper or PTY escape sequences |
| ssh2 | 1.17.0 | 1.17.0 | **0** | CLEAN | Latest version; historical CVE-2020-26301 (Windows-only, <1.4.0) not applicable |
| ws | 8.19.0 | 8.20.0 | **0** | CLEAN | Patched against CVE-2024-37890 (DoS, fixed in 8.17.1); one minor version behind |
| simple-git | 3.31.1 | 3.36.0 | **2** | **VULNERABLE** | CVE-2026-28292 (CRITICAL), CVE-2026-28291 (HIGH); 5 versions behind |
| electron-updater | 6.7.3 | 6.8.3 | **0** | CLEAN | NOT affected by CVE-2024-39698 (Phase 3 NET-03 confirmed); one minor version behind |
| shiki | 3.22.0 | 4.0.2 | **0** | CLEAN | No known CVEs; Phase 3 NET-04 assessed XSS risk as THEORETICAL |

### 6a. node-pty@1.1.0 (per D-04)

**No known CVEs.** Verified against: npm audit (not flagged), GitHub security overview (microsoft/node-pty/security -- no published advisories), Snyk database (no vulnerabilities for 1.1.0).

**Version status:** 1.1.0 is the latest available version.

**spawn-helper permissions:** The spawn-helper binary is shipped as a prebuild without the execute bit in the npm tarball (documented in GitHub issue #850). Clave's project-level postinstall script fixes this: `chmod +x node_modules/node-pty/prebuilds/darwin-*/spawn-helper`. This is the minimum necessary permission fix and does not grant excessive privileges.

**PTY escape sequence handling:** node-pty is a PTY multiplexer that forwards raw terminal data bidirectionally. It does NOT sanitize or filter escape sequences by design -- the terminal emulator (xterm.js) is responsible for interpretation. This is a Phase 6 concern (DIF-01: terminal injection), not a dependency vulnerability.

### 6b. electron-updater@6.7.3

**Cross-reference: Phase 3 NET-03 finding.** CVE-2024-39698 is NOT AFFECTED for two independent reasons: version 6.7.3 is post-fix (6.3.0-alpha.6), and the CVE is Windows-only (macOS uses Squirrel.Mac, an entirely different code path).

Phase 3 assessed the overall auto-updater mechanism as LOW severity with robust protections: `autoDownload: false`, HTTPS transport via GitHub Releases, dual-layer verification (SHA-512 + macOS code signing).

---

## 7. Dev-Only Vulnerability Summary

**Per D-02:** Clearly marked as build-time-only risk. These affect the developer's machine during `npm install` and `npm run build`, not end users running the packaged Clave application.

| # | Package | Version | Severity | Dev Chain | Shipped-App Risk |
|---|---------|---------|----------|-----------|-----------------|
| 1 | @xmldom/xmldom | 0.8.11 | HIGH | plist -> @electron/osx-sign (build signing) | NONE |
| 2 | flatted | 3.3.3 | HIGH | flat-cache -> eslint (linting) | NONE |
| 3 | lodash | 4.17.23 | HIGH | @malept/flatpak-bundler, electron-winstaller (build) | NONE |
| 4 | minimatch | 10.1.2 | HIGH | @electron/asar, @electron/universal, eslint (build/lint) | NONE |
| 5 | rollup | 4.57.1 | HIGH | vite (bundler) | NONE |
| 6 | tar | 7.5.7 | HIGH | npm/build pipeline | NONE |
| 7 | vite | 7.3.1 | HIGH | devDependency (bundler) | NONE |
| 8 | picomatch | 4.0.3 | HIGH | tailwindcss build pipeline | NONE |
| 9 | ajv | 6.12.6 | MODERATE | eslint, @develar/schema-utils (build config) | NONE |
| 10 | brace-expansion | 1.1.12 | MODERATE | @electron/universal, eslint (build/lint) | NONE |
| 11 | postcss | 8.5.6 | MODERATE | Tailwind CSS build pipeline | NONE |

**Assessment:** All 11 entries (10 distinct packages + picomatch dev-only copy) are in the development/build toolchain. They represent a risk to the developer's machine during `npm install` and `npm run build` (e.g., a malicious advisory-affected version could execute code during build), but do NOT affect end users running Clave. The build toolchain packages are not bundled into the ASAR archive or the distributed DMG.

---

## 8. Overall Severity Assessment

### Runtime Vulnerability Summary

| Finding | Base Severity | Clave Context | 1.5x Applied? | Final Rating |
|---------|--------------|---------------|---------------|-------------|
| simple-git@3.31.1 (2 CVEs) | CRITICAL (CVSS 9.8) | Renderer controls all git arguments via IPC with zero validation | Yes -- chain originates from renderer | **HIGH-CRITICAL** |
| picomatch@2.3.1 (ReDoS) | HIGH (CVSS 7.5) | Glob patterns hardcoded; renderer cannot control pattern | No -- not renderer-exploitable | **LOW** |
| picomatch@2.3.1 (method injection) | MODERATE (CVSS 5.3) | Glob patterns hardcoded; renderer cannot control pattern | No -- not renderer-exploitable | **LOW** |

### Electron CVE Summary

| Category | Count | Clave Impact |
|----------|-------|-------------|
| HIGH CVEs | 5 | 3 NOT EXPLOITABLE, 2 LOW (theoretical) |
| MODERATE CVEs | 8 | 3 NOT APPLICABLE, 5 LOW (theoretical) |
| LOW CVEs | 5 | 3 NOT APPLICABLE, 2 LOW (theoretical) |
| **Total** | **18** | **ALL LOW or NOT EXPLOITABLE** |

### Dev-Only Summary

| Severity | Count | Shipped-App Risk |
|----------|-------|-----------------|
| HIGH | 8 | NONE |
| MODERATE | 3 | NONE |
| **Total** | **11** | **NONE** |

### Supply Chain Health Assessment

**MODERATE.** The dependency tree is generally well-maintained -- 5 of 6 security-sensitive packages are at or near latest versions with no CVEs. The one actionable finding (simple-git@3.31.1) is significant because it compounds the Phase 2 RCE surface. The Electron version lag (39.5.2 vs 39.8.9) represents a hardening opportunity, not an active vulnerability.

The 1.5x severity multiplier from Phase 1 is applicable to the simple-git finding because the exploit chain originates from the renderer via IPC channels that lack validation, consistent with the elevated risk posture established by `sandbox: false`.

---

## 9. Remediation Priority

| Priority | Action | Severity | Rationale |
|----------|--------|----------|-----------|
| 1 | **Update simple-git to >=3.32.3** | CRITICAL | Compounds Phase 2 RCE surface; 2 CVEs (CVSS 9.8 + 8.1); 5 versions behind latest. Additionally, validate renderer-controlled arguments at IPC boundary in git-handlers.ts (CVE fix does not replace input validation). |
| 2 | **Update Electron to 39.8.5+** | MEDIUM | 18 CVEs patched; none currently exploitable in Clave but reduces theoretical attack surface. Hardening measure. |
| 3 | **Update picomatch to >=2.3.2 via fast-glob** | LOW | Not exploitable in current usage (hardcoded glob patterns). Reduces advisory noise. |
| 4 | **Dev-only dependency updates** | INFORMATIONAL | At maintainer discretion. No impact on shipped application. |

---

## Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `package.json` | 1-85 | Direct dependencies and devDependencies |
| `package-lock.json` | lockfileVersion 3 | Full dependency tree with versions, dev flags, hasInstallScript |
| `src/main/ipc-handlers/git-handlers.ts` | 1-71 | All git IPC handler registrations -- zero validation on any parameter |
| `src/main/git-manager.ts` | 1-786 | All simple-git usage -- git.raw() calls with renderer-controlled arguments |
| `src/main/index.ts` | 34-37 | webPreferences (hardcoded, not from untrusted input) |
| `src/preload/index.ts` | 1 | No VideoFrame, no offscreen, no moveToApplicationsFolder |
| `04-npm-audit-raw.json` | machine output | Raw npm audit JSON (companion artifact per D-03) |

## Cross-References

| Reference | Document | Relevant Finding |
|-----------|----------|-----------------|
| Phase 1 severity framework | 01-SANDBOX-ANALYSIS.md | 1.5x multiplier for sandbox:false renderer-originating chains |
| Phase 2 T1 coverage | 02-T1-COVERAGE-MATRIX.md | 83% of T1 channels have no effective validation; git handlers pass renderer-controlled args |
| Phase 3 auto-updater | 03-FINDING-NET-03-auto-updater.md | electron-updater@6.7.3 NOT affected by CVE-2024-39698 |
| Phase 3 CSP+XSS | 03-FINDING-NET-04-csp-xss.md | shiki XSS rated THEORETICAL; 3 dangerouslySetInnerHTML sites |

---

*Finding ID: SCH-01*
*Phase: 04-defense-in-depth*
*Audited: 2026-05-03*
*Machine output: 04-npm-audit-raw.json*
*Severity: MODERATE overall (one CRITICAL actionable finding compounding Phase 2 RCE surface)*
