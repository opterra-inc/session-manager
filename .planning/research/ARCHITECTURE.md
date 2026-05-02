# Architecture: Electron Security Audit Threat Model

**Domain:** Security audit of Electron desktop application (PTY spawner, SSH client, WebSocket client, auto-updater)
**Researched:** 2026-05-02
**Overall Confidence:** HIGH (based on source code review + official Electron security documentation + known CVE patterns)

## Threat Model Overview

Clave is a three-process Electron app with `sandbox: false`, running node-pty, ssh2, WebSocket client, and electron-updater. The threat model below maps every process boundary, external integration point, and IPC surface to specific attack classes.

```text
                         THREAT BOUNDARY MAP

  ┌──────────────────────── RENDERER (Chromium) ────────────────────────┐
  │                                                                      │
  │  Attack Surface:                                                     │
  │  - dangerouslySetInnerHTML (3 locations: shiki HTML output)          │
  │  - Terminal link handler → openExternal (no URL validation)          │
  │  - Terminal output rendering (xterm.js escape sequences)             │
  │  - Markdown rendering with ReactMarkdown                             │
  │  - clave:// URL scheme handler                                       │
  │                                                                      │
  │  Mitigations Present:                                                │
  │  - CSP: default-src 'self'; script-src 'self' blob:;                │
  │    style-src 'self' 'unsafe-inline'; img-src 'self' data: file:     │
  │  - contextBridge (typed API surface)                                 │
  │  - setWindowOpenHandler (allows only http/https → openExternal)      │
  │  - will-navigate handler (blocks non-dev-server navigation)          │
  │                                                                      │
  │  Missing Mitigations:                                                │
  │  - sandbox: false (renderer has full Node.js access if compromised)  │
  │  - No IPC sender verification                                       │
  │  - No connect-src in CSP (WebSocket/fetch unrestricted)              │
  │                                                                      │
  └────────────────────────────┬─────────────────────────────────────────┘
                               │ contextBridge IPC
                               │ (~100 channels, no input validation)
  ┌────────────────────────────▼─────────────────────────────────────────┐
  │                      PRELOAD SCRIPT                                   │
  │                                                                       │
  │  Attack Surface:                                                      │
  │  - 100+ IPC channels exposed (large API surface)                     │
  │  - No type validation beyond TypeScript compile-time                 │
  │  - Dynamic channel construction: `pty:data:${id}`,                   │
  │    `ssh:shell-data:${shellId}`, `agent:on-message:${agentId}`        │
  │                                                                       │
  │  Mitigations Present:                                                 │
  │  - contextBridge (isolates preload from renderer prototype chain)     │
  │  - ipcRenderer.invoke only (no ipcRenderer.send for privileged ops)  │
  │                                                                       │
  └────────────────────────────┬─────────────────────────────────────────┘
                               │ ipcMain.handle / ipcMain.on
  ┌────────────────────────────▼─────────────────────────────────────────┐
  │                      MAIN PROCESS (Node.js)                           │
  │                                                                       │
  │  ┌─────────────────────────────────────────────────────────────────┐ │
  │  │ CRITICAL: Process Spawning                                      │ │
  │  │                                                                  │ │
  │  │ PTY Manager (node-pty)                                          │ │
  │  │ - Spawns: /bin/zsh -l -c "claude --session-id <uuid>"          │ │
  │  │ - Options: --dangerously-skip-permissions (user-toggled)         │ │
  │  │ - Risk: CWD from renderer (no validation)                       │ │
  │  │ - Risk: initialCommand from renderer (written to PTY)           │ │
  │  │                                                                  │ │
  │  │ SSH Manager (ssh2)                                               │ │
  │  │ - readFileSync(config.privateKeyPath) — NO path validation      │ │
  │  │ - channel.write(`cd ${cwd}\n`) — NO shell escaping              │ │
  │  │ - sshManager.exec(id, command) — arbitrary remote commands      │ │
  │  │                                                                  │ │
  │  │ Git Manager (simple-git)                                         │ │
  │  │ - CWD from renderer (determines which repo is operated on)      │ │
  │  │ - Commit messages from renderer (passed to git)                 │ │
  │  └─────────────────────────────────────────────────────────────────┘ │
  │                                                                       │
  │  ┌─────────────────────────────────────────────────────────────────┐ │
  │  │ HIGH: File System Access                                        │ │
  │  │                                                                  │ │
  │  │ File Manager                                                     │ │
  │  │ - validatePath() present (path traversal check)                 │ │
  │  │ - BUT: rootCwd comes from renderer (attacker-controlled)        │ │
  │  │ - read/write/create operations on arbitrary paths               │ │
  │  │                                                                  │ │
  │  │ Clave File Handlers                                              │ │
  │  │ - readFileSync(absolutePath) — absolutePath from renderer       │ │
  │  │ - writeFileSync(absolutePath, data) — both from renderer        │ │
  │  │ - readImageAsDataUrl(absolutePath) — arbitrary image read       │ │
  │  │ - NO path validation on .clave file operations                  │ │
  │  │                                                                  │ │
  │  │ Claude History Handlers                                          │ │
  │  │ - assertInsideProjectsRoot() present (path jail check)          │ │
  │  └─────────────────────────────────────────────────────────────────┘ │
  │                                                                       │
  │  ┌─────────────────────────────────────────────────────────────────┐ │
  │  │ MEDIUM: External Connections                                    │ │
  │  │                                                                  │ │
  │  │ shell.openExternal(url)                                         │ │
  │  │ - NO URL scheme validation (any protocol accepted)              │ │
  │  │ - Can open file://, javascript:, ms-msdt:, etc.                 │ │
  │  │                                                                  │ │
  │  │ shell.openPath(filePath)                                        │ │
  │  │ - NO path validation (opens any file/directory)                 │ │
  │  │                                                                  │ │
  │  │ OpenClaw WebSocket Client                                       │ │
  │  │ - Uses ws:// (plaintext) — MITM-vulnerable                     │ │
  │  │ - Token sent in plaintext during handshake                      │ │
  │  │ - JSON.parse on untrusted WebSocket data                        │ │
  │  │                                                                  │ │
  │  │ Auto-Updater (electron-updater 6.7.3)                           │ │
  │  │ - GitHub provider (HTTPS, code-signed)                          │ │
  │  │ - Public repo (no auth token needed)                            │ │
  │  │ - autoDownload: false (user must trigger)                       │ │
  │  └─────────────────────────────────────────────────────────────────┘ │
  └───────────────────────────────────────────────────────────────────────┘
         │              │              │              │
         ▼              ▼              ▼              ▼
    PTY child       SSH remote     WebSocket      GitHub
    processes       machines       gateway        Releases
```

## Component-Level Threat Analysis

### 1. Renderer Process (Chromium)

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| XSS → RCE escalation | Injecting script into shiki HTML output fed to `dangerouslySetInnerHTML` | CSP blocks inline script; shiki produces pre-escaped HTML | MEDIUM — CSP is the only defense; `sandbox: false` means XSS = full Node.js access |
| XSS via terminal escape sequences | Malicious terminal output (unlikely from Claude CLI, possible from PTY) | xterm.js handles escape sequences natively; no HTML injection vector | LOW |
| XSS via Markdown | Malicious content in `.md` files rendered via ReactMarkdown | ReactMarkdown sanitizes by default; custom components don't use `dangerouslySetInnerHTML` except for code blocks (via shiki) | LOW-MEDIUM |
| Navigation hijacking | Malicious content triggers navigation away from app | `will-navigate` handler blocks non-dev-server navigation; `setWindowOpenHandler` denies non-http(s) | LOW |
| URL scheme attack via link handler | Terminal link clicked → `openExternal` with arbitrary URL | **NONE** — raw text from terminal link detection passed directly to `openExternal` | HIGH |
| Prototype pollution via preload | Renderer tampers with preload APIs via prototype chain | contextBridge prevents this (contextIsolation is implicitly enabled via contextBridge usage) | LOW |

### 2. Preload Script

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| Over-permissive API surface | Compromised renderer calls any exposed IPC channel | contextBridge limits to declared API | LOW-MEDIUM — but the declared API is very large (~100 channels) |
| Dynamic channel listener injection | Renderer subscribes to arbitrary `pty:data:*` channels by guessing UUIDs | UUIDs are random (crypto.randomUUID); channel names are predictable patterns but IDs are not | LOW |
| Type confusion | Renderer sends wrong parameter types (string where number expected) | **NONE** — TypeScript types are compile-time only; no runtime validation | MEDIUM |

### 3. Main Process — PTY Manager

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| Arbitrary command execution via CWD | Renderer provides malicious `cwd` value to `pty:spawn` | **NONE** — CWD passed directly to node-pty spawn | MEDIUM — CWD is a directory path, not a command, but symlink-following or path manipulation possible |
| Command injection via initialCommand | Renderer provides crafted `initialCommand` written to PTY | **NONE** — written directly to PTY with `ptyProcess.write(cmd + '\r')` | HIGH — any string is typed into the live shell |
| Privilege escalation via dangerousMode | Renderer sets `dangerousMode: true` | User-visible toggle in UI, but IPC has no secondary confirmation | MEDIUM — user must enable, but no re-authentication |
| Environment variable injection | Malicious env vars from login shell cache | Login shell env resolved once at startup via `zsh -lic 'env -0'` | LOW — attack requires compromised user shell config |

### 4. Main Process — SSH Manager

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| Arbitrary file read via privateKeyPath | Renderer provides arbitrary file path as `privateKeyPath` → `readFileSync()` reads it | **NONE** — no path validation, no restriction to `~/.ssh/` | HIGH — can read any file readable by the process |
| Command injection via SSH cwd | `channel.write(\`cd ${cwd}\n\`)` — cwd not shell-escaped | **NONE** — direct string interpolation into shell command | HIGH — cwd like `; rm -rf /` would execute |
| Arbitrary remote command execution | `ssh:exec` IPC accepts arbitrary command string | **NONE** — designed to execute commands, but no allowlist | MEDIUM — by design, but no rate limiting or auditing |
| Credential exposure in memory | SSH passwords decrypted and held in memory during connection | safeStorage encryption at rest; decrypted only when needed | LOW-MEDIUM — passwords exist in-memory during active connections |

### 5. Main Process — File System Access

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| Path traversal via file manager | Crafted `filePath` escapes `rootCwd` | `validatePath()` checks `resolved.startsWith(rootCwd)` | LOW — but `rootCwd` itself comes from renderer |
| Root CWD manipulation | Renderer sends a `rootCwd` of `/` → path traversal check becomes meaningless | **NONE** — rootCwd is not validated against any allowlist | HIGH — effectively bypasses path traversal protection |
| Arbitrary file read via clave handlers | `clave:read-file`, `clave:read-image` accept absolute paths from renderer | **NONE** — no path validation at all | HIGH |
| Arbitrary file write via clave handlers | `clave:write-file` accepts absolute path and JSON data | **NONE** — no path validation | HIGH |
| Information disclosure via app paths | `app:get-user-data-path`, `app:get-downloads-path` expose filesystem locations | **NONE** — by design, but assists attackers | LOW |

### 6. Main Process — External Communications

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| RCE via shell.openExternal | Malicious URL with dangerous scheme (file://, ms-msdt:, etc.) | **NONE** — no URL scheme validation in `shell:openExternal` handler | CRITICAL — known Electron RCE vector |
| RCE via shell.openPath | Malicious path to executable file | **NONE** — no path validation | HIGH — opens any file with system handler |
| MITM on OpenClaw WebSocket | Attacker intercepts ws:// plaintext connection | **NONE** — uses ws:// not wss:// | HIGH — token stolen in transit, commands injectable |
| Malicious OpenClaw gateway | User connects to attacker-controlled gateway | Token-based auth, but no server certificate validation | MEDIUM — user must add the location, but data integrity not assured |
| Auto-updater supply chain | Attacker compromises GitHub release or performs MITM | HTTPS to GitHub API; macOS code signing; electron-updater 6.7.3 (post-CVE-2024-39698 fix) | LOW — properly configured for GitHub provider |

### 7. Main Process — Credential Storage

| Threat | Attack Vector | Current Mitigation | Risk Level |
|--------|--------------|-------------------|------------|
| SSH password exposure at rest | Attacker reads `locations-credentials.json` | safeStorage encryption (OS keychain-backed) | LOW — properly implemented |
| OpenClaw token exposure at rest | Attacker reads `locations.json` | **NONE** — stored as plaintext in JSON | HIGH — tokens stored in plaintext in userData directory |
| Location config tampering | Attacker modifies `locations.json` to redirect SSH connections | File permissions (OS-level), but no integrity checking | MEDIUM — if userData is writable, connections can be redirected |

## Attack Surface Map: Clave-Specific Integration Points

### Attack Surface 1: PTY → Claude CLI Bridge

```
Renderer                  Main Process               OS
  │                          │                        │
  │ pty:spawn(cwd, opts)     │                        │
  │─────────────────────────>│                        │
  │                          │ node-pty.spawn(         │
  │                          │   zsh, [-l, -c,         │
  │                          │   "claude --session-id  │
  │                          │    <uuid>"])             │
  │                          │───────────────────────>│
  │                          │                        │ zsh process
  │ pty:write(id, data)      │                        │ (user privileges)
  │─────────────────────────>│                        │
  │                          │ pty.write(data)        │
  │                          │───────────────────────>│
```

**Risk:** The renderer controls `cwd`, `initialCommand`, and all PTY write data. A compromised renderer can spawn shells in arbitrary directories and type arbitrary commands. The `dangerousMode` flag adds `--dangerously-skip-permissions` to Claude CLI, removing its own safety guardrails.

**Specific concern:** `initialCommand` with `autoExecute: true` writes command + `\r` (Enter) to the PTY after a delay. There is no validation or sanitization of this command.

### Attack Surface 2: SSH Connection Chain

```
Renderer                Main Process                Remote Machine
  │                        │                           │
  │ location:add(loc)      │                           │
  │───────────────────────>│                           │
  │                        │ locations.json (persist)   │
  │                        │                           │
  │ ssh:connect(locId)     │                           │
  │───────────────────────>│                           │
  │                        │ readFileSync(keyPath)     │
  │                        │ ssh2.connect(host, key)   │
  │                        │──────────────────────────>│
  │                        │                           │
  │ ssh:exec(locId, cmd)   │                           │
  │───────────────────────>│                           │
  │                        │ client.exec(cmd)          │
  │                        │──────────────────────────>│
  │                        │                           │ executes cmd
  │                        │                           │
  │ ssh:open-shell(locId,  │                           │
  │   cwd)                 │                           │
  │───────────────────────>│                           │
  │                        │ channel.write(            │
  │                        │  `cd ${cwd}\n`)           │
  │                        │──────────────────────────>│
```

**Risks:**
1. `privateKeyPath` is an arbitrary filesystem path read via `readFileSync()` — can exfiltrate any file
2. `cd ${cwd}` is direct string interpolation into a shell — classic command injection
3. `ssh:exec` accepts any command string — arbitrary remote code execution by design
4. `location:install-plugin` runs `npm install -g @codika-io/clave-channel && clave-channel install` on remote machines — supply chain risk if npm registry is compromised

### Attack Surface 3: OpenClaw WebSocket Channel

```
Main Process                        OpenClaw Gateway
  │                                      │
  │ ws://host:port                       │
  │─────────────────────────────────────>│
  │ { method: "connect",                 │
  │   auth: { token: "..." } }           │
  │─────────────────────────────────────>│
  │                                      │
  │ JSON.parse(data) ←                   │
  │<─────────────────────────────────────│
  │ Dispatched by type: event/res        │
  │                                      │
  │ { method: "agent",                   │
  │   params: { message: userInput } }   │
  │─────────────────────────────────────>│
```

**Risks:**
1. Plaintext `ws://` protocol — all traffic (including auth token) visible to network attackers
2. No certificate pinning or server identity validation
3. JSON.parse on untrusted network data — currently handles malformed JSON gracefully (try/catch), but parsed data structures are trusted without schema validation
4. Agent message content from gateway is forwarded to renderer and rendered — potential XSS vector if content contains malicious HTML

### Attack Surface 4: shell.openExternal / shell.openPath

```
Renderer                     Main Process                    OS
  │                              │                            │
  │ shell:openExternal(url)      │                            │
  │─────────────────────────────>│                            │
  │                              │ shell.openExternal(url)    │
  │                              │───────────────────────────>│
  │                              │                            │ Opens URL with
  │                              │                            │ default handler
  │                              │                            │ (ANY protocol)
  │                              │                            │
  │ shell:openPath(filePath)     │                            │
  │─────────────────────────────>│                            │
  │                              │ shell.openPath(filePath)   │
  │                              │───────────────────────────>│
  │                              │                            │ Opens file with
  │                              │                            │ system handler
```

**Risk:** This is the single most critical vulnerability pattern. Terminal output can contain links. xterm.js detects URLs and calls `openExternal` directly. A malicious program or Claude CLI output containing a crafted URL (e.g., `file:///etc/passwd`, `ms-msdt:...`) would be opened by the system's default handler. Known CVEs in other Electron apps (Jitsi CVE-2020-25019, DeepChat RCE) exploited exactly this pattern.

## Suggested Audit Order (Prioritized by Risk)

### Phase 1: Critical — Immediate RCE Vectors (Audit First)

| Area | Why First | Specific Checks |
|------|-----------|-----------------|
| `shell.openExternal` / `shell.openPath` | Known Electron RCE pattern; no validation present | Trace all callsites; verify what URL schemes reach the handler; check if terminal link detection can produce dangerous URLs |
| SSH `privateKeyPath` arbitrary file read | Renderer-controlled path → `readFileSync()` with zero validation | Verify no path restriction; assess what files could be exfiltrated |
| SSH `cd ${cwd}` command injection | Direct string interpolation into remote shell command | Confirm no escaping; test injection payloads |
| PTY `initialCommand` injection | Arbitrary command typed into live shell from renderer-controlled input | Trace origin of `initialCommand` values; confirm auto-execute behavior |

### Phase 2: High — Privilege Escalation and Data Exposure

| Area | Why Second | Specific Checks |
|------|-----------|-----------------|
| `sandbox: false` impact assessment | Determines severity multiplier for all renderer-side findings | Confirm renderer has full Node.js access; assess whether sandbox can be enabled |
| IPC input validation gaps | No runtime type checking on any IPC handler | Audit all ~100 channels for parameter handling; identify which accept user-controlled strings |
| Clave file handlers (arbitrary read/write) | absolutePath from renderer with no validation | Verify `clave:read-file`, `clave:write-file`, `clave:read-image` accept any path |
| OpenClaw plaintext WebSocket + token exposure | Auth token sent over ws:// in cleartext | Verify protocol used; check if wss:// is supported; assess token storage |
| `rootCwd` bypass in file manager | Renderer controls both rootCwd and filePath, making path traversal check ineffective | Demonstrate how `rootCwd: "/"` makes `validatePath` a no-op |

### Phase 3: Medium — Defense-in-Depth Issues

| Area | Why Third | Specific Checks |
|------|-----------|-----------------|
| CSP effectiveness | CSP exists but has gaps (`blob:`, `unsafe-inline` for styles) | Verify CSP blocks actual XSS payloads; check if `blob:` can be abused |
| `dangerouslySetInnerHTML` via shiki | HTML from syntax highlighter injected into DOM | Verify shiki's output is pre-escaped; test with crafted file content |
| OpenClaw token stored in plaintext | `locations.json` has tokens as plain strings (not safeStorage-encrypted) | Verify file permissions; compare with SSH password handling |
| IPC sender origin verification | No `event.senderFrame` or `event.sender.getURL()` checks | Identify if any context (iframes, devtools) could send unauthorized IPC |
| macOS entitlements | `allow-jit`, `allow-unsigned-executable-memory`, `allow-dyld-environment-variables` | Assess if entitlements are overly permissive for the app's needs |
| Auto-updater configuration | electron-updater 6.7.3 with GitHub provider | Verify version is post-CVE-2024-39698; check signature verification on macOS |

### Phase 4: Low — Supply Chain and Configuration

| Area | Why Last | Specific Checks |
|------|---------|-----------------|
| npm dependency audit | Supply chain risk from 30+ dependencies | `npm audit`; check for known vulnerabilities in node-pty, ssh2, ws, simple-git |
| Build pipeline review | postinstall scripts, build scripts | Review `scripts/release.sh`; check for suspicious postinstall hooks in deps |
| Dev mode exposure | `ELECTRON_RENDERER_URL` env var, devTools availability | Verify dev-only code paths don't leak into production |
| Notification handler | `notification:show` accepts options from renderer | Verify no injection vectors in notification content |
| Permission request handlers | No `setPermissionRequestHandler` configured | Assess what permissions (camera, microphone, geolocation) the renderer can request |

## Key Architectural Findings

### Finding 1: sandbox: false Amplifies Every Vulnerability

With `sandbox: false`, a successful XSS in the renderer grants the attacker full Node.js access (file system, child_process, network). In a sandboxed renderer, XSS would only give access to the explicitly exposed IPC channels. This setting is the single highest-impact configuration decision and should be the first thing assessed for whether it can be changed.

**Why it matters for Clave specifically:** The app displays file contents (some with `dangerouslySetInnerHTML`), renders terminal output, and processes Markdown. Each of these is a potential XSS injection point that becomes an RCE with `sandbox: false`.

### Finding 2: The IPC Surface is Trust-Everything

No IPC handler validates its inputs at runtime. TypeScript types provide compile-time safety but are erased at runtime. The preload script passes all arguments through without transformation. Every handler trusts that:
- Paths are legitimate paths (not `../../etc/shadow`)
- IDs correspond to valid sessions/connections
- Commands are safe to execute
- Data is the expected shape

This is the architectural root cause behind most individual findings.

### Finding 3: Defense Inconsistency

Some areas show security awareness (Claude history handlers have `assertInsideProjectsRoot()`; file manager has `validatePath()`; CSP is configured), while adjacent areas have none (clave file handlers have no path validation; `shell.openExternal` has no URL validation; SSH has no path or command validation). This inconsistency suggests security was applied ad-hoc rather than systematically.

### Finding 4: OpenClaw is the Weakest External Integration

The OpenClaw connection uses plaintext WebSocket (`ws://`), stores auth tokens in plaintext JSON, trusts all data from the gateway without schema validation, and forwards agent message content to the renderer for display. A network attacker on the same LAN could intercept tokens, inject malicious agent responses, or perform session hijacking.

## Sources

- [Electron Security Documentation](https://www.electronjs.org/docs/latest/tutorial/security)
- [Electron Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)
- [Doyensec: electron-updater Signature Bypass](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html)
- [CVE-2024-39698: electron-updater Code Signing Bypass](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq)
- [Benjamin Altpeter: shell.openExternal Dangers](https://benjamin-altpeter.de/shell-openexternal-dangers/)
- [Doyensec: Electron APIs Misuse](https://blog.doyensec.com/2021/02/16/electron-apis-misuse.html)
- [DeepChat openExternal RCE via XSS](https://blog.securelayer7.net/deepchat-openexternal-rce-via-xss-in-electron/)
- [Jitsi Meet Electron RCE (CVE-2020-25019)](https://benjamin-altpeter.de/jitsi-meet-electron-rce-shell-openexternal/)
- [Breaking Electron Context Isolation](https://securityonline.info/electron-security-vulnerabilities-sandbox-escape-context-isolation/)
- [Deepstrike: Penetration Testing of Electron Apps](https://deepstrike.io/blog/penetration-testing-of-electron-based-applications)

---

*Architecture threat model: 2026-05-02*
