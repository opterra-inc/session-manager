# Finding SCH-04: macOS Entitlements, Code Signing, and Build Script Integrity

## 1. Executive Summary

Clave's macOS entitlements include one unnecessary entitlement (`com.apple.security.cs.allow-dyld-environment-variables`) that enables `DYLD_INSERT_LIBRARIES` code injection against the signed application binary. This entitlement is not required for Electron's operation -- only `allow-jit` and `allow-unsigned-executable-memory` are necessary for V8/Chromium -- and its presence weakens the hardened runtime's DYLD environment variable protection. Code signing and notarization are properly configured: credentials are excluded from source control, `notarize: true` is set in `electron-builder.yml`, and hardenedRuntime defaults to `true` in electron-builder v26+ (effectively enforced by Apple's notarization requirement). Build scripts are clean with one minor concern: `git add -A` in `release.sh` (line 84) stages all files rather than only the version-bump files, creating a theoretical risk of accidentally committing sensitive files. The build pipeline contains no malicious behavior, no external resource downloads, no privilege escalation, and no custom upload mechanisms -- but it does carry a single unnecessary privilege escalation vector in its entitlements that compounds with the RunAsNode fuse default documented in SCH-03.

---

## 2. Entitlement Assessment

Per D-05 and D-06 (CONTEXT.md), every entitlement in `build/entitlements.mac.plist` is assessed against the principle of least privilege.

### 2.1 Current Entitlements File

**File:** `build/entitlements.mac.plist` (12 lines)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.cs.allow-jit</key>
    <true/>
    <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
    <true/>
    <key>com.apple.security.cs.allow-dyld-environment-variables</key>
    <true/>
  </dict>
</plist>
```

### 2.2 Per-Entitlement Assessment

| Entitlement | Value | Required for Electron? | Clave Necessity | Security Impact |
|-------------|-------|----------------------|-----------------|-----------------|
| `com.apple.security.cs.allow-jit` | `true` | **YES** -- V8 JIT compilation requires this entitlement to generate executable code at runtime | **REQUIRED** | Allows JIT code generation. Accepted cost for JavaScript performance in any Chromium-based application. Without this entitlement, V8 falls back to interpreted execution with severe performance degradation. |
| `com.apple.security.cs.allow-unsigned-executable-memory` | `true` | **YES** -- V8 and WASM require memory pages that are simultaneously writable and executable | **REQUIRED** | Weakens W^X (write XOR execute) protection. Accepted and unavoidable cost for any application embedding Chromium/V8. Required for WebAssembly and V8's optimizing compiler. |
| `com.apple.security.cs.allow-dyld-environment-variables` | `true` | **NO** -- Electron does not require DYLD environment variables to function | **UNNECESSARY** | Enables `DYLD_INSERT_LIBRARIES` code injection. Bypasses the hardened runtime's protection against DYLD environment variable manipulation. See Section 2.3 for detailed attack scenario. |

### 2.3 allow-dyld-environment-variables: Detailed Finding

**What it enables:**

The `com.apple.security.cs.allow-dyld-environment-variables` entitlement overrides the hardened runtime's default behavior of stripping DYLD environment variables from the process environment. With this entitlement present, the following DYLD variables are honored by the dynamic linker:

- `DYLD_INSERT_LIBRARIES` -- injects shared libraries (.dylib) into the process before any application code loads
- `DYLD_LIBRARY_PATH` -- overrides the search path for shared libraries
- `DYLD_FRAMEWORK_PATH` -- overrides the search path for frameworks

**Why it is unnecessary:**

Electron's official documentation and community guides confirm that only two entitlements are required for a hardened runtime Electron application: `allow-jit` and `allow-unsigned-executable-memory`. The `allow-dyld-environment-variables` entitlement appears in some early Electron notarization tutorials (circa 2019) that included overly broad entitlement sets, and was likely copy-pasted into Clave's entitlements without necessity assessment.

Sources confirming minimum entitlements:
- Kilian Valkhof (2019): "It's important to set at least two entitlements, allow-unsigned-executable-memory and allow-jit, which are the only ones you need for an Electron application."
- Electron Forge documentation: Minimal entitlements example includes only `allow-jit` and `allow-unsigned-executable-memory`.

**Attack scenario:**

```bash
# Inject a malicious shared library into the Clave process
DYLD_INSERT_LIBRARIES=/tmp/malicious.dylib /Applications/Clave.app/Contents/MacOS/Clave
```

**What happens:**
1. The attacker creates a malicious `.dylib` shared library at a writable location (e.g., `/tmp/malicious.dylib`)
2. The `DYLD_INSERT_LIBRARIES` environment variable instructs the macOS dynamic linker to load this library into the Clave process
3. Because `allow-dyld-environment-variables` is enabled, the hardened runtime does NOT strip this variable
4. The malicious library's constructor (`__attribute__((constructor))`) executes before any Electron/Clave code
5. The injected code runs as native code (not JavaScript) with all of Clave's TCC permissions:
   - Documents folder access (per `NSDocumentsFolderUsageDescription` in `electron-builder.yml` `extendInfo`)
   - Downloads folder access (per `NSDownloadsFolderUsageDescription` in `electron-builder.yml` `extendInfo`)
6. The injected code can intercept, modify, or exfiltrate any data the Clave process handles

**Compound with SCH-03 RunAsNode fuse:** This entitlement compounds with the RunAsNode fuse default documented in Finding SCH-03. Both are local-access LOTL (living off the land) vectors that abuse the signed Clave binary. An attacker with local access has two independent paths to code injection: (1) `ELECTRON_RUN_AS_NODE=1` to repurpose the binary as a Node.js runtime (SCH-03), and (2) `DYLD_INSERT_LIBRARIES` to inject native code into the running application (SCH-04). The first requires no entitlement (it exploits the fuse); the second requires the `allow-dyld-environment-variables` entitlement.

**Prerequisite:** Local code execution on the target machine. The attacker must be able to set environment variables when launching the Clave binary. This is NOT a remote attack vector.

### 2.4 Entitlements NOT Present (Positive Findings)

Per D-06, the following security-critical entitlements are assessed as NOT present in `build/entitlements.mac.plist`:

| Entitlement | Present? | Security Implication of Absence |
|-------------|----------|-------------------------------|
| `com.apple.security.cs.disable-library-validation` | **NOT present** | Unsigned dylibs cannot be loaded. Only code-signed libraries are accepted. This is a strong defense against arbitrary library loading. |
| `com.apple.security.cs.disable-executable-page-protection` | **NOT present** | Executable page protection remains active. The kernel enforces page-level permissions. |
| `com.apple.security.automation.apple-events` | **NOT present** | Clave cannot send Apple Events to other applications via AppleScript/OSA. No cross-application scripting capability. |
| `com.apple.security.device.camera` | **NOT present** | No camera access. |
| `com.apple.security.device.microphone` | **NOT present** | No microphone access. |
| `com.apple.security.network.client` | **NOT present** | No special network client entitlement (App Sandbox network access). Note: Clave does not use App Sandbox, so network access is controlled by macOS firewall, not entitlements. |
| `com.apple.security.network.server` | **NOT present** | No special network server entitlement. |
| `com.apple.security.files.user-selected.read-write` | **NOT present** | No file access via App Sandbox user-selected file mechanism. Clave accesses files via direct Node.js filesystem APIs (which is why sandbox is disabled). |

**Assessment:** The entitlement surface is narrow. Only the three code signing entitlements are present, and of those, only `allow-dyld-environment-variables` is unnecessary. The absence of `disable-library-validation` is particularly noteworthy -- even with `allow-dyld-environment-variables`, injected libraries must still be code-signed (or the attacker must find a signed library to abuse). However, ad-hoc signing (`codesign --sign -`) satisfies this requirement, so `disable-library-validation` absence provides limited practical defense against a motivated attacker.

### 2.5 Entitlement Application Scope

**`entitlements` property:** Not explicitly set in `electron-builder.yml`. electron-builder auto-detects `build/entitlements.mac.plist` based on file naming convention. This means the main application binary receives these entitlements.

**`entitlementsInherit` property:** Explicitly set at `electron-builder.yml` line 38:
```yaml
entitlementsInherit: build/entitlements.mac.plist
```

**Result:** Both the main Clave binary AND all child processes/embedded frameworks inherit the same entitlements, including `allow-dyld-environment-variables`. This means:
- The Electron Helper processes (GPU, Renderer, Plugin) all have DYLD injection capability
- The node-pty spawn-helper binary inherits the entitlements
- Any framework within the `.app` bundle inherits the entitlements

The `entitlementsInherit` configuration uses the same file as the main entitlements, which is common in Electron apps. A more restrictive approach would use a separate `entitlements.child.plist` for child processes that excludes `allow-dyld-environment-variables`.

---

## 3. Code Signing and Notarization

Per D-07 (CONTEXT.md), the code signing configuration structure is assessed. Per D-01, actual signing/notarization success cannot be verified in a source-only audit, but 36+ releases on GitHub confirm the pipeline works.

### 3.1 Signing Credential Management

| Credential | Purpose | Storage | Exposure Risk |
|------------|---------|---------|---------------|
| `CSC_LINK` | Base64-encoded .p12 certificate for code signing | `.env` file (not committed) | LOW -- `.env` is in `.gitignore` and explicitly excluded in `electron-builder.yml` files list (line 11) |
| `CSC_KEY_PASSWORD` | Password for the .p12 certificate | `.env` file (not committed) | LOW -- same protection as `CSC_LINK` |
| `APPLE_ID` | Apple Developer account email for notarization | `.env` file (not committed) | LOW -- same protection |
| `APPLE_APP_SPECIFIC_PASSWORD` | App-specific password for notarization API | `.env` file (not committed) | LOW -- same protection |
| `APPLE_TEAM_ID` | Apple Developer Team ID | `.env` file (not committed) | LOW -- Team ID is semi-public (visible in signed binaries) but still excluded from source |

**Credential injection mechanism:** `release.sh` line 93 sources the `.env` file into the shell environment:
```bash
set -a; source .env; set +a
```

The `set -a` flag causes all subsequently defined variables to be automatically exported, making them available to child processes (electron-builder). This is the standard mechanism for injecting signing credentials into the electron-builder process. The `set +a` disables auto-export after sourcing.

**Assessment:** Credential management is properly implemented. The `.env` file is excluded from source control via:
1. `.gitignore` (standard)
2. `electron-builder.yml` files exclusion: `'!{.env,.env.*,.npmrc,pnpm-lock.yaml}'` (line 11) -- ensures `.env` is not packaged into the distributed application

### 3.2 Hardened Runtime

The `hardenedRuntime` property is NOT explicitly set in `electron-builder.yml`. However:

1. **electron-builder v26+ default:** `hardenedRuntime` defaults to `true` since electron-builder v22+
2. **Apple notarization requirement:** Apple rejects non-hardened binaries during notarization. Since `notarize: true` is set (line 42), the hardened runtime is effectively enforced -- if it were disabled, notarization would fail and the release pipeline would break.
3. **36+ successful releases:** The fact that Clave has shipped 36+ releases to GitHub Releases confirms that notarization succeeds, which transitively confirms hardened runtime is active.

**Assessment:** The hardened runtime is enabled by default and enforced by Apple's notarization requirement. The configuration is sound, though explicitly setting `hardenedRuntime: true` would be better for clarity and defense against configuration drift.

### 3.3 Notarization

**Configuration:** `electron-builder.yml` line 42:
```yaml
notarize: true
```

**What notarization provides:**
- Apple scans the binary for known malware
- Apple verifies the code signature
- Apple issues a notarization ticket that macOS Gatekeeper checks
- Users see "Apple checked it for malicious software and none was detected" when first launching

**What notarization does NOT provide:**
- It does not audit the application for security vulnerabilities
- It does not verify the correctness of entitlements (only that they are valid)
- It does not detect insecure fuse configurations (SCH-03)
- It does not prevent living-off-the-land attacks after installation

**Assessment:** Notarization is properly configured and working. It provides binary integrity assurance to end users and confirms the application is signed by a known developer.

### 3.4 extendInfo (TCC Descriptions)

**Configuration:** `electron-builder.yml` lines 39-41:
```yaml
extendInfo:
  - NSDocumentsFolderUsageDescription: Application requests access to the user's Documents folder.
  - NSDownloadsFolderUsageDescription: Application requests access to the user's Downloads folder.
```

These `NSUsageDescription` strings are embedded in the app's `Info.plist` and displayed to the user when macOS prompts for TCC (Transparency, Consent, and Control) folder access. Their presence means:
- Clave requests Documents and Downloads folder access at runtime
- These permissions, once granted, apply to any code running within the Clave process -- including code injected via `DYLD_INSERT_LIBRARIES` (if `allow-dyld-environment-variables` remains) or `ELECTRON_RUN_AS_NODE` (if RunAsNode fuse remains enabled)
- The TCC descriptions are generic ("Application requests access") rather than explaining the specific functional need

---

## 4. Build Script Integrity

Per D-08 and D-09 (CONTEXT.md), all build scripts are reviewed for credential exposure, privilege escalation, external resource downloads, and integrity concerns.

### 4.1 scripts/release.sh (127 lines)

**File:** `scripts/release.sh`

**Safety features:**
- `set -euo pipefail` (line 2) -- fail on error, undefined variables, and pipe failures. This is defensive scripting, not privilege escalation.
- Pre-flight checks for `gh`, `node`, `npm` CLI tools (lines 61-63)
- Branch enforcement: must be on `main` (line 66)
- Fast-forward merge from `origin/main` (line 69) -- ensures local branch is up-to-date

**Credential handling:**
- `set -a; source .env; set +a` (line 93) -- sources signing credentials into environment. Appropriate for injecting `CSC_LINK`, `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` into electron-builder's environment.
- Credentials are only loaded if `.env` exists (guarded by `if [[ -f .env ]]` at line 91)

**Concern: `git add -A` (line 84):**
```bash
git add -A
git commit -m "chore: bump version to ${NEW_VERSION}"
```

`git add -A` stages ALL files in the working directory, including:
- Any uncommitted `.env` file (if `.gitignore` were missing or modified)
- Any uncommitted secrets, credentials, or test artifacts
- Any build output accidentally left in the working directory

**Severity:** LOW. This is mitigated by:
1. `.env` is in `.gitignore` -- `git add -A` respects `.gitignore`
2. The script runs on a developer machine from the `main` branch after `git merge --ff-only origin/main`
3. The developer can review the commit before `git push` (though the script pushes automatically at line 114)

**Remediation:** Replace with `git add package.json package-lock.json` to limit staging to the version-bump files only.

**Other observations:**
- No external downloads during build
- No privilege escalation (no `sudo`, no SUID)
- Publishes via `gh release create` with `--generate-notes` -- standard GitHub CLI, no custom upload endpoint or third-party service
- Artifact verification at lines 99-107 -- checks that DMG, ZIP, and YML exist before creating the release
- Tag creation at line 113 -- annotated tag `v${NEW_VERSION}`

**Assessment:** CLEAN with one minor concern (`git add -A`). No malicious patterns detected.

### 4.2 scripts/build-mac-local-test.sh (40 lines)

**File:** `scripts/build-mac-local-test.sh`

**Security features explicitly disabled:**
```bash
npx electron-builder --dir --mac --arm64 \
  -c.mac.notarize=false \
  -c.mac.hardenedRuntime=false \
  -c.mac.gatekeeperAssess=false \
  -c.mac.identity=null
```

These overrides disable notarization, hardened runtime, Gatekeeper assessment, and code signing identity. This is appropriate for local development testing where:
- The developer does not have signing credentials available
- Faster iteration is prioritized over security hardening
- The built binary is only used locally for testing

**Ad-hoc signing:**
```bash
codesign --force --deep --sign - "$APP_PATH"
codesign --verify --deep --strict --verbose=2 "$APP_PATH"
```

Ad-hoc signing (`--sign -`) is appropriate for local testing. It creates a signature that satisfies macOS code signing requirements without a developer certificate.

**Assessment:** CLEAN. Security features correctly disabled only for local development testing. This script is NOT part of the release pipeline -- it is a separate developer convenience tool.

### 4.3 scripts/build-win.sh (37 lines)

**File:** `scripts/build-win.sh`

This is a minimal wrapper:
```bash
npm run build
npx electron-builder --win --x64
```

- No signing configuration (Windows code signing not set up)
- No credential handling
- No external downloads
- No privilege escalation

**Assessment:** CLEAN. No security concerns.

### 4.4 package.json Scripts (lines 13-29)

| Script | Command | Assessment |
|--------|---------|------------|
| `postinstall` | `electron-builder install-app-deps && (chmod +x node_modules/node-pty/prebuilds/darwin-*/spawn-helper 2>/dev/null \|\| true)` | **APPROPRIATE** -- `install-app-deps` rebuilds native modules for Electron's Node.js version. `chmod +x spawn-helper` is the node-pty permission fix already assessed as APPROPRIATE in Phase 4 (SCH-02). |
| `build` | `npm run typecheck && electron-vite build` | **CLEAN** -- typecheck + Vite build |
| `build:mac` | `electron-vite build && electron-builder --mac` | **CLEAN** -- standard build pipeline |
| `build:win` | `npm run build && electron-builder --win` | **CLEAN** -- standard build pipeline |
| `build:linux` | `electron-vite build && electron-builder --linux` | **CLEAN** -- standard build pipeline |
| `release` | `bash scripts/release.sh` | Delegates to release.sh (assessed in 4.1) |
| `dev` | `electron-vite dev` | **CLEAN** -- development server |
| `start` | `electron-vite preview` | **CLEAN** -- preview built app |

No scripts download external resources, execute remote code, or expose credentials beyond the expected `postinstall` native module rebuild.

### 4.5 electron-builder.yml Hooks (D-09)

**Verified absent:**
- No `afterSign` property -- no post-signing hook scripts
- No `afterPack` property -- no post-packaging hook scripts
- No `afterAllArtifactBuild` property -- no post-build hook scripts

**Publish configuration:**
```yaml
publish:
  provider: github
  owner: codika-io
  repo: clave
```

Standard GitHub Releases publish provider. No custom upload endpoint, no third-party artifact hosting, no pre/post-publish scripts.

**npmRebuild: false** (line 54) -- disables npm rebuild during packaging. This is appropriate because native modules (node-pty) are pre-built via `postinstall`.

**Assessment:** CLEAN. The absence of `afterSign`/`afterPack` hooks is itself the finding documented in SCH-03 (no fuse configuration occurs because there are no hooks to flip fuses). However, no malicious hooks exist -- the absence is a missed hardening opportunity, not a security weakness.

---

## 5. Severity Rating

Per D-10 (CONTEXT.md), severity ratings are applied using the Phase 1 severity multiplier framework (01-SANDBOX-ANALYSIS.md).

### 5.1 allow-dyld-environment-variables: MEDIUM

**Base severity:** MEDIUM

**1.5x multiplier applicability:** The 1.5x multiplier is **NOT applicable** to this finding. The multiplier applies when a vulnerability is triggered via renderer compromise (XSS -> IPC -> privileged operation). The `allow-dyld-environment-variables` entitlement is exploited by setting environment variables when launching the Clave binary -- this is a local-access attack by a separate threat actor, not a renderer-triggered chain. The attacker must already have code execution on the target machine to set `DYLD_INSERT_LIBRARIES` before launching Clave.

**Final severity:** MEDIUM

**Rationale:**
- **Attack prerequisite:** Local code execution on the target machine. The attacker must be able to control the environment variables of the Clave process at launch time.
- **Impact if exploited:** Arbitrary native code execution with all of Clave's TCC permissions (Documents, Downloads folder access). The injected code runs in the Clave process context with full access to the main process Node.js environment.
- **Mitigating factors:** Requires pre-existing local access. macOS Gatekeeper provides some defense (quarantine attribute check on first launch). The absence of `disable-library-validation` means injected libraries must be code-signed, though ad-hoc signing trivially satisfies this.
- **Compounding factors:** This finding compounds with SCH-03 RunAsNode fuse default. An attacker with local access has two independent LOTL vectors: DYLD injection (SCH-04) and RunAsNode abuse (SCH-03). Both exploit the same prerequisite (local access) but through different mechanisms.
- **Electron's position:** Electron's official statement on RunAsNode CVEs acknowledges that local-access attacks "require the attacker to already have access to the machine." The same logic applies to DYLD injection.

### 5.2 Build Script git add -A: LOW (Informational)

**Base severity:** LOW

**1.5x multiplier applicability:** NOT applicable. Build scripts run on the developer machine during the release process, not in the shipped application. This is consistent with Phase 4's assessment that the 1.5x multiplier does not apply to developer-time operations.

**Final severity:** LOW

**Rationale:**
- The risk is accidental credential commitment via `git add -A` staging a `.env` file or other sensitive files
- Mitigated by: `.gitignore` excludes `.env`; script runs on developer's own machine; preceded by `git merge --ff-only origin/main`
- The script commits and pushes automatically (line 114: `git push origin main --follow-tags`), so the developer does not get a review step between commit and push
- Practical risk is minimal but the pattern is contrary to best practices for automated release scripts

### 5.3 Code Signing Configuration: POSITIVE Finding

The code signing and notarization configuration is properly implemented:
- Credentials excluded from source control via `.gitignore` and `electron-builder.yml` file exclusions
- `notarize: true` enables Apple notarization
- Hardened runtime defaults to `true` and is enforced by notarization requirement
- 36+ successful releases confirm the pipeline works

**Assessment:** This is a POSITIVE finding. No severity rating applies -- the configuration meets security best practices.

### 5.4 Overall SCH-04 Severity: MEDIUM

The overall finding is rated **MEDIUM** based on the single unnecessary entitlement with a local-access prerequisite. The build script concern is LOW (informational), and the code signing configuration is a positive finding. The MEDIUM rating reflects that `allow-dyld-environment-variables` is an unnecessary privilege escalation vector that should be removed, but its exploitation requires pre-existing local access.

---

## 6. Remediation

### 6.1 Remove allow-dyld-environment-variables from Entitlements

**Priority:** MEDIUM -- zero code changes required, only plist modification.

Replace `build/entitlements.mac.plist` with the minimal entitlements file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
  <dict>
    <key>com.apple.security.cs.allow-jit</key>
    <true/>
    <key>com.apple.security.cs.allow-unsigned-executable-memory</key>
    <true/>
  </dict>
</plist>
```

**Impact:** None. Electron does not use DYLD environment variables for its operation. Removing this entitlement restores the hardened runtime's default DYLD protection, which strips `DYLD_INSERT_LIBRARIES` and other DYLD variables from the process environment.

**Verification:** After building with the updated entitlements, verify:
```bash
codesign -d --entitlements :- dist/mac-universal/Clave.app
```
Expected output should show only `allow-jit` and `allow-unsigned-executable-memory`.

### 6.2 Fix git add -A in release.sh

**Priority:** LOW -- reduces accidental credential exposure risk.

Replace line 84 in `scripts/release.sh`:

**Current:**
```bash
git add -A
```

**Recommended:**
```bash
git add package.json package-lock.json
```

This limits staging to only the files modified by `npm version` (package.json and package-lock.json version bump), preventing accidental inclusion of sensitive files.

### 6.3 Explicitly Set hardenedRuntime in electron-builder.yml

**Priority:** LOW -- defense against configuration drift.

Add to the `mac` section of `electron-builder.yml`:

```yaml
mac:
  hardenedRuntime: true  # Explicit: Apple requires for notarization
```

Currently, `hardenedRuntime` relies on the electron-builder v26+ default. Explicitly setting it:
1. Documents the security intent in the configuration file
2. Prevents accidental disable if electron-builder changes defaults in a future major version
3. Makes the security configuration auditable without requiring knowledge of electron-builder version-specific defaults

---

## 7. Build Hardening Scorecard

This scorecard summarizes ALL build pipeline hardening mechanisms assessed across both Finding SCH-03 (Electron fuses) and Finding SCH-04 (entitlements, code signing, build scripts). It provides a single-table overview of Clave's build-time security posture for Phase 7 synthesis.

| # | Mechanism | Status | Impact | Severity | Remediation |
|---|-----------|--------|--------|----------|-------------|
| 1 | RunAsNode fuse | DEFAULT (INSECURE) | `ELECTRON_RUN_AS_NODE=1` turns binary into Node.js runtime with TCC permissions | MEDIUM | Set `runAsNode: false` in `electronFuses` |
| 2 | NODE_OPTIONS fuse | DEFAULT (INSECURE) | `NODE_OPTIONS=--require` injects code at startup | MEDIUM | Set `enableNodeOptionsEnvironmentVariable: false` |
| 3 | Inspector fuse | DEFAULT (INSECURE) | `--inspect` opens debug port for remote code injection | MEDIUM | Set `enableNodeCliInspectArguments: false` |
| 4 | ASAR integrity fuse | DEFAULT (INSECURE) | app.asar tampering enables persistent code injection; compounds with clave:write-file (RCE-04) | CRITICAL (1.5x) | Set `enableEmbeddedAsarIntegrityValidation: true` |
| 5 | OnlyLoadAppFromAsar fuse | DEFAULT (INSECURE) | Electron loads from app/ directory if app.asar absent/corrupt | HIGH (1.5x) | Set `onlyLoadAppFromAsar: true` |
| 6 | Cookie encryption fuse | DEFAULT (INSECURE) | Plaintext cookie store in userData | LOW | Set `enableCookieEncryption: true` |
| 7 | Hardened runtime | ENABLED (via default) | macOS runtime protections active; DYLD stripping, library validation | POSITIVE | Explicitly set `hardenedRuntime: true` for clarity |
| 8 | Code signing | CONFIGURED | Binary integrity verified; developer identity established | POSITIVE | Working (36+ releases shipped) |
| 9 | Notarization | CONFIGURED | Apple malware scan passed; Gatekeeper approval for users | POSITIVE | Working (`notarize: true` in electron-builder.yml) |
| 10 | allow-jit entitlement | REQUIRED | V8 JIT compilation; necessary for JavaScript performance | N/A | No change needed |
| 11 | allow-unsigned-executable-memory entitlement | REQUIRED | V8/WASM writable+executable memory; necessary for Chromium | N/A | No change needed |
| 12 | allow-dyld-environment-variables entitlement | UNNECESSARY | DYLD library injection enabled; bypasses hardened runtime DYLD protection | MEDIUM | Remove from `build/entitlements.mac.plist` |
| 13 | Build script integrity | CLEAN | No malicious patterns; one minor `git add -A` concern | LOW | Replace `git add -A` with `git add package.json package-lock.json` |

### Scorecard Summary

**5 of 13 mechanisms are at insecure defaults** (fuses 1-5 + fuse 6): All six Electron fuses that should be hardened are at their insecure default states, representing a complete absence of fuse configuration in the build pipeline.

**5 of 13 are properly configured** (mechanisms 7-9 + entitlements 10-11): Hardened runtime, code signing, and notarization are working correctly. The two required entitlements are present and justified.

**2 require removal or change** (mechanisms 12-13): The unnecessary `allow-dyld-environment-variables` entitlement should be removed, and `git add -A` should be scoped to version-bump files only.

**1 is defense-in-depth** (mechanism 6): Cookie encryption has low impact in Clave's context but should be enabled as part of the comprehensive fuse configuration.

**All remediations are configuration-only -- zero code changes required.** The fuse configuration requires adding an `electronFuses` block to `electron-builder.yml` (documented in SCH-03 Section 7). The entitlement remediation requires removing one `<key>`/`<true/>` pair from the plist file. The build script fix requires changing one line in `release.sh`.

### Source-Only Constraint Note

Per D-01 (CONTEXT.md), this scorecard reflects build configuration analysis. The actual binary states of fuses and entitlements can be verified post-build with:

```bash
# Verify fuse states
npx @electron/fuses read --app dist/mac-universal/Clave.app

# Verify entitlements
codesign -d --entitlements :- dist/mac-universal/Clave.app

# Verify code signature
codesign --verify --deep --strict --verbose=2 dist/mac-universal/Clave.app
```

These verification commands were NOT executed per the source-only audit constraint. The analysis documents what the build configuration should produce based on configuration file inspection.

---

## References

### Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `build/entitlements.mac.plist` | 1-12 | All 3 entitlements including unnecessary `allow-dyld-environment-variables` |
| `electron-builder.yml` | 1-59 | Full packaging config: mac targets, signing, entitlementsInherit, notarize, extendInfo, publish |
| `scripts/release.sh` | 1-127 | Release automation: .env sourcing, `git add -A`, build, tag, push, gh release |
| `scripts/build-mac-local-test.sh` | 1-40 | Local test build with disabled signing/notarization |
| `scripts/build-win.sh` | 1-37 | Windows build wrapper with no signing |
| `package.json` (scripts) | 13-29 | Build scripts including postinstall, build:mac, release |

### Cross-References

| Document | Reference | How Used |
|----------|-----------|----------|
| `01-SANDBOX-ANALYSIS.md` (Phase 1) | 1.5x severity multiplier framework | Assessed applicability: NOT applicable to local-access entitlement attacks (consistent with SCH-03 assessment of RunAsNode/NODE_OPTIONS/inspector fuses) |
| `05-FINDING-SCH-03-electron-fuses.md` (Phase 5) | Electron fuse audit, ASAR compound chain, electronFuses remediation | Combined with entitlement assessment for comprehensive build hardening scorecard |
| `05-RESEARCH.md` (Phase 5) | Entitlements analysis, code signing assessment, build script findings | Research provided evidence base for this finding document |
| `05-CONTEXT.md` (Phase 5) | Decisions D-01 through D-12 | All methodology decisions applied as documented |

### STRIDE Threat Classification

| Threat ID | Category | Component | Disposition |
|-----------|----------|-----------|-------------|
| T-05-05 | Elevation of Privilege | `allow-dyld-environment-variables` entitlement | mitigate -- remove from `build/entitlements.mac.plist` |
| T-05-06 | Information Disclosure | `git add -A` in `release.sh` | accept -- LOW severity; mitigated by `.gitignore`; document remediation as improvement |
| T-05-07 | Tampering | Code signing configuration | accept -- POSITIVE finding: properly configured with credentials excluded |

### External Sources

| Source | URL | Relevance |
|--------|-----|-----------|
| Kilian Valkhof -- Notarizing Electron Applications | https://kilianvalkhof.com/2019/electron/notarizing-your-electron-application/ | Minimum required entitlements for Electron: only allow-jit and allow-unsigned-executable-memory |
| Electron Forge -- macOS Code Signing | https://www.electronforge.io/guides/code-signing/code-signing-macos | Minimal entitlements example confirming unnecessary entitlements |
| macOS Entitlements Abuse | https://secret.club/2020/08/14/macos-entitlements.html | DYLD_INSERT_LIBRARIES attack vectors via allow-dyld-environment-variables |
| electron-builder MacConfiguration | https://www.electron.build/electron-builder.Interface.MacConfiguration.html | hardenedRuntime default, entitlements auto-detection, entitlementsInherit |
| Electron Statement on RunAsNode CVEs | https://www.electronjs.org/blog/statement-run-as-node-cves | Official position on local-access LOTL attack severity |
| Apple Hardened Runtime Documentation | https://developer.apple.com/documentation/security/hardened-runtime | Hardened runtime protections including DYLD variable stripping |
