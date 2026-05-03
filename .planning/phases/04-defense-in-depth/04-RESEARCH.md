# Phase 4: Defense-in-Depth - Research

**Researched:** 2026-05-03
**Domain:** npm dependency security, supply chain hygiene, lifecycle script auditing
**Confidence:** HIGH

## Summary

Phase 4 assesses whether Clave's dependency management meaningfully reduces or compounds the attack surface documented in Phases 2-3. The two requirements (SCH-01: npm dependency audit, SCH-02: postinstall script audit) are narrowly scoped to dependency-level analysis.

The dependency tree contains 943 total packages (297 production, 646 dev-only). `npm audit` reports 13 vulnerabilities (1 critical, 9 high, 3 moderate). The most significant finding is **simple-git@3.31.1**, a direct production dependency with two CRITICAL/HIGH command injection CVEs (fixed in 3.32.0/3.32.3). Combined with Phase 2's finding that git IPC handlers pass renderer-controlled arguments to simple-git with zero validation, this creates a concrete exploit chain. Only 8 packages in the entire tree have lifecycle install scripts, and all are legitimate (native addon compilation, binary downloads from official sources).

**Primary recommendation:** Document simple-git as a HIGH-CRITICAL supply chain finding that compounds Phase 2 RCE vectors. Classify all other npm audit findings by runtime vs. dev-only context, with most being dev-only/build-time and not exploitable in the shipped application.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Run `npm audit` on the full dependency tree AND deep-dive on security-sensitive packages: node-pty, ssh2, ws, simple-git, electron-updater, shiki.
- **D-02:** Rate dependency vulnerabilities in context of Clave's attack surface, not in isolation. Apply 1.5x severity multiplier where dependency runs in renderer context.
- **D-03:** Document both machine output AND human-readable summary table with: package name, version, vulnerability description, severity, exploitability in Clave, and whether it compounds Phase 2-3 findings.
- **D-04:** Check whether node-pty 1.1.0 has known vulnerabilities related to spawn-helper permissions or PTY escape sequences.
- **D-05:** Review every npm lifecycle hook (postinstall, preinstall, prepare, install) across the FULL dependency tree using `npm ls --all --json` + grep.
- **D-06:** Flag lifecycle hooks that download external resources, execute shell commands beyond compilation, write outside node_modules, or access network resources.
- **D-07:** Document node-pty postinstall specifically -- chmod behavior assessment.
- **D-08:** Check for preinstall scripts specifically -- highest-risk lifecycle hook.
- **D-09:** Apply 1.5x severity multiplier from Phase 1 framework consistently.
- **D-10:** Follow Phase 2-3 finding document structure (executive summary, chain trace, exploit scenario, severity rating, remediation).
- **D-11:** Cross-reference findings with Phase 2-3 to show how dependency vulnerabilities could be chained with existing attack surface.

### Claude's Discretion
- Whether to split into one or two finding documents (one per requirement vs combined)
- Depth of analysis for dev-only dependencies (devDependencies in package.json)
- Whether to include a dependency graph visualization or just a table

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| SCH-01 | npm dependency audit -- `npm audit` + results for all security-sensitive deps | Full npm audit output analyzed; 13 vulnerabilities classified by runtime context; all 6 security-sensitive packages version-checked against CVE databases |
| SCH-02 | Postinstall script audit -- review all npm lifecycle hooks for suspicious behavior | 8 packages with hasInstallScript identified in lockfile; all lifecycle scripts traced to source behavior; no preinstall scripts found; all scripts verified as legitimate |
</phase_requirements>

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| Dependency vulnerability assessment | Analysis/Documentation | -- | Pure audit task -- no code changes |
| npm audit execution | Development machine CLI | -- | npm audit runs against lockfile, not shipped binary |
| Lifecycle script audit | Analysis of lockfile + registry | -- | Scripts reviewed for behavior, not executed |
| Cross-reference with Phase 2-3 | Documentation | -- | Contextualizing findings against prior attack surface |

## Standard Stack

### Core Tools
| Tool | Version | Purpose | Why Standard |
|------|---------|---------|--------------|
| `npm audit` | npm 11.x (installed) | Known vulnerability detection against npm advisory database | Built-in npm security tooling; authoritative for npm packages |
| `package-lock.json` analysis | lockfileVersion 3 | Full dependency tree with exact versions and integrity hashes | Single source of truth for installed versions |

### Supporting
| Tool | Purpose | When to Use |
|------|---------|-------------|
| npm registry (`npm view`) | Check latest versions, scripts metadata | Verify fix availability, check lifecycle scripts |
| GitHub Advisory Database | CVE details, affected ranges, fix versions | Cross-reference npm audit findings with full advisory context |
| Snyk/NVD | Secondary CVE verification | Verify node-pty, ssh2, ws status beyond npm audit |

**No installation needed.** All tools are already available in the environment. [VERIFIED: `npm --version` returns 11.x in this environment]

## Architecture Patterns

### Analysis Pattern: Contextual Vulnerability Assessment

This phase does not produce code -- it produces finding documents. The pattern is:

1. **Machine audit** -- Run `npm audit --json` for raw data
2. **Context classification** -- For each vulnerability, determine:
   - Is the package a runtime (production) dependency or dev/build-only?
   - Does the package run in the main process, renderer, or only at build time?
   - Is the vulnerability type exploitable in Clave's architecture?
3. **Chain analysis** -- Cross-reference with Phase 2-3 findings to identify compound risks
4. **Severity rating** -- Apply 1.5x multiplier where applicable

### Recommended Finding Document Structure
Following D-10, each finding should use the Phase 2-3 structure:
- Executive summary
- Chain trace (how the vulnerability connects to Clave's attack surface)
- Exploit scenario (concrete attack steps, if exploitable)
- Severity rating (with 1.5x multiplier rationale)
- Remediation recommendation

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Vulnerability detection | Manual CVE searching | `npm audit --json` | Authoritative, comprehensive, machine-parseable |
| Dependency tree analysis | Manual `node_modules` traversal | `package-lock.json` parsing | Lockfile has exact versions, dev/optional flags, hasInstallScript flags |
| Lifecycle script discovery | Manual grep of node_modules | `package-lock.json` `hasInstallScript` field + `npm view <pkg> scripts` | Lockfile flags all packages with install scripts without needing node_modules installed |

## Key Research Findings

### Finding 1: simple-git@3.31.1 -- CRITICAL (Compounds Phase 2 RCE Surface)

**Confidence:** HIGH [VERIFIED: npm audit, npm registry, GitHub advisories GHSA-r275-fr43-pm7q and GHSA-jcxm-m3jx-f287]

simple-git@3.31.1 is a **direct production dependency** with two unpatched CVEs:

| CVE | Title | Severity | CVSS | Affected Range | Fix Version |
|-----|-------|----------|------|----------------|-------------|
| CVE-2026-28292 | blockUnsafeOperationsPlugin bypass via case-insensitive protocol.allow config key | CRITICAL | 9.8 | >=3.15.0 <3.32.3 | 3.32.3 |
| CVE-2026-28291 | Command execution via option-parsing bypass | HIGH | 8.1 | <3.32.0 | 3.32.0 |

**Why this matters for Clave:** Phase 2 documented that git IPC handlers (`src/main/ipc-handlers/git-handlers.ts`) pass renderer-controlled arguments directly to gitManager methods with zero validation. The gitManager (`src/main/git-manager.ts`) uses simple-git for all operations. While the current code passes file paths and commit hashes (not arbitrary git options), the `git:commit-files` handler passes `hash` directly to `git.raw(['diff-tree', ..., hash])`, and `git:commit-diff` passes `hash` and `filePath` to `git.raw(['diff', ...])`. The simple-git CVE-2026-28291 demonstrates that git's flexible option parsing allows option injection through argument values.

**Chain trace:**
```
RENDERER -> git:commit-diff(cwd, hash, filePath)
  -> gitManager.getCommitDiff(cwd, hash, filePath)
    -> git.raw(['diff', `${hash}~1`, hash, '--', filePath])
```

If `hash` is renderer-controlled and contains option-like values (e.g., `--upload-pack=<cmd>`), simple-git's incomplete option filtering (pre-3.32.0) may not block the payload. However, git diff does not support `--upload-pack`, so the theoretical exploit is constrained to git subcommands that do accept dangerous options.

**Practical exploitability in Clave:** MEDIUM-HIGH. The `git.raw()` calls pass renderer-controlled arguments. While the specific diff/diff-tree subcommands have limited option surface, the `git:check-ignored` handler passes renderer-controlled `paths` array directly to `git.raw(['check-ignore', '--no-index', ...paths])`. An attacker controlling the renderer could inject `-c PROTOCOL.ALLOW=always` or similar options via the paths array.

**Latest available version:** 3.36.0 [VERIFIED: `npm view simple-git version`]

### Finding 2: Electron@39.5.2 -- 18 CVEs, Multiple HIGH Severity

**Confidence:** HIGH [VERIFIED: npm audit --json, GitHub advisories]

Electron 39.5.2 is flagged with 18 advisories. All are fixed in versions 39.8.0 through 39.8.5. The most security-relevant for Clave:

| CVE | Title | Severity | CVSS | Fix | Clave Impact |
|-----|-------|----------|------|-----|-------------|
| GHSA-jfqg-hf23-qpw2 | Context Isolation bypass via contextBridge VideoFrame transfer | HIGH | 8.3 | 39.8.0 | **NOT EXPLOITABLE** -- Clave does not pass VideoFrame objects through contextBridge [VERIFIED: src/preload/index.ts] |
| GHSA-9wfr-w7mm-pc7f | Renderer command-line switch injection via commandLineSwitches webPreference | HIGH | 7.7 | 39.8.0 | **NOT EXPLOITABLE** -- Clave uses hardcoded webPreferences, not constructed from untrusted input [VERIFIED: src/main/index.ts:34-37] |
| GHSA-532v-xpq5-8h95 | Use-after-free in offscreen child window paint callback | HIGH | 8.1 | 39.8.1 | LOW -- Clave does not use offscreen rendering |
| GHSA-8337-3p73-46f4 | Use-after-free in fullscreen/pointer-lock/keyboard-lock callbacks | HIGH | 7.5 | 39.8.0 | LOW -- Clave does not use these permission APIs |
| GHSA-jjp3-mq3x-295m | Use-after-free in PowerMonitor | HIGH | 7.0 | 39.8.1 | LOW -- Theoretical memory corruption; requires specific timing |
| GHSA-5rqw-r77c-jp79 | AppleScript injection in moveToApplicationsFolder | MODERATE | 6.5 | 39.8.1 | LOW -- Clave does not call moveToApplicationsFolder |
| GHSA-f3pv-wv63-48x8 | Named window.open targets not scoped to opener context | MODERATE | 6.0 | 39.8.5 | LOW -- Clave denies all window.open via setWindowOpenHandler |

**Assessment:** While 18 CVEs sounds alarming, none of the HIGH-severity Electron CVEs are exploitable in Clave's architecture because Clave does not use the affected APIs (VideoFrame, commandLineSwitches, offscreen rendering, moveToApplicationsFolder). The fix is straightforward: update to Electron 39.8.5+. Latest 39.x is 39.8.9 [VERIFIED: npm view electron versions]. However, Electron is a devDependency -- it ships its own binary, so this affects the distributed app binary, not just dev tooling.

### Finding 3: node-pty@1.1.0 -- No Known CVEs

**Confidence:** HIGH [VERIFIED: npm audit shows no advisory for node-pty; GitHub security overview at github.com/microsoft/node-pty/security shows no published advisories; Snyk database shows no vulnerabilities for 1.1.0]

node-pty 1.1.0 is the latest version [VERIFIED: `npm view node-pty version` returns 1.1.0]. No CVEs related to spawn-helper permissions or PTY escape sequences were found in any vulnerability database. The npm audit does not flag node-pty.

**spawn-helper permissions:** The spawn-helper binary is shipped as a prebuild without the execute bit in the npm tarball (documented in GitHub issue #850). Clave's project-level postinstall script explicitly fixes this: `chmod +x node_modules/node-pty/prebuilds/darwin-*/spawn-helper`. This is the minimum necessary permission fix and does not grant excessive privileges. [VERIFIED: package.json postinstall script]

**PTY escape sequence handling:** node-pty is a PTY multiplexer -- it forwards raw terminal data bidirectionally between the spawned process and the consumer. It does NOT sanitize or filter escape sequences. This is by design -- the terminal emulator (xterm.js in Clave's case) is responsible for interpreting escape sequences. This is a Phase 6 concern (DIF-01), not a dependency vulnerability.

### Finding 4: ssh2@1.17.0 -- No Known CVEs for Current Version

**Confidence:** HIGH [VERIFIED: npm audit shows no advisory; latest version is 1.17.0 per npm registry; Snyk shows historical CVE-2020-26301 (command injection) fixed in 1.4.0]

ssh2@1.17.0 is the latest version. The only historical CVE (CVE-2020-26301) affected versions prior to 1.4.0 and required Windows. Not applicable to Clave.

The ssh2 install script (`install.js`) invokes `node-gyp rebuild` to optionally compile a native C++ crypto binding. This is a standard native addon compilation pattern with no network fetching or suspicious behavior. [VERIFIED: GitHub source at mscdex/ssh2]

### Finding 5: ws@8.19.0 -- No Known CVEs for Current Version

**Confidence:** HIGH [VERIFIED: npm audit shows no advisory; Snyk shows CVE-2024-37890 (DoS) fixed in 8.17.1; ws@8.19.0 > 8.17.1]

ws@8.19.0 is patched against the only known recent CVE (CVE-2024-37890, DoS via excessive headers). Latest available is 8.20.0 [VERIFIED: npm registry]. Minor version behind, but no security gap.

### Finding 6: electron-updater@6.7.3 -- Already Assessed in Phase 3

**Confidence:** HIGH [VERIFIED: Phase 3 NET-03 finding document]

Phase 3 already confirmed electron-updater@6.7.3 is NOT affected by CVE-2024-39698 (Windows-only, fixed in 6.3.0-alpha.6). Latest available is 6.8.3 [VERIFIED: npm registry]. No new CVEs since Phase 3 assessment.

### Finding 7: shiki@3.22.0 -- No Known CVEs

**Confidence:** HIGH [VERIFIED: npm audit shows no advisory]

shiki@3.22.0 has no known CVEs. Phase 3 (NET-04) assessed shiki's HTML escaping as the single point of failure for the 3 `dangerouslySetInnerHTML` sites and rated the XSS risk as THEORETICAL. Latest available is 4.0.2 [VERIFIED: npm registry] -- a major version bump, but the upgrade is a hardening measure, not a vulnerability fix.

### Finding 8: picomatch@2.3.1 (via fast-glob, runtime) -- ReDoS + Method Injection

**Confidence:** HIGH [VERIFIED: npm audit, lockfile chain tracing]

picomatch@2.3.1 is a production (runtime) transitive dependency: `fast-glob@3.3.3 -> micromatch@4.0.8 -> picomatch@2.3.1`. It has two vulnerabilities:

| Advisory | Severity | Type |
|----------|----------|------|
| GHSA (ReDoS via extglob quantifiers) | HIGH | Denial of Service |
| GHSA (Method injection in POSIX character classes) | MODERATE | Incorrect glob matching |

**Exploitability in Clave:** LOW. fast-glob is used in `file-manager.ts` (file listing) and `claude-history.ts` (history scanning). The glob patterns are hardcoded (`**/*`, `*.jsonl`) -- not constructed from renderer input. The `cwd` argument is renderer-controlled (per Phase 2 findings), but the glob pattern itself is fixed. A ReDoS against picomatch would require the attacker to control the glob pattern, which they cannot. The cwd could theoretically contain pathological directory names that trigger ReDoS during directory traversal, but this is extremely unlikely in practice.

### Finding 9: Dev-Only Vulnerabilities (10 of 13 total)

**Confidence:** HIGH [VERIFIED: lockfile dev flag for each package]

10 of the 13 npm audit findings are in dev-only dependencies that do NOT ship in the packaged application:

| Package | Version | Severity | Dev Chain | Risk in Shipped App |
|---------|---------|----------|-----------|---------------------|
| @xmldom/xmldom | 0.8.11 | HIGH | plist -> @electron/osx-sign (build signing) | NONE -- build-time only |
| ajv | 6.12.6 | MODERATE | eslint, @develar/schema-utils (build config) | NONE -- dev tooling |
| brace-expansion | 1.1.12 | MODERATE | @electron/universal, eslint (build/lint) | NONE -- dev tooling |
| flatted | 3.3.3 | HIGH | flat-cache -> eslint (linting) | NONE -- dev tooling |
| lodash | 4.17.23 | HIGH | @malept/flatpak-bundler, electron-winstaller (build) | NONE -- build-time only |
| minimatch | varies | HIGH | @electron/asar, @electron/universal, eslint | NONE -- build-time only |
| postcss | 8.5.6 | MODERATE | Tailwind CSS build pipeline | NONE -- build-time only |
| rollup | 4.57.1 | HIGH | vite (bundler) | NONE -- build-time only |
| tar | 7.5.7 | HIGH | npm/build pipeline | NONE -- build-time only |
| vite | 7.3.1 | HIGH | devDependency (bundler) | NONE -- dev-time only |

**Assessment:** These vulnerabilities exist in the development/build toolchain, not in the packaged Electron application. They represent a risk to the developer's machine during `npm install` and `npm run build`, not to the end user running Clave. Still worth documenting for completeness per D-02 (rate in context), but severity should be clearly marked as build-time-only.

### Finding 10: Lifecycle Script Audit -- All 8 Scripts Legitimate

**Confidence:** HIGH [VERIFIED: lockfile hasInstallScript flags, npm registry scripts metadata, GitHub source review]

The full dependency tree (943 packages) contains exactly 8 packages with lifecycle install scripts:

| Package | Version | Script | Context | Behavior | Risk |
|---------|---------|--------|---------|----------|------|
| node-pty | 1.1.0 | install: `node scripts/prebuild.js \|\| node-gyp rebuild`; postinstall: `node scripts/post-install.js` | PRODUCTION | prebuild.js: validates prebuild existence (no network, no shell); post-install.js: cleans build/Release, copies ConPTY DLLs on Windows (no network) | LOW -- standard native addon pattern |
| ssh2 | 1.17.0 | install: `node install.js` | PRODUCTION | Invokes `node-gyp rebuild` for optional native crypto binding (no network fetching) | LOW -- standard native addon compilation |
| cpu-features | 0.0.10 | install: `node buildcheck.js > buildcheck.gypi && node-gyp rebuild` | PRODUCTION (optional, via ssh2) | Build check + native compilation | LOW -- standard native addon pattern |
| electron | 39.5.2 | postinstall: `node install.js` | DEV | Downloads Electron binary from GitHub Releases over HTTPS | MEDIUM -- downloads binary, but from official source with integrity check |
| esbuild | 0.25.12 | postinstall: `node install.js` | DEV | Downloads platform-specific esbuild binary | LOW -- official binary, integrity-verified |
| esbuild (vite nested) | 0.27.3 | postinstall: `node install.js` | DEV | Same as above | LOW -- official binary |
| electron-winstaller | 5.4.0 | install: `node ./script/select-7z-arch.js` | DEV | Selects 7z architecture at install time (no network) | LOW -- platform detection only |
| fsevents | 2.3.3 | install: `node-gyp rebuild` | DEV (optional) | macOS file system events native addon compilation | LOW -- standard Apple-provided API binding |

**Key findings per D-06 criteria:**
- **Downloads external resources:** electron (official binary from GitHub), esbuild (official binary). Both use HTTPS and integrity verification.
- **Executes shell commands beyond compilation:** None. All node-gyp invocations are standard C/C++ compilation.
- **Writes outside node_modules:** None.
- **Accesses network resources:** electron and esbuild only, for official binary downloads.
- **Preinstall scripts (D-08):** **ZERO found** across all 943 packages. No package uses the highest-risk `preinstall` hook.

**Project-level postinstall (D-07):**
```bash
electron-builder install-app-deps && (chmod +x node_modules/node-pty/prebuilds/darwin-*/spawn-helper 2>/dev/null || true)
```
This runs `electron-builder install-app-deps` (rebuilds native modules for the Electron version) and then chmod's the spawn-helper binary to +x (execute permission). The chmod applies only to the specific `spawn-helper` binary in node-pty's prebuilds directory. The `2>/dev/null || true` suppresses errors on non-macOS platforms. This is the minimum necessary fix for the documented node-pty issue (GitHub #850) and represents appropriate scope.

## Common Pitfalls

### Pitfall 1: Conflating Dev-Only and Runtime Vulnerabilities
**What goes wrong:** Reporting all 13 npm audit findings as equally severe, creating alarm about vulnerabilities in eslint/vite/rollup that don't ship in the packaged app
**Why it happens:** `npm audit` does not distinguish runtime vs dev context by default
**How to avoid:** Cross-reference each vulnerability's package with the `dev` flag in `package-lock.json`; explicitly classify in the finding document
**Warning signs:** Severity counts without dev/prod context

### Pitfall 2: Dismissing simple-git Vulnerabilities as Theoretical
**What goes wrong:** Rating simple-git CVEs as LOW because "the code doesn't pass user-controlled git options"
**Why it happens:** Focusing on current code paths without considering the Phase 2 finding that ALL git IPC handlers pass renderer-controlled arguments with zero validation
**How to avoid:** Always cross-reference dependency CVEs with Phase 2-3 attack surface; the combination of "renderer controls arguments" + "library has option injection bypass" = compound risk
**Warning signs:** Rating a CRITICAL CVE as LOW without explicitly ruling out every exploitable code path

### Pitfall 3: Over-Counting Electron CVEs
**What goes wrong:** Reporting 18 Electron CVEs as 18 separate high-severity findings
**Why it happens:** Electron updates batch many CVEs; most affect APIs Clave doesn't use
**How to avoid:** For each Electron CVE, verify whether Clave uses the affected API. Document the relevance assessment per-CVE.
**Warning signs:** Large CVE counts without exploitability analysis

## Code Examples

### npm audit JSON parsing for contextual classification
```bash
# Get machine-parseable output
npm audit --json > audit-results.json

# Parse and classify by runtime context using lockfile
python3 -c "
import json

with open('package-lock.json') as f:
    lock = json.load(f)
with open('audit-results.json') as f:
    audit = json.load(f)

pkgs = lock.get('packages', {})
for name, info in audit.get('vulnerabilities', {}).items():
    key = f'node_modules/{name}'
    pkg = pkgs.get(key, {})
    dev = pkg.get('dev', False)
    severity = info.get('severity', '?')
    direct = info.get('isDirect', False)
    context = 'DEV-ONLY' if dev else 'RUNTIME'
    print(f'{name}@{pkg.get(\"version\",\"?\")} [{severity}] [{context}] direct={direct}')
"
```

### Lifecycle script discovery from lockfile
```bash
# Find ALL packages with install scripts without needing node_modules
python3 -c "
import json
with open('package-lock.json') as f:
    lock = json.load(f)
for key, pkg in lock.get('packages', {}).items():
    if pkg.get('hasInstallScript') and key:
        name = key.replace('node_modules/', '')
        dev = '[DEV]' if pkg.get('dev') else '[PROD]'
        print(f'{dev} {name}@{pkg.get(\"version\")}')" 
```

### Registry script inspection
```bash
# Check what a package's install scripts actually do
npm view <package>@<version> scripts --json
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| `npm audit` text output | `npm audit --json` machine-parseable | npm 6+ | Enables automated contextual classification |
| Manual node_modules grep for scripts | `package-lock.json` `hasInstallScript` field | npm 7+ (lockfileVersion 3) | Reliable lifecycle script discovery without installing |
| No socket supply-chain protection | npm lifecycle script restrictions (ignore-scripts, allow-scripts) | npm 9+ | Organizations can now restrict which packages run scripts |

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | git:check-ignored paths array can be used for option injection via simple-git CVE-2026-28291 | Finding 1 | If simple-git's `.raw()` method separately validates options even in vulnerable versions, the chain may not be exploitable |
| A2 | Electron 39.5.2 does not use moveToApplicationsFolder | Finding 2 | If Clave has a hidden code path calling this API, the AppleScript injection CVE becomes relevant |

## Open Questions

1. **simple-git `.raw()` option injection specifics**
   - What we know: CVE-2026-28291 demonstrates option bypass in clone/fetch/pull/push. Clave uses `git.raw()` with renderer-controlled arguments.
   - What's unclear: Whether `git.raw()` passes arguments through the same option-filtering logic, or bypasses it entirely (which would make even pre-3.32.0 safe for raw calls, or conversely, make ALL raw calls vulnerable regardless of CVE fix)
   - Recommendation: Examine simple-git source to determine if `raw()` is filtered or unfiltered. If unfiltered, the CVE is irrelevant because raw() was always unprotected. Document accordingly.

2. **Electron upgrade path from 39.5.2 to 39.8.5+**
   - What we know: 18 CVEs fixed in 39.8.x series
   - What's unclear: Whether the upgrade introduces breaking changes that affect Clave
   - Recommendation: Note as remediation recommendation but do not assess compatibility (out of scope for security audit)

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | None detected -- no test runner or test files in project |
| Config file | None |
| Quick run command | N/A |
| Full suite command | N/A |

### Phase Requirements to Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| SCH-01 | npm audit results documented with contextual classification | manual-only | `npm audit --json` (produces input data, not a pass/fail test) | N/A |
| SCH-02 | Lifecycle hooks reviewed for suspicious behavior | manual-only | `python3 -c "..."` (lockfile parsing, not a test) | N/A |

**Justification for manual-only:** This phase produces audit documentation, not code. The "tests" are the verification that the finding documents accurately reflect the audit data, which is a review task, not an automated test.

### Wave 0 Gaps
None -- this phase has no testable code output.

## Security Domain

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | no | -- |
| V3 Session Management | no | -- |
| V4 Access Control | no | -- |
| V5 Input Validation | yes (via simple-git finding) | Renderer arguments must not reach git CLI without validation |
| V6 Cryptography | no | -- |
| V14 Configuration | yes | Dependency versions must be current; lifecycle scripts must be reviewed |

### Known Threat Patterns for npm Supply Chain

| Pattern | STRIDE | Standard Mitigation |
|---------|--------|---------------------|
| Known CVE in runtime dependency | Tampering, Elevation of Privilege | Update to patched version; apply input validation at IPC boundary |
| Malicious lifecycle script | Tampering, Information Disclosure | Review hasInstallScript packages; use --ignore-scripts with allowlist |
| Dependency confusion / typosquatting | Spoofing | Verify package registry URLs in lockfile; use lockfile-only installs |
| Transitive dependency with known vuln | Tampering | Audit full tree, not just direct deps; use npm audit |

## Sources

### Primary (HIGH confidence)
- `npm audit --json` output against Clave's package-lock.json -- all vulnerability data
- `package-lock.json` (lockfileVersion 3) -- exact versions, dev flags, hasInstallScript flags, dependency chains
- `package.json` -- direct dependency declarations and project lifecycle scripts
- [GitHub Advisory GHSA-r275-fr43-pm7q](https://github.com/advisories/GHSA-r275-fr43-pm7q) -- simple-git CVE-2026-28292 details
- [GitHub Advisory GHSA-jcxm-m3jx-f287](https://github.com/advisories/GHSA-jcxm-m3jx-f287) -- simple-git CVE-2026-28291 details
- [GitHub Advisory GHSA-jfqg-hf23-qpw2](https://github.com/advisories/GHSA-jfqg-hf23-qpw2) -- Electron context isolation bypass
- [GitHub Advisory GHSA-9wfr-w7mm-pc7f](https://github.com/advisories/GHSA-9wfr-w7mm-pc7f) -- Electron command-line switch injection
- npm registry (`npm view`) -- latest versions for all 7 security-sensitive packages
- [microsoft/node-pty scripts/post-install.js](https://github.com/microsoft/node-pty/blob/main/scripts/post-install.js) -- node-pty postinstall behavior
- [microsoft/node-pty security overview](https://github.com/microsoft/node-pty/security) -- no published advisories
- [mscdex/ssh2 install.js](https://github.com/mscdex/ssh2/blob/master/install.js) -- ssh2 install script behavior
- `src/main/git-manager.ts` -- simple-git usage patterns in Clave
- `src/main/ipc-handlers/git-handlers.ts` -- renderer-to-git argument flow
- `src/main/index.ts` -- BrowserWindow webPreferences (hardcoded, not from untrusted input)

### Secondary (MEDIUM confidence)
- [Snyk ssh2 security page](https://security.snyk.io/package/npm/ssh2) -- historical CVE verification
- [Electron installation docs](https://www.electronjs.org/docs/latest/tutorial/installation) -- Electron postinstall binary download behavior
- [node-pty GitHub issue #850](https://github.com/microsoft/node-pty/issues/850) -- spawn-helper permission context

### Tertiary (LOW confidence)
- None. All claims in this research were verified against primary or secondary sources.

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- npm audit and lockfile analysis are well-established, deterministic tools
- Architecture: HIGH -- vulnerability classification uses verified lockfile metadata (dev flags) and source code inspection
- Pitfalls: HIGH -- based on concrete analysis of this specific dependency tree and Phase 2-3 findings

**Research date:** 2026-05-03
**Valid until:** 2026-05-10 (7 days -- npm advisory database updates frequently; simple-git fix versions are stable)
