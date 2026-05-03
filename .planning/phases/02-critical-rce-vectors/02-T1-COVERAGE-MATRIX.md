# T1 Coverage Matrix -- Phase 2 Critical RCE Vectors

## Purpose

This document cross-references all 24 T1 (critical) IPC channels from the Phase 1 IPC Inventory (01-IPC-INVENTORY.md) against the finding documents produced in Plans 01-04 of Phase 2. It verifies that every T1 handler has been traced end-to-end from renderer call site through preload to the privileged main-process operation, satisfying requirement IPC-04.

---

## 1. Coverage Matrix

| # | T1 Channel | Handler File:Line | Finding Document | Section | Traced End-to-End? |
|---|------------|-------------------|------------------|---------|-------------------|
| 1 | `pty:spawn` | `pty-handlers.ts:6` | 02-FINDING-RCE-03-pty-spawn.md | Section 2: pty:spawn Full Chain Trace | YES |
| 2 | `pty:write` | `pty-handlers.ts:49` | 02-FINDING-RCE-03-pty-spawn.md | Section 4: pty:write Keystroke Injection | YES |
| 3 | `ssh:exec` | `ssh-handlers.ts:19` | 02-FINDING-RCE-02-ssh-injection.md | Section 2: Vector 1: ssh:exec | YES |
| 4 | `ssh:open-shell` | `ssh-handlers.ts:23` | 02-FINDING-RCE-02-ssh-injection.md | Section 3: Vector 2: cd ${cwd} | YES |
| 5 | `ssh:shell-write` | `ssh-handlers.ts:38` | 02-FINDING-RCE-02-ssh-injection.md | Section 5: Vector 4: ssh:shell-write | YES |
| 6 | `ssh:connect` | `ssh-handlers.ts:7` | 02-FINDING-RCE-02-ssh-injection.md | Section 6: Combined Attack Scenario (Step 2) | YES |
| 7 | `shell:openExternal` | `shell-handlers.ts:5` | 02-FINDING-RCE-01-shell-openExternal.md | Section: shell:openExternal Full Chain Trace | YES |
| 8 | `shell:openPath` | `shell-handlers.ts:31` | 02-FINDING-RCE-01-shell-openExternal.md | Section: shell:openPath Full Chain Trace | YES |
| 9 | `shell:showItemInFolder` | `fs-handlers.ts:33` | 02-T1-COVERAGE-MATRIX.md | Supplementary Trace 1 | YES |
| 10 | `clave:read-file` | `clave-file-handlers.ts:117` | 02-FINDING-RCE-04-file-handlers.md | Section 2: clave:read-file | YES |
| 11 | `clave:write-file` | `clave-file-handlers.ts:148` | 02-FINDING-RCE-04-file-handlers.md | Section 3: clave:write-file | YES |
| 12 | `clave:read-image` | `clave-file-handlers.ts:404` | 02-FINDING-RCE-04-file-handlers.md | Section 4: clave:read-image | YES |
| 13 | `clave:file-exists` | `clave-file-handlers.ts:333` | 02-FINDING-RCE-04-file-handlers.md | Section 5.1: clave:file-exists | YES |
| 14 | `clave:discover-files` | `clave-file-handlers.ts:222` | 02-FINDING-RCE-04-file-handlers.md | Section 5.2: clave:discover-files | YES |
| 15 | `clave:discover-files-recursive` | `clave-file-handlers.ts:258` | 02-FINDING-RCE-04-file-handlers.md | Section 5.3: clave:discover-files-recursive | YES |
| 16 | `clave:read-auto-discover` | `clave-file-handlers.ts:318` | 02-FINDING-RCE-04-file-handlers.md | Section 5.4: clave:read-auto-discover | YES |
| 17 | `clave:watch-file` | `clave-file-handlers.ts:342` | 02-FINDING-RCE-04-file-handlers.md | Section 5.5: clave:watch-file | YES |
| 18 | `fs:write-file` | `fs-handlers.ts:24` | 02-FINDING-RCE-04-file-handlers.md | Section 6: validatePath() Bypass | YES |
| 19 | `fs:create-file` | `fs-handlers.ts:27` | 02-FINDING-RCE-04-file-handlers.md | Section 6: validatePath() Bypass | YES |
| 20 | `fs:create-directory` | `fs-handlers.ts:30` | 02-FINDING-RCE-04-file-handlers.md | Section 6: validatePath() Bypass | YES |
| 21 | `location:install-plugin` | `location-handlers.ts:53` | 02-T1-COVERAGE-MATRIX.md | Supplementary Trace 2 | YES |
| 22 | `location:test-connection` | `location-handlers.ts:24` | 02-T1-COVERAGE-MATRIX.md | Supplementary Trace 3 | YES |
| 23 | `app:save-avatar` | `app-handlers.ts:158` | 02-FINDING-RCE-04-file-handlers.md | Section 7: app:save-avatar | YES |
| 24 | `app:set-icon` | `app-handlers.ts:171` | 02-T1-COVERAGE-MATRIX.md | Supplementary Trace 4 | YES |

---

## 2. Supplementary Traces

The following T1 channels were not fully covered in the four primary finding documents. Brief end-to-end traces are provided here to ensure 24/24 coverage.

### Supplementary Trace 1: shell:showItemInFolder

**Channel:** `shell:showItemInFolder`
**Handler:** `src/main/ipc-handlers/fs-handlers.ts:33-35`

```
RENDERER
  window.electronAPI.showItemInFolder(fullPath)
    |
    v
PRELOAD (src/preload/index.ts)
  showItemInFolder: (fullPath: string) =>
    ipcRenderer.invoke('shell:showItemInFolder', fullPath)
    |
    | Zero validation -- path passed through directly
    |
    v
IPC HANDLER (src/main/ipc-handlers/fs-handlers.ts:33-35)
  ipcMain.handle('shell:showItemInFolder', (_event, fullPath: string) => {
    shell.showItemInFolder(fullPath)
  })
    |
    v
ELECTRON API: shell.showItemInFolder(fullPath)
  Opens Finder and highlights the specified file
```

**What the renderer controls:** `fullPath` -- any absolute path on the filesystem.
**Validation:** NONE.
**Security impact:** LOW. `shell.showItemInFolder()` opens the Finder window and selects the file. It does not execute the file or read its contents. The primary risk is information disclosure via Finder (revealing directory contents to the user's screen), but since the attacker is already a compromised renderer, revealing files to the user is not an attacker objective. The channel confirms file existence (Finder shows the file or shows an error), functioning as a secondary existence oracle. Classified as T1 in the inventory due to its use of `shell.*` API, but its practical risk is significantly lower than `shell:openExternal` or `shell:openPath`.

**Severity:** LOW (existence oracle only; Finder reveal has minimal attacker value)

---

### Supplementary Trace 2: location:install-plugin

**Channel:** `location:install-plugin`
**Handler:** `src/main/ipc-handlers/location-handlers.ts:53-68`

```
RENDERER
  window.electronAPI.locationInstallPlugin(id)
    |
    v
PRELOAD (src/preload/index.ts)
  locationInstallPlugin: (id: string) =>
    ipcRenderer.invoke('location:install-plugin', id)
    |
    | Zero validation -- location ID passed through
    |
    v
IPC HANDLER (src/main/ipc-handlers/location-handlers.ts:53-68)
  ipcMain.handle('location:install-plugin', async (_event, id: string) => {
    // Reconnect if needed
    if (!sshManager.isConnected(id)) {
      const config = locationManager.getCredentials(id)   // Server-side credential lookup
      await sshManager.connect(id, config)
    }
    // Execute hardcoded npm install command on remote server
    const result = await sshManager.exec(id,
      'bash -lc "npm install -g @codika-io/clave-channel && clave-channel install"'
    )                                                      // LINE 62 -- HARDCODED COMMAND
    sshManager.disconnect(id)
    return { success: result.code === 0, output: result.stdout + result.stderr }
  })
```

**What the renderer controls:** `id` -- a location ID string. The renderer selects WHICH remote server to install on, but does NOT control the command itself.
**Validation:** The `id` must match an existing location in `locationManager`. The command is hardcoded.
**Security impact:** MEDIUM. The renderer cannot inject arbitrary commands (the npm install command is hardcoded at line 62). However:
1. The renderer can trigger `npm install -g` on any configured remote server without user confirmation
2. If the npm registry is compromised or a MITM attack intercepts the package download, arbitrary code executes on the remote server during package install
3. The `clave-channel install` post-install step runs on the remote server with the SSH user's privileges

The command string is not renderer-controlled, which significantly reduces the T1 risk compared to `ssh:exec`. The primary risk is that the renderer can trigger privileged operations (global npm install) on remote servers without user consent.

**Severity:** MEDIUM (hardcoded command, but triggers privileged remote operation without user confirmation)

---

### Supplementary Trace 3: location:test-connection

**Channel:** `location:test-connection`
**Handler:** `src/main/ipc-handlers/location-handlers.ts:24-51`

```
RENDERER
  window.electronAPI.locationTestConnection(id)
    |
    v
PRELOAD (src/preload/index.ts)
  locationTestConnection: (id: string) =>
    ipcRenderer.invoke('location:test-connection', id)
    |
    | Zero validation -- location ID passed through
    |
    v
IPC HANDLER (src/main/ipc-handlers/location-handlers.ts:24-51)
  ipcMain.handle('location:test-connection', async (_event, id: string) => {
    const config = locationManager.getCredentials(id)   // Server-side credential lookup
    await sshManager.connect(id, config)                 // Connects using stored credentials
    // Check for OpenClaw -- executes hardcoded commands:
    sshManager.exec(id, 'bash -lc "openclaw --version" 2>/dev/null || echo ""')  // LINE 34
    sshManager.exec(id, 'cat ~/.openclaw/openclaw.json 2>/dev/null || echo "{}"') // LINE 38
    sshManager.disconnect(id)
    return { success: true, openclawVersion, openclawPort, openclawToken }
  })
```

**What the renderer controls:** `id` -- a location ID string.
**Validation:** Credentials resolved server-side via `locationManager.getCredentials()`. Commands are hardcoded.
**Security impact:** MEDIUM. The renderer triggers SSH connections and reads remote configuration files (including `~/.openclaw/openclaw.json` which contains an auth token at line 38). The commands are hardcoded, but:
1. The returned `openclawToken` (line 47) is a sensitive credential that the renderer obtains
2. The renderer can force SSH connections to any configured location
3. The `cat ~/.openclaw/openclaw.json` command reads a configuration file that includes authentication tokens

The token leakage to the renderer is a notable information disclosure vector, though the commands themselves are not attacker-controlled.

**Severity:** MEDIUM (hardcoded commands, but leaks remote auth token to renderer)

---

### Supplementary Trace 4: app:set-icon

**Channel:** `app:set-icon`
**Handler:** `src/main/ipc-handlers/app-handlers.ts:171-199`

```
RENDERER
  window.electronAPI.setIcon(icon)
    |
    v
PRELOAD (src/preload/index.ts)
  setIcon: (icon: string) =>
    ipcRenderer.invoke('app:set-icon', icon)
    |
    v
IPC HANDLER (src/main/ipc-handlers/app-handlers.ts:171-199)
  ipcMain.handle('app:set-icon', (_event, icon: string) => {
    if (!VALID_ICONS.includes(icon as (typeof VALID_ICONS)[number])) return   // LINE 172 -- ALLOWLIST
    // VALID_ICONS = ['dark', 'light', 'claude'] as const                     // LINE 9
    preferencesManager.set('appIcon', icon)
    // In packaged builds: copies .icns bundle (hardcoded paths)
    // In dev builds: nativeImage.createFromPath(hardcoded path)
  })
```

**What the renderer controls:** `icon` -- a string that must match one of `['dark', 'light', 'claude']`.
**Validation:** YES -- `VALID_ICONS.includes()` allowlist check at line 172. If the input does not match one of the three allowed values, the handler returns immediately without performing any operation.
**Security impact:** NEGLIGIBLE. This is the only T1 channel with effective input validation. The allowlist restricts the input to three known-safe values. The handler then:
1. Saves the preference (bounded to 3 values)
2. Copies an `.icns` file from `resources/` to the app bundle (packaged mode) or creates a `nativeImage` from a hardcoded path (dev mode)

Both operations use **hardcoded, server-side paths** derived from the validated icon name. The renderer cannot influence the file paths used in `execFileSync('osascript', ...)` or `nativeImage.createFromPath()`.

**Note on T1 classification:** This channel is classified as T1 because it calls `execFileSync` (at lines not shown but in `setAppBundleIconBundle`), which is a process spawn operation. However, the allowlist validation ensures that only safe, hardcoded operations are triggered. This is the T1 channel with the best security posture in the entire codebase.

**Severity:** NEGLIGIBLE (effective allowlist validation prevents all abuse vectors)

---

## 3. Coverage Summary

**24/24 T1 channels traced end-to-end.**

- **20 channels** traced in the 4 primary finding documents (Plans 01-04)
- **4 channels** traced in supplementary traces in this document

| Finding Document | T1 Channels Covered | Channel Numbers |
|-----------------|--------------------|-----------------| 
| 02-FINDING-RCE-01-shell-openExternal.md | 2 | #7 (shell:openExternal), #8 (shell:openPath) |
| 02-FINDING-RCE-02-ssh-injection.md | 4 | #3 (ssh:exec), #4 (ssh:open-shell), #5 (ssh:shell-write), #6 (ssh:connect) |
| 02-FINDING-RCE-03-pty-spawn.md | 2 | #1 (pty:spawn), #2 (pty:write) |
| 02-FINDING-RCE-04-file-handlers.md | 12 | #10-20 (clave:*, fs:*), #23 (app:save-avatar) |
| 02-T1-COVERAGE-MATRIX.md (supplementary) | 4 | #9 (shell:showItemInFolder), #21 (location:install-plugin), #22 (location:test-connection), #24 (app:set-icon) |
| **Total** | **24** | All 24 T1 channels |

**IPC-04 is fully satisfied.** Every T1 handler from the Phase 1 IPC inventory has been traced end-to-end from renderer call site through preload to the main-process privileged operation. Each trace documents what the renderer controls, what validation exists (if any), and the security impact.

---

## 4. Phase 2 Finding Summary Table

| Finding ID | Title | Overall Severity | Primary T1 Channels | Key Vulnerability | CVE Precedents |
|-----------|-------|------------------|---------------------|-------------------|----------------|
| RCE-01 | shell.openExternal/openPath Exploit Chain | **CRITICAL** | shell:openExternal, shell:openPath | Zero URL scheme validation; click-free autoLaunchLocalhost variant; inconsistency with guarded setWindowOpenHandler | CVE-2020-25019, CVE-2020-16608 |
| RCE-02 | SSH Command Injection (4 Vectors) | **CRITICAL** | ssh:exec, ssh:open-shell, ssh:shell-write, ssh:connect | Arbitrary remote command execution via ssh:exec passthrough; cd ${cwd} shell injection via string interpolation; privateKeyPath arbitrary file read (latent) | N/A (textbook injection patterns) |
| RCE-03 | PTY Spawn Chain & .clave Supply-Chain Attack | **CRITICAL** | pty:spawn, pty:write | initialCommand injection with auto-execute; dangerousMode flag disables Claude Code permission checks; .clave file supply-chain attack (2 user interactions) | Analogous to VS Code Workspace Trust issues |
| RCE-04 | File Handler Unrestricted Filesystem Access | **CRITICAL** | clave:read-file, clave:write-file, clave:read-image, clave:file-exists, clave:discover-files, clave:discover-files-recursive, clave:read-auto-discover, clave:watch-file, fs:write-file, fs:create-file, fs:create-directory, app:save-avatar | clave:read-image reads ANY file as binary (base64 return); validatePath() bypassable via rootCwd='/'; complete filesystem exploration toolkit | N/A (design-level absence of path validation) |

### Severity Distribution Across All T1 Channels

| Severity | Channel Count | Channels |
|----------|--------------|----------|
| CRITICAL | 8 | shell:openExternal, shell:openPath, ssh:exec, ssh:open-shell, pty:spawn, clave:read-image, clave:write-file, fs:write-file |
| HIGH | 9 | ssh:shell-write, ssh:connect, pty:write, clave:read-file, fs:create-file, fs:create-directory, app:save-avatar, location:install-plugin, location:test-connection |
| MEDIUM | 5 | clave:file-exists, clave:discover-files, clave:discover-files-recursive, clave:read-auto-discover, clave:watch-file |
| LOW | 1 | shell:showItemInFolder |
| NEGLIGIBLE | 1 | app:set-icon (only T1 channel with effective allowlist validation) |

### Validation Status Across All T1 Channels

| Validation Type | Channel Count | Channels |
|----------------|--------------|----------|
| No validation | 17 | pty:spawn, pty:write, ssh:exec, ssh:open-shell, ssh:shell-write, ssh:connect, shell:openExternal, shell:openPath, shell:showItemInFolder, clave:read-file, clave:write-file, clave:read-image, clave:file-exists, clave:discover-files, clave:discover-files-recursive, clave:read-auto-discover, clave:watch-file |
| Bypassable validation | 3 | fs:write-file, fs:create-file, fs:create-directory (validatePath with renderer-controlled rootCwd) |
| Partial validation | 2 | location:install-plugin, location:test-connection (hardcoded commands, renderer selects target) |
| No validation on path, but copies to fixed location | 1 | app:save-avatar (sourcePath unvalidated, destPath hardcoded) |
| Effective validation | 1 | app:set-icon (VALID_ICONS allowlist: 3 values) |

**Key finding:** 20 of 24 T1 channels (83%) have no effective validation. Only 1 of 24 T1 channels (4%) has an effective allowlist validation that cannot be bypassed by a compromised renderer.
