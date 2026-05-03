# NET-03: Auto-Updater Integrity Audit

## Executive Summary

Clave's auto-updater uses `electron-updater` 6.7.3 with the `github` publish provider pointing to the public `codika-io/clave` repository. The installed version is **NOT affected** by CVE-2024-39698 (a Windows-only signature verification bypass patched in 6.3.0-alpha.6). The update mechanism uses HTTPS transport exclusively via GitHub Releases, requires explicit user-initiated download (`autoDownload: false`), and relies on macOS code signing verification through Squirrel.Mac for installation integrity. The overall security posture is **MEDIUM-LOW** risk: HTTPS transport and code signing provide solid protection against MITM and binary tampering, but limited downgrade protection and renderer-accessible install/download IPC channels represent defense-in-depth gaps that become relevant if the renderer is compromised.

---

## 1. CVE-2024-39698 Verification

### CVE Details

| Property | Value |
|----------|-------|
| CVE ID | CVE-2024-39698 |
| Component | electron-updater (Windows executable signature verification) |
| Scope | **Windows-only** -- affects `Get-AuthenticodeSignature` path comparison logic |
| CVSS | 7.5 (NVD) |
| Affected versions | Prior to 6.3.0-alpha.6 |
| Fix | electron-builder v25.0.0-alpha.6 / electron-updater 6.3.0-alpha.6 |
| Advisory | [GHSA-9jxc-qjr9-vjxq](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq) |

### Clave's Version

```json
// package-lock.json -> node_modules/electron-updater
"version": "6.7.3",
"resolved": "https://registry.npmjs.org/electron-updater/-/electron-updater-6.7.3.tgz",
```

**Lockfile evidence:** `package-lock.json` resolves `electron-updater` to version **6.7.3**, well past the fix version 6.3.0-alpha.6.

### Verdict: NOT AFFECTED

Clave is not affected by CVE-2024-39698 for **two independent reasons**:

1. **Version post-fix:** 6.7.3 > 6.3.0-alpha.6 -- the vulnerability was patched ~4 minor versions prior
2. **Wrong platform:** CVE-2024-39698 affects Windows executable signature verification via `Get-AuthenticodeSignature` PowerShell command path comparison. Clave's primary target is macOS (universal DMG + ZIP), which uses Squirrel.Mac for update installation -- an entirely different code path

### Historical Context: Doyensec 2020 Signature Bypass

In 2020, Doyensec disclosed a signature bypass vulnerability in electron-updater where a parse error in the signature verification could be exploited to install unsigned updates. This was fixed in electron-builder v22.3.5. Clave uses electron-builder 26.0.12 (from `package.json`), which is well past this fix. **Not affected.**

---

## 2. Update Flow End-to-End Trace

### Initialization

```
src/main/index.ts:104 -> initAutoUpdater()
  |
  v
src/main/auto-updater.ts:18 -> initAutoUpdater()
  |
  | if (!app.isPackaged) return  // Line 19 -- SKIPS in dev mode
  |
  | autoUpdater.autoDownload = false       // Line 21 -- SECURITY POSITIVE
  | autoUpdater.autoInstallOnAppQuit = true // Line 22
```

**Key settings:**
- `autoDownload: false` -- Updates are NOT downloaded automatically. The user must explicitly trigger download via the UI, which sends the `updater:start-download` IPC message. **This is a significant security positive** -- it prevents silent installation of updates without user awareness.
- `autoInstallOnAppQuit: true` -- Once downloaded, the update is installed when the app next quits. This is standard behavior for macOS Squirrel.Mac updates.
- Dev mode guard: `if (!app.isPackaged) return` at line 19 ensures the auto-updater only runs in packaged production builds.

### Check Schedule

```typescript
// src/main/auto-updater.ts:5-7
const CHECK_INTERVAL = 30 * 60 * 1000   // 30 minutes
const INITIAL_DELAY = 5000               // 5 seconds after app launch
const RETRY_DELAY = 60 * 1000            // 1 minute retry on failure

// src/main/auto-updater.ts:75-76
setTimeout(check, INITIAL_DELAY)         // First check 5s after launch
checkInterval = setInterval(check, CHECK_INTERVAL)  // Then every 30 minutes
```

**Manipulability assessment:** The check schedule is defined as module-level constants in `auto-updater.ts`. The renderer has **no IPC channel** to trigger update checks -- there is no `updater:check-for-update` handler registered anywhere in the codebase. The check interval cannot be manipulated by a compromised renderer.

### Check Mechanism

```typescript
// src/main/auto-updater.ts:64-73
const check = (): void => {
  autoUpdater.checkForUpdates().catch((err) => {
    console.error('[updater] Check failed:', err?.message)
    setTimeout(() => {
      autoUpdater.checkForUpdates().catch((retryErr) => {
        console.error('[updater] Retry failed:', retryErr?.message)
      })
    }, RETRY_DELAY)
  })
}
```

`autoUpdater.checkForUpdates()` fetches `latest-mac.yml` from the GitHub Releases endpoint configured in `electron-builder.yml`:

```yaml
# electron-builder.yml:55-58
publish:
  provider: github
  owner: codika-io
  repo: clave
```

The `latest-mac.yml` manifest contains:
- `version` -- the latest available version string
- `files` -- array of update artifacts with `url`, `sha512`, and `size`
- `releaseDate` -- ISO 8601 release timestamp

GitHub Releases serves all assets over **HTTPS** (https://github.com/codika-io/clave/releases). There is no HTTP fallback.

### Update Notification

When an update is found, electron-updater fires the `update-available` event:

```typescript
// src/main/auto-updater.ts:28-31
autoUpdater.on('update-available', (info) => {
  console.log(`[updater] Update available: ${info.version}`)
  sendToRenderer('updater:update-available', info.version)
})
```

The renderer receives only the version string (`info.version`) via the `updater:update-available` push channel. No update URLs, hashes, or binary paths are exposed to the renderer.

### Download Trigger

```typescript
// src/main/auto-updater.ts:79-89
export function startDownload(): void {
  downloadCancelled = false
  isDownloading = true
  cancellationToken = new CancellationToken()
  autoUpdater.downloadUpdate(cancellationToken).catch((err) => {
    if (!downloadCancelled) {
      console.error('[updater] Download failed:', err?.message)
    }
    isDownloading = false
  })
}

// Renderer triggers via:
// src/preload/index.ts:106
startDownload: () => ipcRenderer.invoke('updater:start-download')

// Handler registered at:
// src/main/ipc-handlers/updater-handlers.ts:6
ipcMain.handle('updater:start-download', () => startDownload())
```

The download must be explicitly triggered by the renderer (via user action in the UI). `autoDownload: false` ensures this. The download URL is not renderer-controlled -- it comes from the `latest-mac.yml` manifest fetched by electron-updater.

### Install Trigger

```typescript
// src/main/auto-updater.ts:107-113
export function installUpdate(): void {
  // Do NOT call app.relaunch() here -- it races with Squirrel.Mac's ShipIt process.
  autoUpdater.quitAndInstall()
}

// Renderer triggers via:
// src/preload/index.ts:105
installUpdate: () => ipcRenderer.invoke('updater:install')

// Handler registered at:
// src/main/ipc-handlers/updater-handlers.ts:5
ipcMain.handle('updater:install', () => installUpdate())
```

`autoUpdater.quitAndInstall()` instructs Squirrel.Mac's ShipIt process to:
1. Wait for the app to quit
2. Replace the app binary with the downloaded update
3. Relaunch the updated app

The install call requires no arguments. The renderer can only install an update that has already been downloaded by the main process -- it cannot specify a URL or binary.

---

## 3. HTTPS Enforcement

| Property | Value | Evidence |
|----------|-------|---------|
| Publish provider | GitHub | `electron-builder.yml:56` -- `provider: github` |
| Repository | `codika-io/clave` | `electron-builder.yml:57-58` |
| Transport | HTTPS | GitHub Releases serves all assets over HTTPS; no HTTP fallback |
| TLS validation | Yes (default) | electron-updater uses Node.js `https` module which validates TLS certificates by default |
| `strictSSL: false` | **Not found** | No `strictSSL`, `rejectUnauthorized`, or TLS override found anywhere in the codebase |

**Assessment:** HTTPS is enforced by GitHub's infrastructure. electron-updater fetches `latest-mac.yml` and update binaries from `https://github.com/codika-io/clave/releases/download/...`. Node.js TLS certificate validation is in effect. No configuration exists in the codebase that would disable certificate validation.

**Note:** The repository must be **public** for this to work without an auth token (per `electron-builder.yml` -- no `token` field in the publish config). This is documented in CLAUDE.md as a known requirement.

---

## 4. Signature Verification

### macOS Code Signing

Clave is configured for macOS code signing and notarization:

```yaml
# electron-builder.yml:28-43
mac:
  icon: build/AppIcon.icon
  category: public.app-category.developer-tools
  target:
    - target: dmg
      arch: [universal]
    - target: zip
      arch: [universal]
  entitlementsInherit: build/entitlements.mac.plist
  notarize: true
```

The `notarize: true` setting means the build is submitted to Apple's notarization service, which:
1. Scans the binary for malware
2. Attaches a stapled ticket to the binary
3. Enables macOS Gatekeeper to verify the binary's integrity

### Squirrel.Mac Update Verification

When Squirrel.Mac installs an update, macOS Gatekeeper enforces code signing verification on the replacement binary. If the downloaded update binary:
- Is not signed with the same developer certificate, or
- Has a tampered signature, or
- Does not match its notarization ticket

...macOS will **refuse to run** the updated app. This is an OS-level enforcement that electron-updater cannot bypass.

### SHA-512 Hash Verification

electron-updater verifies the SHA-512 hash from `latest-mac.yml` against the downloaded binary before applying the update. This provides a second layer of integrity verification:

1. `latest-mac.yml` specifies the expected `sha512` hash for each file
2. After downloading, electron-updater computes the hash of the downloaded file
3. If the hash does not match, the update is rejected

**Tampering scenario:** If an attacker compromises the GitHub repository and modifies both `latest-mac.yml` (updating the SHA-512) and uploads a malicious binary with the matching hash, the SHA-512 check would pass. However, the binary would **fail macOS code signing verification** (Squirrel.Mac + Gatekeeper) because it would not be signed with the original developer's certificate.

**Assessment:** The dual-layer verification (SHA-512 hash + macOS code signing) provides robust protection against binary tampering. An attacker would need both the GitHub repository credentials AND the Apple Developer signing certificate to successfully deliver a malicious update.

---

## 5. Downgrade Protection

### Version Comparison in electron-updater

electron-updater compares the current app version (from `package.json`) against the version in `latest-mac.yml` using semantic versioning. The `checkForUpdates()` method fires the `update-available` event **only if** the remote version is greater than the current version.

### Rollback Attack Assessment

**Scenario:** An attacker who controls the network (MITM) attempts to serve an older `latest-mac.yml` with a lower version number to trick the app into "downgrading" to a known-vulnerable version.

**Protection layers:**
1. **HTTPS transport:** GitHub enforces HTTPS. MITM would need to bypass TLS certificate validation, which is enforced by Node.js defaults.
2. **Version comparison:** electron-updater's semver comparison should reject versions lower than the current version. The `update-available` event would not fire.
3. **Code signing:** Even if an old version were downloaded, it would be signed with the legitimate developer certificate and would be a genuine (if outdated) build.

**Limitation:** electron-updater's version comparison occurs client-side. If an attacker could somehow bypass the HTTPS transport (e.g., via a compromised CA certificate), they could serve a `latest-mac.yml` with a higher version number but pointing to an older, vulnerable binary with a matching SHA-512 hash. The binary would pass hash verification and code signing (it's a legitimate old build), and the user would be downgraded.

**Assessment: LOW risk.** Downgrade protection depends on HTTPS transport integrity (strong) and client-side version comparison (adequate). The attack requires MITM with CA compromise or GitHub repository access -- both high-skill, high-effort attack vectors. However, no explicit "minimum version" or "version pinning" mechanism exists in electron-updater to prevent this scenario.

---

## 6. Manipulability from Renderer

A compromised renderer (e.g., via XSS) has access to three updater-related IPC channels:

| Channel | Preload Wrapper | Effect | Arguments |
|---------|----------------|--------|-----------|
| `updater:install` | `installUpdate()` | Calls `autoUpdater.quitAndInstall()` | None |
| `updater:start-download` | `startDownload()` | Calls `autoUpdater.downloadUpdate()` | None |
| `updater:cancel-download` | `cancelDownload()` | Cancels in-progress download | None |

### What the Renderer CAN Do

1. **Trigger download:** `window.electronAPI.startDownload()` -- downloads an update that was already detected by the main process's periodic check. The renderer cannot specify WHICH update to download or FROM WHERE.
2. **Trigger install:** `window.electronAPI.installUpdate()` -- quits the app and installs a previously downloaded update. This is **disruptive** (forces app quit) but not directly dangerous because the installed binary is cryptographically verified.
3. **Cancel download:** `window.electronAPI.cancelDownload()` -- cancels an in-progress download (denial of service).

### What the Renderer CANNOT Do

1. **Trigger update checks:** No `updater:check-for-update` IPC channel exists. Checks are scheduled by the main process only.
2. **Modify update source URL:** The publish provider configuration is in `electron-builder.yml`, baked into the packaged app. The renderer cannot change it.
3. **Specify a download URL:** `downloadUpdate()` uses the URL from the already-fetched `latest-mac.yml` -- not renderer input.
4. **Bypass code signing:** Even if the renderer triggers download + install, the binary goes through Squirrel.Mac code signing verification.

### XSS -> Install Impact Assessment

If XSS in the renderer calls `window.electronAPI.installUpdate()`:
- If an update has been downloaded: The app quits and installs the legitimate update. **User impact: forced restart** (disruptive but not a security compromise).
- If no update has been downloaded: `quitAndInstall()` has no update to apply. Behavior depends on electron-updater's error handling -- likely a no-op or app crash.
- If XSS calls `startDownload()` then `installUpdate()`: Downloads and installs a legitimate update. **User impact: forced update and restart** (disruptive but the update binary is verified).

**Assessment: LOW risk.** The renderer can disrupt the user (force quit/restart) but cannot influence which binary gets installed. All downloaded updates are signed and verified.

---

## 7. Entitlements Assessment

```xml
<!-- build/entitlements.mac.plist -->
<key>com.apple.security.cs.allow-jit</key>
<true/>
<key>com.apple.security.cs.allow-unsigned-executable-memory</key>
<true/>
<key>com.apple.security.cs.allow-dyld-environment-variables</key>
<true/>
```

These entitlements weaken the macOS Hardened Runtime:
- `allow-jit` -- Allows JIT compilation (required by V8/Chromium in Electron)
- `allow-unsigned-executable-memory` -- Allows pages to be writable and executable simultaneously (required by V8)
- `allow-dyld-environment-variables` -- Allows `DYLD_*` environment variables to affect the app's dynamic linker behavior

**Note:** While `allow-dyld-environment-variables` could theoretically be used for dylib injection, this requires local access to the machine and the ability to set environment variables before app launch. It is standard for Electron apps and not a remote attack vector. However, it does mean that a **local attacker** could potentially inject code into the app via `DYLD_INSERT_LIBRARIES`.

---

## 8. Severity Rating

| Finding | Base Severity | Adjusted (1.5x) | Rationale |
|---------|--------------|-----------------|-----------|
| CVE-2024-39698 | NOT APPLICABLE | NOT APPLICABLE | Windows-only; Clave version 6.7.3 post-fix |
| HTTPS transport | INFORMATIONAL | INFORMATIONAL | GitHub enforces HTTPS; Node.js validates TLS certificates |
| Code signing verification | INFORMATIONAL | INFORMATIONAL | macOS Gatekeeper + Squirrel.Mac enforce signing; dual-layer (SHA-512 + signing) |
| Downgrade protection | LOW | LOW (1.5x) | Client-side version comparison depends on HTTPS integrity; no explicit minimum version pinning |
| Renderer manipulability | LOW | LOW (1.5x) | Can force app quit/restart via `updater:install` but cannot influence which binary is installed |
| Entitlements | INFORMATIONAL | INFORMATIONAL | Standard Electron entitlements; local attack surface only |
| **Overall** | **LOW** | **LOW (1.5x)** | Update mechanism is well-designed with autoDownload:false and dual-layer verification |

**1.5x multiplier application:** The multiplier applies to renderer-accessible findings. The renderer can trigger `updater:install` (T2 channel) which forces app quit -- disruptive but not escalatable to code execution because the installed binary is independently verified. The 1.5x multiplier elevates this from INFORMATIONAL to LOW.

---

## 9. Remediation Guidance

### Recommended

1. **Add `updater:check-for-update` IPC guard (defense-in-depth):** If a check-for-update IPC channel is ever added, ensure it cannot be called more than once per interval to prevent the renderer from flooding GitHub with requests (rate limiting).

2. **Consider removing `updater:install` from renderer access:** The install action (`quitAndInstall`) is disruptive. Consider requiring the main process to mediate the install decision (e.g., only install on app quit via `autoInstallOnAppQuit`, removing the renderer-triggered path).

3. **Pin minimum version (defense-in-depth):** Implement a minimum version check that refuses to "update" to any version below the current one, even if `latest-mac.yml` claims it is newer. This would protect against a scenario where a compromised `latest-mac.yml` re-labels an old version with a higher version number.

### Informational

4. **Entitlement hardening:** The `com.apple.security.cs.allow-dyld-environment-variables` entitlement is standard for Electron apps but allows local dylib injection. If Electron updates remove the requirement for this entitlement, it should be removed.

5. **Update interval timing:** The 30-minute check interval is appropriate for user-facing apps. The 5-second initial delay ensures users see available updates promptly. No changes needed.

---

## Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `src/main/auto-updater.ts` | 1-114 (all) | Complete auto-updater implementation |
| `src/main/index.ts` | 104 | `initAutoUpdater()` call site |
| `src/main/ipc-handlers/updater-handlers.ts` | 1-8 (all) | Three IPC handler registrations |
| `src/preload/index.ts` | 80-107 | Updater listener + invoke wrappers |
| `src/renderer/src/store/updater-store.ts` | 1-87 (all) | Renderer-side update state management |
| `electron-builder.yml` | 1-58 (all) | Publish provider, signing, targets |
| `build/entitlements.mac.plist` | 1-12 (all) | macOS Hardened Runtime entitlements |
| `package-lock.json` | electron-updater entry | Resolved version 6.7.3 |

## References

| Source | Confidence | Content |
|--------|-----------|---------|
| [CVE-2024-39698 GitHub Advisory](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq) | HIGH | Windows-only scope, affected versions, fix version |
| [NVD CVE-2024-39698](https://nvd.nist.gov/vuln/detail/CVE-2024-39698) | HIGH | CVSS 7.5, Windows executable signature verifier |
| [Doyensec 2020 electron-updater bypass](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html) | MEDIUM | Historical context, fixed in v22.3.5 |
| [electron-builder auto-update docs](https://www.electron.build/auto-update.html) | MEDIUM | Squirrel.Mac behavior, latest-mac.yml format |

---

*Finding ID: NET-03*
*Phase: 03-data-exposure-network*
*Audited: 2026-05-03*
*Severity: LOW (1.5x multiplier applied)*
