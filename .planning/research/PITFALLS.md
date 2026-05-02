# Domain Pitfalls: Electron Security Audit

**Domain:** Security audit of Electron desktop app (Clave) with PTY/shell spawning, SSH management, WebSocket client, and auto-updater
**Researched:** 2026-05-02
**Overall confidence:** HIGH

---

## Critical Pitfalls

Mistakes that cause missed vulnerabilities, false sense of security, or invalid audit conclusions.

### Pitfall 1: Treating `sandbox: false` as a Single Finding Instead of an Architecture Multiplier

**What goes wrong:** The audit flags `sandbox: false` as one finding, assigns it a severity rating, and moves on. In reality, disabled sandbox fundamentally changes the threat model for *every other finding*. With sandbox off, any XSS in the renderer has full Node.js access -- meaning every `dangerouslySetInnerHTML`, every IPC handler, and every content injection point becomes a direct path to arbitrary code execution. Auditors who treat it as an isolated config issue undercount the actual attack surface by an order of magnitude.

**Why it happens:** Auditors follow checklists (like Electronegativity or Doyensec's Electron security checklist) that list `sandbox: false` as one checkbox item among many. The cascading effect on all other findings is not captured by item-level severity ratings.

**Consequences for Clave audit:** Clave has `sandbox: false` (confirmed in `src/main/index.ts:36`), three `dangerouslySetInnerHTML` call sites (`FileContentRenderer.tsx:229`, `FilePreview.tsx:347`, `MarkdownRenderer.tsx:27`), and no Content Security Policy whatsoever. If the audit treats these as three separate medium-severity findings, it misses that together they form a single critical attack chain: malicious content in a viewed file -> XSS via shikijs bypass -> full Node.js access -> arbitrary code execution with user privileges.

**Warning signs (how to detect early):**
- Audit findings are rated individually without cross-referencing the sandbox state
- `sandbox: false` appears as a "configuration" finding rather than an "architecture" finding
- XSS findings are rated "medium" because "contextIsolation is enabled"

**Prevention strategy:**
- Rate all renderer-side injection findings as if sandbox is disabled (because it is)
- Create a dedicated "sandbox-off impact matrix" that maps every renderer vulnerability to its worst-case with full Node access
- In the final report, present sandbox-off as the foundational finding that elevates all others

**Audit phase:** Phase 1 (IPC surface audit) -- establish the sandbox state first, then use it as a lens for all subsequent findings.

---

### Pitfall 2: Auditing IPC Channels Without Tracing the Full Renderer-to-Privilege Chain

**What goes wrong:** The audit catalogs all `ipcMain.handle` and `ipcMain.on` handlers, notes there is no input validation, and files a finding. But it stops at the IPC boundary without tracing what each handler actually does -- which ones spawn shells, which ones read arbitrary files, which ones execute remote commands. The result is a generic "no IPC validation" finding instead of a precise "renderer can execute arbitrary commands on any connected SSH server via `ssh:exec` with zero validation" finding.

**Why it happens:** Electron apps expose dozens of IPC channels (Clave has 60+ exposed via `contextBridge`). Auditors inventory the surface area but lack time or discipline to trace each channel from renderer call site -> preload bridge -> IPC handler -> privileged operation. The most dangerous channels get buried in the same list as benign ones.

**Consequences for Clave audit:** The `ssh:exec` handler (`ssh-handlers.ts:19`) passes a renderer-supplied `command` string directly to `sshManager.exec()`, which calls `client.exec(command)` on the SSH connection with zero sanitization. This means any code running in the renderer can execute arbitrary commands on any connected remote machine. Similarly, `shell:openExternal` (`shell-handlers.ts:5-7`) passes URLs directly to `shell.openExternal()` without scheme validation -- a known RCE vector (CVE-2020-25019 in Jitsi Meet, documented extensively by Benjamin Altpeter). The `shell:openPath` handler opens arbitrary file paths. The `clave:read-image` handler reads any file on disk and returns its contents as a data URL. None of these validate sender identity via `event.sender`.

**Warning signs:**
- IPC findings are generic ("no input validation") rather than per-handler
- No distinction between read-only IPC handlers and write/execute handlers
- The `ssh:exec` handler is not called out separately from other SSH handlers

**Prevention strategy:**
- Tier IPC handlers by privilege level: T1 (can execute code/commands), T2 (can read/write files), T3 (UI state only)
- For every T1 handler, trace the full chain and document the exact exploit scenario
- Verify sender identity checking: does any handler check `event.sender` against the known `mainWindow.webContents.id`? (In Clave: none do)

**Audit phase:** Phase 1 (IPC surface audit) -- this IS the IPC audit, not an afterthought.

---

### Pitfall 3: Missing the Unencrypted WebSocket Connection to OpenClaw

**What goes wrong:** The audit checks HTTPS usage for the auto-updater and general network calls but overlooks that the OpenClaw WebSocket client connects via `ws://` (plaintext), not `wss://` (TLS). The connection is constructed in `agent-handlers.ts:29` as `ws://${loc.host}:${loc.openclawPort}` -- hardcoded to unencrypted WebSocket. The connection carries authentication tokens (`loc.openclawToken`), operator-level commands with admin scopes, and agent chat messages.

**Why it happens:** Auditors focus on HTTP/HTTPS for web requests and the auto-updater (which uses HTTPS via GitHub Releases). WebSocket connections are a separate transport that auditors often overlook because they do not appear in typical HTTP traffic analysis. The `ws://` prefix is easy to miss in a code review if you are searching for `http://` patterns.

**Consequences for Clave audit:** An attacker on the same network can intercept the OpenClaw authentication token, read/inject agent commands, and potentially gain operator-level access to the remote OpenClaw gateway. The connection also transmits the Clave version, platform, and client capabilities in the handshake. Since the connection has auto-reconnect with exponential backoff, a MITM can persistently intercept traffic.

**Warning signs:**
- Network audit only checks HTTP endpoints, not WebSocket connections
- No mention of `ws://` vs `wss://` in findings
- OpenClaw client is treated as "remote feature, out of scope" rather than an active attack surface

**Prevention strategy:**
- Grep for `ws://` and `new WebSocket` in addition to `http://` patterns
- Audit all outbound connections including WebSocket, SSH, and IPC-over-network
- Check whether the `ws` library's TLS options are configured (`rejectUnauthorized`, `ca`, certificate pinning)

**Audit phase:** Phase 2 (Network audit) -- must be explicitly scoped to include WebSocket alongside HTTP.

---

### Pitfall 4: Accepting `safeStorage` as "Encrypted Credential Storage" Without Understanding Its Limitations

**What goes wrong:** The audit sees that Clave uses `safeStorage.encryptString()` for SSH passwords (`location-manager.ts:51`) and reports "credentials are encrypted at rest using Electron's safeStorage API." This sounds secure. It is not -- on macOS, `safeStorage` uses the Keychain, which is unlocked for all apps running as the current user once the user logs in. On Linux, if no secret store is available, `safeStorage` falls back to a hardcoded plaintext password for encryption. The API's security guarantees are far weaker than its name implies.

**Why it happens:** `safeStorage` is Electron's official credential storage API. Auditors trust the framework's naming and documentation without investigating the platform-specific implementation. The Electron documentation itself has been criticized (GitHub issue #42318) for not adequately documenting these limitations.

**Consequences for Clave audit:** SSH passwords stored via `safeStorage` in `locations-credentials.json` are accessible to any application running as the current user on macOS. The audit would incorrectly give Clave a passing grade on credential storage when the actual protection is "any co-resident app can decrypt these passwords." Additionally, the credentials file is a plain JSON file in `userData` with no file permission restrictions beyond the OS default.

**Warning signs:**
- Credential storage finding says "uses Electron safeStorage" without platform-specific analysis
- No mention of Keychain unlock behavior on macOS
- No mention of the Linux fallback to hardcoded key

**Prevention strategy:**
- Document the actual encryption mechanism per platform (AES-128-CBC with platform-specific key derivation)
- Test whether another app running as the same user can call `safeStorage.decryptString()` on the stored data
- Check file permissions on `locations-credentials.json` -- are they 0600 or default?
- Note that `safeStorage` protects against offline disk access (e.g., stolen laptop) but not against co-resident malware

**Audit phase:** Phase 3 (Credential storage audit) -- needs platform-specific analysis, not just API-level review.

---

### Pitfall 5: Overlooking Path Traversal in IPC Handlers That Accept Absolute Paths

**What goes wrong:** The audit finds the `validatePath()` function in `file-manager.ts` and checks that it prevents traversal via relative paths (it does: `resolved.startsWith(rootCwd)` check). But multiple other IPC handlers accept *absolute paths* directly from the renderer and use them without any validation:

- `clave:read-file` accepts `absolutePath` and reads any file: `fs.readFileSync(absolutePath, 'utf-8')`
- `clave:read-image` accepts `absolutePath` and returns any file as a data URL
- `clave:write-file` accepts `absolutePath` and writes to any location
- `shell:openPath` opens any path via the OS
- `shell:showItemInFolder` reveals any path in Finder
- `clave:file-exists` checks existence of any path
- `clave:watch-file` watches any path for changes

The renderer can read `/etc/shadow`, `~/.ssh/id_rsa`, browser credential databases, or any other file the user can access.

**Why it happens:** Auditors focus on the `file-manager.ts` path validation (which works correctly for its scope) and assume all file access goes through it. They do not trace every IPC handler that touches the filesystem independently. The `clave:*` handlers in `clave-file-handlers.ts` were added as a separate feature and bypass the file-manager entirely.

**Consequences for Clave audit:** If the audit only reviews `file-manager.ts`, it will conclude "file access is properly validated" while missing that 7+ other IPC handlers provide unrestricted filesystem access. Combined with `sandbox: false`, any XSS can read the user's SSH keys, browser passwords, and any other sensitive file.

**Warning signs:**
- Audit mentions `validatePath()` as a positive finding without checking coverage
- No per-handler filesystem access inventory
- `clave-file-handlers.ts` not listed in the file-access audit scope

**Prevention strategy:**
- Create a complete inventory of every IPC handler that touches `fs.*` or `shell.*` APIs
- For each one, document: what paths does it accept? Who controls the input? What validation exists?
- Cross-reference with the preload bridge to confirm which handlers are renderer-accessible

**Audit phase:** Phase 1 (IPC surface audit) and Phase 2 (File system access audit) -- requires both.

---

### Pitfall 6: Failing to Audit the SSH `exec` Handler as a Remote Code Execution Vector

**What goes wrong:** The SSH audit focuses on connection security (key handling, authentication, host verification) and overlooks that the `ssh:exec` IPC handler is essentially a "run any command on the remote server" API exposed to the renderer. The handler at `ssh-handlers.ts:19` accepts a raw `command` string from the renderer and passes it directly to `client.exec(command)`. There is no command allowlist, no parameterization, and no sanitization.

**Why it happens:** Auditors treat SSH as a "connection" feature and focus on the connection establishment (key storage, host verification). The `exec` capability is seen as "that is what SSH does" rather than as an IPC-exposed privilege escalation. In a web app, this would be equivalent to an endpoint that runs `eval()` on user input.

**Consequences for Clave audit:** Any code running in the renderer (including XSS payloads) can execute arbitrary commands on any SSH-connected remote machine. This is the highest-impact finding in the entire codebase -- it chains sandbox bypass + IPC passthrough + remote code execution. An attacker who achieves XSS in the renderer can pivot to every connected remote server.

**Warning signs:**
- SSH audit section focuses on connection/key security but not post-connection capabilities
- `ssh:exec` is listed alongside `ssh:connect` and `ssh:disconnect` as an equivalent-severity finding
- No mention of command injection or the lack of command allowlisting

**Prevention strategy:**
- Explicitly audit what each SSH handler allows after connection is established
- Rate `ssh:exec` as the highest-severity finding if no command allowlist exists
- Trace all renderer call sites that invoke `ssh:exec` to understand intended commands
- Check if `ssh:shell-write` (which writes arbitrary data to an open shell channel) has the same implications

**Audit phase:** Phase 1 (IPC surface audit) -- the exec handler IS the finding, not the SSH connection.

---

## Moderate Pitfalls

### Pitfall 7: Ignoring the Auto-Updater Downgrade and TOCTOU Attack Vectors

**What goes wrong:** The audit confirms that `electron-updater` uses HTTPS (via GitHub Releases) and that code signing is configured, then marks the auto-updater as secure. But `electron-updater` has a documented history of signature bypass vulnerabilities (Doyensec, Feb 2020; GHSA-9jxc-qjr9-vjxq). More importantly, the default configuration does not protect against downgrade attacks (serving an older, vulnerable version) or TOCTOU attacks (replacing the verified binary between signature check and installation).

**Why it happens:** The auto-updater is a solved-seeming problem -- "it uses HTTPS and code signing, what else is there?" Auditors do not dig into the specific `electron-updater` version, its known CVEs, or the attack classes it does not address.

**Prevention strategy:**
- Check the `electron-updater` version against known CVEs (Clave uses `^6.7.3` -- verify this includes the signature bypass fix from `6.3.0-alpha.6`)
- Verify the update manifest format and whether version downgrade is possible
- Check for TOCTOU mitigation: are the downloaded binary and the installed binary verified atomically?
- Review whether `autoUpdater.autoInstallOnAppQuit = true` could be exploited by a local attacker who replaces the downloaded update before quit

**Audit phase:** Phase 4 (Auto-updater audit).

---

### Pitfall 8: Not Auditing the `will-navigate` Handler for Bypass Completeness

**What goes wrong:** The audit sees the `will-navigate` handler in `src/main/index.ts:57-69` and notes it blocks navigation. But it misses that the handler allows navigation to `clave://` URLs (by calling `event.preventDefault()` after the check, meaning it still processes the URL) and to the dev server URL in dev mode. More critically, `will-navigate` does not cover all navigation types -- in some Electron versions, `window.location` assignments or meta refresh tags may not trigger `will-navigate`.

**Why it happens:** Auditors treat `will-navigate` as a comprehensive navigation guard. Electron's documentation notes that `will-navigate` is emitted when `window.location` or a link click tries to navigate, but edge cases exist with iframes, `about:blank`, and meta refreshes.

**Prevention strategy:**
- Verify that `will-navigate` covers all navigation methods in the current Electron version (v39)
- Check if `setWindowOpenHandler` (which Clave does implement) covers popup-based bypasses
- Confirm the `clave://` protocol is not registered as a custom scheme that could be exploited
- Note that the `setWindowOpenHandler` correctly validates `https:` and `http:` schemes -- but the `shell:openExternal` IPC handler does NOT

**Audit phase:** Phase 2 (Network/navigation audit).

---

### Pitfall 9: Auditing `dangerouslySetInnerHTML` in Isolation Without Checking the HTML Source Chain

**What goes wrong:** The audit flags three `dangerouslySetInnerHTML` call sites and recommends "sanitize HTML before rendering." But it does not trace where the HTML comes from. The shikijs library generates syntax-highlighted HTML from file content. If an attacker controls file content (which they do -- Clave reads files from the filesystem and renders them), the question is whether shikijs properly escapes all content or has any XSS bypass. The audit needs to evaluate shikijs's escaping, not just flag the React pattern.

**Why it happens:** `dangerouslySetInnerHTML` is a well-known checklist item. Auditors flag it and move on without investigating whether the HTML source is actually dangerous.

**Prevention strategy:**
- Trace the HTML generation chain: file content -> shikijs tokenizer -> HTML output -> dangerouslySetInnerHTML
- Check shikijs's escaping strategy: does it handle all HTML special characters? Does it have known XSS bypasses?
- Check the `react-markdown` + `MarkdownRenderer.tsx` chain separately -- does the markdown renderer sanitize HTML in markdown input?
- Note that the absence of a Content Security Policy means even a minor escaping failure becomes full XSS

**Audit phase:** Phase 1 (IPC surface audit) for the rendering chain; Phase 2 for the CSP absence.

---

### Pitfall 10: Treating the PTY Spawn as a Single Attack Vector Instead of Auditing Command Construction

**What goes wrong:** The audit notes that Clave spawns PTY sessions via `node-pty` and that shell access is inherent to the app's purpose. It stops there. But the PTY spawn in `pty-manager.ts:100-194` constructs shell command arguments from renderer-supplied options -- including `options.resumeSessionId`, `options.claudeSessionId`, `options.initialCommand`, and `options.dangerousMode`. If any of these values are attacker-controlled, they could inject arguments into the spawned command.

**Why it happens:** Terminal emulators are expected to run shells. Auditors accept this as intended behavior without examining how the shell command is constructed or whether the renderer can influence the command arguments.

**Prevention strategy:**
- Trace every field in `PtySpawnOptions` from renderer through preload to PTY spawn
- Check if `resumeSessionId` or `claudeSessionId` could contain shell metacharacters (they are UUIDs in normal flow, but the IPC handler accepts arbitrary strings)
- Audit `initialCommand` -- this is a renderer-supplied string that gets written directly to the PTY with `\r` appended for auto-execute. Any code in the renderer can execute arbitrary shell commands via this parameter
- Check `--dangerously-skip-permissions` flag -- can the renderer force this on?

**Audit phase:** Phase 1 (IPC surface / PTY audit).

---

### Pitfall 11: Missing the SSH Private Key Path Traversal

**What goes wrong:** The audit notes SSH private key handling but does not investigate where `config.privateKeyPath` comes from. The path originates from the location manager, which stores it in `locations.json` in `userData`. The value is user-supplied via the Settings UI. But crucially, the `readFileSync(config.privateKeyPath)` call in `ssh-manager.ts:59` has no path validation whatsoever -- no check that it is under `~/.ssh/`, no check that it is a valid key file, no symlink resolution.

**Why it happens:** The private key path is "user-configured" so auditors assume it is trusted. But in the threat model where the renderer is compromised (which is realistic given `sandbox: false`), the renderer can call `location:add` or `location:update` to set an arbitrary `privateKeyPath`, then trigger `ssh:connect` to read any file on disk and exfiltrate it via the SSH connection or error messages.

**Prevention strategy:**
- Document the full chain: renderer -> `location:add` IPC -> stores privateKeyPath -> `ssh:connect` -> `readFileSync(privateKeyPath)` -> sends to remote server
- Note that this is an arbitrary file read primitive accessible from the renderer
- Check if the SSH connection error messages leak file contents on authentication failure

**Audit phase:** Phase 1 (IPC surface audit) and Phase 3 (Credential handling audit).

---

## Minor Pitfalls

### Pitfall 12: Overlooking `shell:openPath` as a Separate Vector from `shell:openExternal`

**What goes wrong:** The audit flags `shell:openExternal` (well-known dangerous API) but misses that `shell:openPath` (`shell-handlers.ts:31`) is equally dangerous. `shell.openPath()` opens a file using the OS default handler. On macOS, this can execute `.app` bundles, `.command` files, and AppleScript. The handler accepts any path from the renderer with zero validation.

**Prevention strategy:**
- Audit `shell:openPath` with the same rigor as `shell:openExternal`
- Check if the renderer passes user-controlled paths to this handler
- Note that `shell:showItemInFolder` is safer (reveals in Finder) but still leaks path existence

**Audit phase:** Phase 1 (IPC surface audit).

---

### Pitfall 13: Not Checking macOS Entitlements for Excessive Privileges

**What goes wrong:** The audit focuses on Electron configuration and source code but does not review the macOS entitlements (`build/entitlements.mac.plist`). Clave requests `com.apple.security.cs.allow-jit`, `com.apple.security.cs.allow-unsigned-executable-memory`, and `com.apple.security.cs.allow-dyld-environment-variables`. The last one is particularly concerning -- it allows `DYLD_INSERT_LIBRARIES` to work, which means a local attacker can inject a dynamic library into the Clave process.

**Why it happens:** Entitlements are a build-time concern that auditors overlook in source-code-focused reviews. They are in a plist file in the `build/` directory, not in TypeScript source.

**Prevention strategy:**
- Review `build/entitlements.mac.plist` as part of the build pipeline audit
- Flag `allow-dyld-environment-variables` as it enables library injection attacks
- Determine if `allow-unsigned-executable-memory` is actually required (likely for V8 JIT in Electron)

**Audit phase:** Phase 5 (Build pipeline / code signing audit).

---

### Pitfall 14: Assuming `contextIsolation` Compensates for `sandbox: false`

**What goes wrong:** The audit notes that `contextIsolation` is enabled (it is the default in Electron 12+) and presents it as a mitigating control for the disabled sandbox. This is misleading. Context isolation prevents the renderer's JavaScript from accessing the preload script's variables -- but with `sandbox: false`, the renderer process still has full Node.js API access. Context isolation protects against prototype pollution attacks on the preload script; it does not prevent the renderer from calling `require('child_process').exec()` if sandbox is disabled.

**Why it happens:** Electron's security documentation discusses contextIsolation and sandbox as related but distinct protections. Auditors conflate them, believing one compensates for the other.

**Prevention strategy:**
- Document exactly what contextIsolation protects (preload script isolation) vs what sandbox protects (Node.js API access)
- Verify whether `sandbox: false` actually allows `require()` in the renderer context or just in the preload -- in Clave's case, with `nodeIntegration` at default (false) but sandbox disabled, the renderer cannot directly `require()` but the preload script has unrestricted Node access, and any preload-exposed API becomes the attack surface

**Audit phase:** Phase 1 (Architecture review) -- must be established before assessing individual findings.

---

### Pitfall 15: Skipping the `net:check-port` Handler as "Benign"

**What goes wrong:** The `net:check-port` IPC handler (`shell-handlers.ts:9-29`) accepts a port number from the renderer and attempts TCP connections to `127.0.0.1` and `::1`. This looks harmless for its intended purpose (checking if a localhost dev server is running). But with no rate limiting and no port range validation, the renderer can use this as a local port scanner -- enumerating every listening service on the machine. On shared hosts or in enterprise environments, this leaks information about running services.

**Prevention strategy:**
- Note this as a low-severity information disclosure finding
- Recommend restricting the port range to common dev server ports (3000-9999) or adding a rate limiter
- In the context of `sandbox: false`, this is moot (the renderer could do its own port scanning), but it matters for defense-in-depth

**Audit phase:** Phase 2 (Network audit).

---

### Pitfall 16: Not Auditing the Credential File Permissions

**What goes wrong:** The audit confirms that credentials are encrypted via `safeStorage` but does not check the permissions on the files that store them. Both `locations.json` (contains SSH hostnames, usernames, key paths) and `locations-credentials.json` (contains encrypted passwords) are written with `fs.writeFileSync()` in `location-manager.ts`, which uses the default umask. On most systems, this means the files are world-readable (0644). Any local process can read the encrypted credentials and the connection metadata.

**Prevention strategy:**
- Check the actual file permissions on the credential files after they are created
- Verify whether `safeStorage` encryption is sufficient if the encrypted blob is readable by other processes (it is, on macOS, because any same-user app can call `safeStorage.decryptString()` via its own Electron instance)
- Recommend explicit `fs.chmodSync(path, 0o600)` after writing credential files

**Audit phase:** Phase 3 (Credential storage audit).

---

## Phase-Specific Warnings

| Audit Phase | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| Phase 1: IPC Surface | Treating all 60+ IPC handlers with equal priority instead of tiering by privilege | Create T1/T2/T3 tiers; trace all T1 handlers (ssh:exec, pty:spawn, shell:openExternal, shell:openPath, fs:write-file, clave:write-file) end-to-end |
| Phase 1: IPC Surface | Missing that `clave:read-image` and `clave:read-file` are arbitrary file read primitives | Inventory every handler that calls `fs.readFileSync` or `fs.readFile` with renderer-supplied paths |
| Phase 2: Network | Only checking HTTP, missing WebSocket (`ws://` in openclaw-client) | Grep for `ws://`, `new WebSocket`, `wss://` in all source |
| Phase 2: Network | Accepting HTTPS as sufficient for auto-updater without checking for downgrade attacks | Verify version pinning and downgrade prevention in electron-updater config |
| Phase 3: Credentials | Accepting safeStorage as sufficient without platform-specific analysis | Document Keychain unlock behavior on macOS; test Linux fallback |
| Phase 3: Credentials | Missing that `privateKeyPath` is an arbitrary file read vector | Trace from location:add -> SSH connect -> readFileSync |
| Phase 4: Dependencies | Only running `npm audit` without checking postinstall scripts | Audit `scripts` in `package.json` AND in every dependency's `package.json` |
| Phase 5: Build Pipeline | Missing macOS entitlements review | Read `build/entitlements.mac.plist` -- flag `allow-dyld-environment-variables` |
| Phase 5: Build Pipeline | Not checking electron-builder config for ASAR integrity | Verify whether `asar` is signed and whether the unpack pattern (`asarUnpack: resources/**`) creates exploitable unprotected files |

---

## Sources

- [Electron Official Security Documentation](https://www.electronjs.org/docs/latest/tutorial/security) -- HIGH confidence
- [The Dangers of Electron's shell.openExternal() -- Benjamin Altpeter](https://benjamin-altpeter.de/shell-openexternal-dangers/) -- HIGH confidence
- [Signature Validation Bypass Leading to RCE in Electron-Updater -- Doyensec](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html) -- HIGH confidence
- [Building a Secure Electron Auto-Updater -- Doyensec](https://blog.doyensec.com/2026/02/16/electron-safe-updater.html) -- HIGH confidence
- [Electron APIs Misuse: An Attacker's First Choice -- Doyensec](https://blog.doyensec.com/2021/02/16/electron-apis-misuse.html) -- HIGH confidence
- [RCE in Jitsi Meet Electron via shell.openExternal -- CVE-2020-25019](https://benjamin-altpeter.de/jitsi-meet-electron-rce-shell-openexternal/) -- HIGH confidence
- [Electron safeStorage Limitations -- GitHub Issue #42318](https://github.com/electron/electron/issues/42318) -- MEDIUM confidence
- [Breaking electron-store's encryption -- Jesse Li](https://blog.jse.li/posts/electron-store-encryption/) -- MEDIUM confidence
- [Hunting Common Misconfigurations in Electron Apps -- Cobalt](https://www.cobalt.io/blog/common-misconfigurations-electron-apps-part-1) -- MEDIUM confidence
- [Design A Reasonably Secure Electron Framework -- Bishop Fox](https://bishopfox.com/blog/reasonably-secure-electron) -- HIGH confidence
- [Electron App Security Risks and CVE Case Studies -- SecureLayer7](https://blog.securelayer7.net/electron-app-security-risks/) -- MEDIUM confidence
- [Electron Process Sandboxing Documentation](https://www.electronjs.org/docs/latest/tutorial/sandbox) -- HIGH confidence
- [WebSocket Security Guide -- WebSocket.org](https://websocket.org/guides/security/) -- MEDIUM confidence
- [Code Signing Bypass in electron-updater -- GHSA-9jxc-qjr9-vjxq](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq) -- HIGH confidence

---

*Pitfalls audit: 2026-05-02*
