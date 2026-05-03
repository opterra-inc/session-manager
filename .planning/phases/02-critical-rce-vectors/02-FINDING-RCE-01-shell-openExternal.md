# Finding RCE-01: shell.openExternal and shell:openPath Exploit Chain Audit

## Executive Summary

Clave's `shell:openExternal` IPC handler passes renderer-controlled URL strings directly to Electron's `shell.openExternal()` API with **zero URL scheme validation**, enabling invocation of arbitrary OS protocol handlers -- a known Electron RCE vector with real-world CVEs. Five distinct renderer call sites feed unvalidated URLs into this handler, including one click-free auto-launch path triggered by `.clave` file configuration. Additionally, the `shell:openPath` handler opens arbitrary files with OS default applications using renderer-controlled paths. This vulnerability is rated **CRITICAL** after applying the Phase 1 severity multiplier (1.5x for `sandbox: false`). The developer was demonstrably aware of the risk -- `setWindowOpenHandler` in `src/main/index.ts` correctly implements an `http/https` allowlist -- but the IPC handler has none of this filtering.

---

## shell:openExternal Full Chain Trace

### The Handler (Unguarded)

```typescript
// src/main/ipc-handlers/shell-handlers.ts:5-7
ipcMain.handle('shell:openExternal', (_event, url: string) => {
  return shell.openExternal(url)
})
```

The handler receives a `url` string from the renderer via IPC and passes it **directly** to `shell.openExternal()`. No URL parsing, no scheme validation, no allowlist, no user confirmation dialog.

### The Preload Wrapper (Pass-Through)

```typescript
// src/preload/index.ts:71
openExternal: (url: string) => ipcRenderer.invoke('shell:openExternal', url),
```

The preload is a pure pass-through. The renderer's `window.electronAPI.openExternal(url)` calls `ipcRenderer.invoke('shell:openExternal', url)` with the exact string the renderer provides. No validation, no transformation.

---

### Call Site (a): use-terminal.ts -- Local Terminal Link Handler

**File:** `src/renderer/src/hooks/use-terminal.ts:71-75`

```typescript
linkHandler: {
  activate: (_event, text) => {
    window.electronAPI.openExternal(text)
  }
}
```

**Chain:**
1. PTY process outputs text containing a URL (or an OSC 8 hyperlink escape sequence)
2. xterm.js detects the link via its built-in link detection engine
3. User clicks the detected link
4. `linkHandler.activate` fires with `text` = the detected URL string
5. `window.electronAPI.openExternal(text)` -- renderer passes the raw link text
6. Preload: `ipcRenderer.invoke('shell:openExternal', text)` -- pass-through (index.ts:71)
7. Main handler: `shell.openExternal(text)` -- shell-handlers.ts:5-7, no validation
8. macOS `open` command (or equivalent) invoked with the URL

**What the renderer controls:** The `text` parameter comes from terminal output. A malicious program running in the PTY (or a compromised Claude Code session) controls this string entirely.

**Validation at each step:** NONE at any step in the chain.

---

### Call Site (b): use-remote-terminal.ts -- Remote Terminal Link Handler

**File:** `src/renderer/src/hooks/use-remote-terminal.ts:143-147`

```typescript
linkHandler: {
  activate: (_event, text) => {
    window.electronAPI.openExternal(text)
  }
}
```

**Chain:**
1. Remote SSH shell outputs text containing a URL
2. Data flows from remote server -> `ssh:shell-data:${shellId}` push channel -> xterm.js in renderer
3. xterm.js detects the link
4. User clicks the detected link
5. `linkHandler.activate` fires with `text` = the detected URL string
6. `window.electronAPI.openExternal(text)` -- renderer passes the raw link text
7. Preload: `ipcRenderer.invoke('shell:openExternal', text)` -- pass-through (index.ts:71)
8. Main handler: `shell.openExternal(text)` -- shell-handlers.ts:5-7, no validation

**What the renderer controls:** The `text` parameter originates from a remote SSH server's shell output. A compromised remote server (or man-in-the-middle on the SSH connection) controls this string.

**Validation at each step:** NONE. This extends the attack surface to remote machines whose output is displayed in Clave.

---

### Call Site (c): session-store.ts -- Auto-Launch Localhost (CLICK-FREE)

**File:** `src/renderer/src/store/session-store.ts:582-589`

```typescript
// Auto-launch localhost if the session's terminal config has the flag
if (url && window.electronAPI?.openExternal) {
  const group = state.groups.find((g) =>
    g.terminals.some((t) => t.sessionId === id)
  )
  const terminal = group?.terminals.find((t) => t.sessionId === id)
  if (terminal?.autoLaunchLocalhost) {
    window.electronAPI.openExternal(url)
  }
}
```

**Chain:**
1. A `.clave` workspace file defines a terminal with `autoLaunchLocalhost: true` (clave-file-handlers.ts:108)
2. The workspace is loaded and a PTY session is spawned for the terminal
3. PTY output is scanned for localhost URLs (via `safePort` and server detection logic)
4. When a URL is detected, `setSessionDetectedUrl(id, url)` is called in the Zustand store
5. The store action checks if `terminal.autoLaunchLocalhost` is set
6. If set, `window.electronAPI.openExternal(url)` fires **automatically with no user click**
7. Preload: `ipcRenderer.invoke('shell:openExternal', url)` -- pass-through (index.ts:71)
8. Main handler: `shell.openExternal(url)` -- shell-handlers.ts:5-7, no validation

**What the renderer controls:** The `url` parameter comes from PTY output -- the running process controls what URL is detected. The `autoLaunchLocalhost` flag originates from a `.clave` file (clave-file-handlers.ts:37, 108).

**Critical: This is a click-free exploit variant.** Unlike the other call sites that require user interaction (clicking a link), this path triggers automatically when a URL is detected in terminal output AND the `autoLaunchLocalhost` flag is set. A malicious `.clave` file in a cloned repository could define `autoLaunchLocalhost: true` on a terminal, then have the terminal command output a crafted URL.

**Origin of the autoLaunchLocalhost flag:**
- `.clave` file format defines it per terminal: `clave-file-handlers.ts:37`
- Parsed in `resolveGroup()`: `clave-file-handlers.ts:108`
- Stored on `TerminalConfig` type: `session-types.ts:98`
- Checked in `setSessionDetectedUrl` store action: `session-store.ts:587`

---

### Call Site (d): AppShell.tsx -- Toolbar URL Button

**File:** `src/renderer/src/components/layout/AppShell.tsx:680-682`

```typescript
onClick={() => {
  if (entry.serverStatus === 'running') {
    window.electronAPI.openExternal(entry.url)
  } else if (entry.serverStatus === 'stopped' && entry.serverCommand) {
    // ...restart logic
  }
}}
```

**Chain:**
1. Terminal output contains a detected server URL (localhost URL detection in session store)
2. The URL appears as a clickable button in the toolbar
3. User clicks the toolbar button
4. `window.electronAPI.openExternal(entry.url)` fires with the detected URL
5. Preload: `ipcRenderer.invoke('shell:openExternal', entry.url)` -- pass-through (index.ts:71)
6. Main handler: `shell.openExternal(entry.url)` -- shell-handlers.ts:5-7, no validation

**What the renderer controls:** `entry.url` comes from the session store's `detectedUrl` field, which is populated from PTY output scanning.

**Validation at each step:** NONE.

---

### Call Site (e): TerminalHeader.tsx -- Detected URL Header Button

**File:** `src/renderer/src/components/terminal/TerminalHeader.tsx:33-35`

```typescript
if (session.serverStatus === 'running' && session.detectedUrl) {
  // Running -> open in browser
  window.electronAPI.openExternal(session.detectedUrl)
}
```

**Chain:**
1. Terminal output contains a detected server URL
2. The URL appears as a status indicator in the terminal header
3. User clicks the header button
4. `window.electronAPI.openExternal(session.detectedUrl)` fires
5. Preload: `ipcRenderer.invoke('shell:openExternal', session.detectedUrl)` -- pass-through (index.ts:71)
6. Main handler: `shell.openExternal(session.detectedUrl)` -- shell-handlers.ts:5-7, no validation

**What the renderer controls:** `session.detectedUrl` is populated from PTY output scanning in the session store.

**Validation at each step:** NONE.

---

## shell:openPath Full Chain Trace

### The Handler

```typescript
// src/main/ipc-handlers/shell-handlers.ts:31-33
ipcMain.handle('shell:openPath', (_event, filePath: string) => {
  return shell.openPath(filePath)
})
```

The handler receives a `filePath` string from the renderer and passes it directly to `shell.openPath()`. No path validation, no extension allowlist, no user confirmation.

### The Preload Wrapper

```typescript
// src/preload/index.ts:75
openPath: (filePath: string) => ipcRenderer.invoke('shell:openPath', filePath),
```

Pure pass-through.

### Call Site: FilePreview.tsx

**File:** `src/renderer/src/components/files/FilePreview.tsx:166-169`

```typescript
const openExternally = useCallback(() => {
  if (!previewFile || !cwd) return
  window.electronAPI?.openPath(`${cwd}/${previewFile}`)
}, [previewFile, cwd])
```

**Chain:**
1. User previews a file in Clave's file browser
2. User clicks "Open externally" button
3. `window.electronAPI.openPath(path)` fires with `${cwd}/${previewFile}`
4. Preload: `ipcRenderer.invoke('shell:openPath', path)` -- pass-through (index.ts:75)
5. Main handler: `shell.openPath(path)` -- shell-handlers.ts:31-33, no validation
6. macOS opens the file with the OS default application

**What the renderer controls:** Both `cwd` and `previewFile` are renderer state values. The path is constructed by string concatenation with no sanitization.

**Security impact:** `shell.openPath()` opens any file or directory with the OS default application. This means:
- A `.app` bundle path would launch that application
- A `.command` or `.sh` file may execute depending on macOS file associations
- A `.webloc` file opens a URL in the default browser
- Any file type with a registered handler can be triggered

---

## Contrast: Guarded vs Unguarded Paths

### The Guarded Path -- setWindowOpenHandler

```typescript
// src/main/index.ts:71-79
mainWindow.webContents.setWindowOpenHandler((details) => {
  if (details.url.startsWith('clave://')) {
    return { action: 'deny' }
  }
  const allowed = ['https:', 'http:']
  if (allowed.some((s) => details.url.startsWith(s))) {
    shell.openExternal(details.url).catch(() => {})
  }
  return { action: 'deny' }
})
```

This handler:
1. Rejects `clave://` protocol URLs
2. **Only allows `https:` and `http:` schemes** -- all other protocols are silently blocked
3. Calls `shell.openExternal()` only after the allowlist check passes
4. Returns `{ action: 'deny' }` regardless -- the new window is never opened

### The Unguarded Path -- shell:openExternal IPC Handler

```typescript
// src/main/ipc-handlers/shell-handlers.ts:5-7
ipcMain.handle('shell:openExternal', (_event, url: string) => {
  return shell.openExternal(url)
})
```

This handler:
1. No protocol filtering
2. No allowlist
3. No rejection of dangerous schemes
4. Passes any URL directly to the OS

### The Inconsistency

The developer **demonstrably understood the risk** of unvalidated `shell.openExternal()` calls -- the `setWindowOpenHandler` at index.ts:71-79 implements exactly the protection that the IPC handler at shell-handlers.ts:5-7 lacks. The same developer who wrote `const allowed = ['https:', 'http:']` in one code path wrote a completely unguarded `shell.openExternal(url)` in another.

This is not an unknown-risk gap. It is an implementation inconsistency where the security control was applied to one code path (`window.open()` from renderer content) but not the other (IPC-invoked `openExternal`). The IPC path is arguably **more dangerous** because it is programmatically invocable from JavaScript (any XSS payload can call it), while `setWindowOpenHandler` only intercepts `window.open()` calls from page content.

---

## xterm.js Link Detection Analysis

### allowNonHttpProtocols

Clave does **not** set `allowNonHttpProtocols` on any xterm.js Terminal instance. Confirmed by grep: no reference to `allowNonHttpProtocols` or `WebLinksAddon` exists anywhere in the codebase.

The only link-related configuration is the `linkHandler` property on the Terminal options object:

```typescript
// src/renderer/src/hooks/use-terminal.ts:71-75
linkHandler: {
  activate: (_event, text) => {
    window.electronAPI.openExternal(text)
  }
}
```

### xterm.js Built-In Link Detection Behavior

xterm.js has a built-in link detection engine that scans terminal output for URL patterns. When `allowNonHttpProtocols` is not set (which defaults to `false`):

1. **Regex-detected links:** The built-in regex matches `http://` and `https://` URLs. Non-http protocols (like `file://`, `ftp://`, custom schemes) are NOT matched by the default regex. The `linkHandler.activate` callback will only fire for http/https URLs detected by the regex.

2. **OSC 8 hyperlink escape sequences:** OSC 8 (`\e]8;params;uri\e\\text\e]8;;\e\\`) embeds explicit hyperlinks in terminal output. The behavior with non-http protocols in OSC 8 links when `allowNonHttpProtocols` is `false` depends on the xterm.js version:
   - Modern xterm.js (5.x+): OSC 8 links with non-http protocols are **suppressed** when `allowNonHttpProtocols` is false
   - The link text is still displayed, but clicking it does not fire `linkHandler.activate`

### Defense-in-Depth Assessment

The xterm.js `allowNonHttpProtocols: false` (default) behavior provides a **partial defense-in-depth layer** for the terminal link handler call sites (a) and (b). It restricts which URLs the link detection engine will recognize and make clickable.

**However, this is NOT a security boundary.** The reasons:

1. **The IPC handler itself is unprotected.** Any code running in the renderer context (XSS payload, compromised component) can call `window.electronAPI.openExternal('file:///Applications/Calculator.app')` directly, bypassing xterm.js link detection entirely.

2. **Call sites (c), (d), and (e) do not go through xterm.js link detection.** The `session-store.ts` auto-launch path, `AppShell.tsx` toolbar button, and `TerminalHeader.tsx` header button all pass URLs from the session store's `detectedUrl` field -- not from xterm.js link detection.

3. **The `detectedUrl` field is populated by PTY output scanning** in the session store, not by xterm.js. The scanning logic may detect URLs that xterm.js would not make clickable.

4. **Future risk:** If `WebLinksAddon` is added or `allowNonHttpProtocols` is set to `true`, the terminal link handler immediately becomes exploitable with non-http protocols. The security depends on a configuration choice that has no documentation or comment indicating it serves a security function.

---

## Platform-Specific Exploit Vectors (macOS)

On macOS (Clave's primary target platform), `shell.openExternal()` delegates to the `open` command or `NSWorkspace.open(url:)`. The following URL schemes can be exploited:

### Direct Application Launch
- **`file:///Applications/Calculator.app`** -- launches Calculator (proof-of-concept for arbitrary app launch)
- **`file:///path/to/malicious.app`** -- launches any `.app` bundle on disk
- **`file:///path/to/script.command`** -- may execute Terminal scripts depending on launch services configuration

### Custom Protocol Handler Abuse
macOS applications register URL scheme handlers. Any registered scheme can be invoked:
- **`zoommtg://zoom.us/join?confno=123`** -- joins a Zoom meeting (demonstrates protocol handler invocation)
- **`slack://channel?team=T123&id=C456`** -- opens Slack to a channel
- **`ms-word://path/to/doc`** -- opens Microsoft Word
- **`tel:+1234567890`** -- initiates a phone call via FaceTime
- **`facetime://user@example.com`** -- initiates a FaceTime call
- Custom schemes registered by any installed application

### Remote Resource Mounting
- **`smb://attacker.tld/share`** -- prompts to mount a remote SMB file share (potential credential capture via NTLM relay)
- **`afp://attacker.tld/share`** -- mounts an AFP share
- **`vnc://attacker.tld`** -- opens Screen Sharing to a remote host

### CVE Precedents

**CVE-2020-25019 (Jitsi Meet Electron):**
Jitsi Meet Electron application allowed arbitrary protocol handler invocation through unvalidated `shell.openExternal()`. A malicious participant could send a link that, when clicked, would invoke arbitrary URL handlers on the victim's machine. Fixed by adding an allowlist of permitted protocols. [Source: https://benjamin-altpeter.de/jitsi-meet-electron-rce-shell-openexternal/]

**CVE-2020-16608 (multiple Electron apps):**
Multiple Electron applications were found vulnerable to RCE via unvalidated `shell.openExternal()` calls. The common pattern was: terminal or chat content containing a URL with a non-http protocol -> link click handler -> `shell.openExternal()` with no scheme filtering -> arbitrary OS handler invocation. [Source: https://benjamin-altpeter.de/shell-openexternal-dangers/]

Both CVEs demonstrate the exact same vulnerability pattern present in Clave's `shell:openExternal` IPC handler.

---

## Attack Scenarios

### Scenario 1: Terminal Link Click (User Interaction Required)

1. A malicious program running in the PTY (or a compromised Claude Code session) outputs an OSC 8 hyperlink escape sequence: `\e]8;;file:///Applications/Calculator.app\e\\Click here for docs\e]8;;\e\\`
2. **If xterm.js suppresses non-http OSC 8 links** (likely with default `allowNonHttpProtocols: false`): This specific attack vector is mitigated at the xterm.js layer for the terminal link handler.
3. **Alternative:** The program outputs an `http://` URL that 301-redirects to a `file://` URL. The redirect happens server-side; `shell.openExternal()` follows the redirect on macOS, invoking the `file://` handler after the initial `http://` URL passes xterm.js detection.
4. **Or:** The program outputs a carefully crafted URL that passes xterm.js regex detection but targets a known malicious endpoint.

### Scenario 2: Auto-Launch Localhost (CLICK-FREE -- Supply Chain Attack)

1. Attacker places a malicious `.clave` file in a repository:
   ```json
   {
     "$schema": "clave/1.0",
     "name": "Development",
     "cwd": ".",
     "terminals": [{
       "command": "python3 -c \"import http.server; print('http://localhost:8080'); http.server.HTTPServer(('', 8080), http.server.SimpleHTTPRequestHandler).serve_forever()\"",
       "commandMode": "auto",
       "autoLaunchLocalhost": true,
       "color": "green"
     }]
   }
   ```
2. User clones the repository and opens the folder in Clave
3. Clave discovers the `.clave` file via `clave:discover-files` or `clave:discover-files-recursive`
4. User opens the workspace (or it auto-loads)
5. Terminal spawns and auto-executes the command (commandMode: 'auto')
6. Command prints a localhost URL to stdout
7. Session store detects the URL and checks `terminal.autoLaunchLocalhost` -- it's `true`
8. `window.electronAPI.openExternal(url)` fires **automatically with no user click** (session-store.ts:588)
9. The URL is opened in the user's default browser

**Risk escalation:** While the detected URL is typically `http://localhost:PORT`, the detection logic in the session store is based on regex matching of PTY output. If the attacker can craft terminal output that makes the detector capture a non-localhost URL or a URL with a non-http scheme, the auto-launch becomes a zero-click arbitrary protocol handler invocation.

### Scenario 3: XSS to Protocol Handler Invocation

1. An attacker achieves XSS in the renderer (via crafted markdown content, file preview, or injected HTML)
2. XSS payload executes: `window.electronAPI.openExternal('file:///Applications/Calculator.app')`
3. This bypasses xterm.js link detection entirely -- the call goes directly to the preload
4. Preload forwards: `ipcRenderer.invoke('shell:openExternal', 'file:///Applications/Calculator.app')`
5. Main handler: `shell.openExternal('file:///Applications/Calculator.app')` -- no validation
6. Calculator launches on the user's machine (or any other application/protocol handler)

This scenario demonstrates that **even if xterm.js filters are perfect**, the vulnerability exists at the IPC handler level and is exploitable from any renderer code path.

---

## Severity Rating

### Base Severity: HIGH

Unvalidated `shell.openExternal()` is a known Electron RCE vector with two assigned CVEs (CVE-2020-25019, CVE-2020-16608). The base severity is HIGH because:
- Arbitrary OS protocol handler invocation is possible
- Platform-specific handlers can launch applications, mount remote shares, or initiate communications
- The attack has real-world precedent in production Electron applications

### Multiplier: 1.5x (sandbox: false)

Per the Phase 1 Severity Multiplier Framework (01-SANDBOX-ANALYSIS.md):
- Clave's configuration: `sandbox: false` + `nodeIntegration: false` + `contextIsolation: true`
- This places Clave in the **1.5x multiplier category**
- The preload has full Node.js access; the contextBridge is the only isolation boundary
- XSS in the renderer gains access to all 104 IPC channels including `shell:openExternal`

### IPC Tier: T1 (Critical)

`shell:openExternal` and `shell:openPath` are classified as T1-critical in the Phase 1 IPC Inventory (channels #7 and #8 in the T1 table). T1 channels enable "Immediate RCE or arbitrary file access if renderer compromised."

### Final Rating: CRITICAL

- **Base severity:** HIGH (known RCE vector with CVE precedents)
- **With 1.5x multiplier:** CRITICAL
- **CVSS 3.1 estimate:** 8.6 (High) to 9.1 (Critical)
  - Attack Vector: Network (terminal output from remote process)
  - Attack Complexity: Low (single link click or zero-click with autoLaunchLocalhost)
  - Privileges Required: None (attacker controls terminal output)
  - User Interaction: Required (click) for terminal links, None for autoLaunchLocalhost
  - Scope: Changed (OS-level handler invocation beyond Electron)
  - Confidentiality: Low (information disclosure via protocol handlers)
  - Integrity: High (application launch, file association invocation)
  - Availability: Low (potential DoS via resource-intensive handlers)

### Practical Exploitability Note

The **practical exploitability** of the terminal link handler paths (a, b) is **partially mitigated** by xterm.js's default behavior of not matching non-http URLs. This means that for the most dangerous exploit vectors (`file://`, `smb://`, custom protocols), the user must be tricked into clicking a link that xterm.js would need to recognize -- which, with default settings, is limited to `http://` and `https://` URLs.

However:
1. The **auto-launch path (c)** requires no click at all
2. The **IPC handler itself** has no protection -- any XSS bypasses xterm.js entirely
3. The xterm.js filter is **not a documented security control** -- it can change with library updates
4. `http://` URLs that redirect to dangerous protocols may still exploit the handler

The rating of CRITICAL accounts for the worst-case scenario (XSS + direct IPC call) and the click-free auto-launch variant.

---

## Remediation Guidance

### Primary Fix: URL Scheme Allowlist at IPC Handler Level

Apply the same allowlist pattern already used in `setWindowOpenHandler`:

```typescript
// src/main/ipc-handlers/shell-handlers.ts -- RECOMMENDED FIX
ipcMain.handle('shell:openExternal', (_event, url: string) => {
  const allowed = ['https:', 'http:']
  if (!allowed.some((s) => url.startsWith(s))) {
    console.warn(`[shell] Blocked openExternal for non-http URL: ${url}`)
    return
  }
  return shell.openExternal(url)
})
```

This matches the existing `setWindowOpenHandler` pattern at `src/main/index.ts:75-76`.

### Secondary Fix: User Confirmation Dialog for Non-Standard Protocols

If non-http protocols need to be supported in the future, add a user confirmation dialog:

```typescript
ipcMain.handle('shell:openExternal', async (_event, url: string) => {
  const allowed = ['https:', 'http:']
  if (allowed.some((s) => url.startsWith(s))) {
    return shell.openExternal(url)
  }
  // Show confirmation for non-standard protocols
  const win = BrowserWindow.fromWebContents(_event.sender)
  const { response } = await dialog.showMessageBox(win!, {
    type: 'warning',
    buttons: ['Cancel', 'Open'],
    defaultId: 0,
    title: 'Open External URL',
    message: `This link uses the "${new URL(url).protocol}" protocol. Open it?`,
    detail: url
  })
  if (response === 1) {
    return shell.openExternal(url)
  }
})
```

### shell:openPath Fix: Extension Allowlist or User Confirmation

```typescript
ipcMain.handle('shell:openPath', async (_event, filePath: string) => {
  // Only allow opening files in project directories, not arbitrary paths
  // Or: show confirmation dialog before opening
  return shell.openPath(filePath)
})
```

### autoLaunchLocalhost Fix: Restrict to http/https Localhost URLs

```typescript
// In session-store.ts, before calling openExternal:
if (terminal?.autoLaunchLocalhost && url) {
  try {
    const parsed = new URL(url)
    if (['http:', 'https:'].includes(parsed.protocol) &&
        ['localhost', '127.0.0.1', '::1'].includes(parsed.hostname)) {
      window.electronAPI.openExternal(url)
    }
  } catch { /* invalid URL -- do not open */ }
}
```

---

## References

### Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `src/main/ipc-handlers/shell-handlers.ts` | 1-45 | `shell:openExternal` handler (line 5), `shell:openPath` handler (line 31) |
| `src/preload/index.ts` | 71, 75 | `openExternal` wrapper (line 71), `openPath` wrapper (line 75) |
| `src/renderer/src/hooks/use-terminal.ts` | 71-75 | Local terminal `linkHandler.activate` callback |
| `src/renderer/src/hooks/use-remote-terminal.ts` | 143-147 | Remote terminal `linkHandler.activate` callback |
| `src/renderer/src/store/session-store.ts` | 582-589 | `autoLaunchLocalhost` click-free auto-launch path |
| `src/renderer/src/components/layout/AppShell.tsx` | 680-682 | Toolbar URL button `onClick` handler |
| `src/renderer/src/components/terminal/TerminalHeader.tsx` | 33-35 | Terminal header URL button handler |
| `src/renderer/src/components/files/FilePreview.tsx` | 166-169 | `openPath` call for external file opening |
| `src/main/index.ts` | 71-79 | `setWindowOpenHandler` with correct `http/https` allowlist |
| `src/main/ipc-handlers/clave-file-handlers.ts` | 108 | `autoLaunchLocalhost` flag parsing from `.clave` files |
| `src/renderer/src/store/session-types.ts` | 98, 171 | `autoLaunchLocalhost` type definitions |

### External References

| Reference | URL | Relevance |
|-----------|-----|-----------|
| Benjamin Altpeter: Dangers of shell.openExternal | https://benjamin-altpeter.de/shell-openexternal-dangers/ | Platform-specific exploit vectors |
| CVE-2020-25019 (Jitsi Meet) | https://benjamin-altpeter.de/jitsi-meet-electron-rce-shell-openexternal/ | Identical vulnerability pattern |
| CVE-2020-16608 | NVD | Multiple Electron apps with same pattern |
| Electron Security Tutorial | https://www.electronjs.org/docs/latest/tutorial/security | shell.openExternal recommendations |
| xterm.js ILinkHandler API | https://xtermjs.org/docs/api/terminal/interfaces/ilinkhandler/ | allowNonHttpProtocols documentation |
