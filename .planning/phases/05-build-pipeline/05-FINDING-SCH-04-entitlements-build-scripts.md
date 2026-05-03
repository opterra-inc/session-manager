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
