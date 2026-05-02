# Feature Landscape: Electron App Security Audit

**Domain:** Security audit of a desktop Electron app (Clave) that spawns PTY processes, connects via SSH, has a WebSocket client, uses auto-updater, accesses the file system, and has sandbox disabled
**Researched:** 2026-05-02

---

## Table Stakes

Features users (audit consumers) expect. Missing any of these means the audit is incomplete.

### 1. IPC Surface Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Enumerate all IPC channels | Core Electron attack surface; IPC is the bridge between untrusted renderer and privileged main process | Medium | 18 IPC handler files under `src/main/ipc-handlers/` -- each must be individually inventoried |
| Validate IPC sender origin checks | Prevents renderer-to-main privilege escalation (CVE pattern in WhatsApp, Signal, others) | Medium | PROJECT.md already flags "No IPC input validation or sender origin checks" |
| Audit preload `contextBridge.exposeInMainWorld` surface | Determines what the renderer can invoke; overly broad exposure = RCE surface | Medium | Single preload at `src/preload/index.ts` -- every exposed function is an entry point |
| Check for raw `ipcRenderer` exposure | Exposing `ipcRenderer.on` or `ipcRenderer.send` directly gives renderer full IPC access | Low | Must confirm only scoped functions are exposed, not raw channel access |

**Dependency:** This is foundational. Nearly every other audit area connects back to IPC as the escalation vector.

### 2. Sandbox and Process Isolation Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Document `sandbox: false` impact | With sandbox disabled, any XSS in renderer has direct Node.js access -- this is the single largest risk amplifier | Low | Confirmed in webPreferences; PROJECT.md flags this explicitly |
| Check `nodeIntegration` setting | If true alongside disabled sandbox, renderer has unrestricted Node.js primitives | Low | Must verify the actual BrowserWindow config in `src/main/index.ts` |
| Verify `contextIsolation` is enabled | Without it, preload and renderer share the same JS context -- prototype pollution leads to RCE | Low | Should be true by default since Electron 12, but must verify not overridden |
| Check `webSecurity` setting | If disabled, same-origin policy is gone | Low | Quick check in BrowserWindow options |

**Dependency:** Sandbox status determines the severity of every other finding. XSS is "medium" with sandbox; "critical" without it.

### 3. shell.openExternal URL Validation

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Audit URL scheme allowlist | Without protocol filtering, `shell.openExternal` is an RCE primitive on all platforms | Low | PROJECT.md flags "No URL scheme validation on shell:openExternal"; IPC handler in `shell-handlers.ts` |
| Check for user-controlled URL input | If renderer can pass arbitrary URLs to openExternal, any XSS chains to RCE | Low | Must trace data flow from renderer to the IPC call |

**Dependency:** Severity depends on sandbox status (table stakes item 2). Without sandbox, this is critical.

### 4. PTY Spawn Chain Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Audit PTY spawn arguments | Command injection via unsanitized args to `node-pty` spawn is RCE | Medium | `pty-manager.ts` spawns `/bin/zsh -l -c claude` -- must verify no user input reaches spawn args |
| Verify privilege level | PTY processes inherit parent process permissions; must confirm no privilege escalation | Low | All PTY children run as the Electron app's user |
| Check for environment variable injection | Malicious env vars passed to PTY can alter shell behavior | Medium | Must check what env is passed in `pty-manager.ts` spawn options |
| Audit terminal data flow | Terminal output flows from PTY to renderer via IPC; check for injection in both directions | High | xterm.js renders PTY output -- any control sequence injection could be an issue |

**Dependency:** PTY audit requires IPC audit results (item 1) to understand how renderer triggers PTY operations.

### 5. File System Access Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Map all file read/write operations | Identify every path the app touches outside its own data directory | Medium | `file-manager.ts`, `fs-handlers.ts`, `claude-history.ts`, inventory scanners all do FS operations |
| Check path traversal protections | User-controlled paths without canonicalization = arbitrary file read/write | Medium | PROJECT.md flags "SSH private key read without path validation" |
| Audit `~/.claude/` access scope | Determine if app reads more than it should from Claude's config directory | Medium | Reads `~/.claude/projects/` JSONL, plugins from `~/.claude/plugins/`, Claude MD files |
| Check for sensitive file exposure | Does the app read `.env`, SSH keys, credentials, or other secrets unnecessarily? | Medium | SSH manager reads private keys; must verify path constraints |

**Dependency:** Path traversal findings feed into SSH audit (item 6) and credential storage audit (item 8).

### 6. SSH Connection Security

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Audit SSH key handling | How are private keys read, stored in memory, and cleaned up? | Medium | `ssh-manager.ts` handles connections; `ssh-handlers.ts` exposes IPC |
| Check host key verification | Missing host key verification = MITM vulnerability | Medium | Must check if ssh2 client verifies server identity or auto-accepts |
| Audit connection parameter validation | Unvalidated host/port/user from renderer could target internal networks | Medium | Renderer sends connection params via IPC; must verify validation |
| Check for credential leakage in logs/state | SSH credentials should never appear in logs, IPC messages, or renderer state | Low | Check what gets sent back to renderer after connection |

**Dependency:** Connects to IPC audit (how SSH operations are triggered) and credential storage (how keys are persisted).

### 7. Auto-Updater Security

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Verify update transport security (TLS) | HTTP update checks = trivial MITM to serve malicious updates | Low | Uses electron-updater against GitHub Releases (HTTPS by default) |
| Check signature/hash verification | Unsigned updates can be tampered with in transit or at rest | Medium | Must check electron-updater version and configuration for signature validation |
| Audit update manifest integrity | Compromised manifest can downgrade to vulnerable versions | Medium | Public GitHub repo means manifest is publicly accessible |
| Check for downgrade attack protection | Rollback to older, vulnerable versions should be prevented | Medium | Must verify version comparison logic |
| Verify Electron fuses configuration | `runAsNode`, `enableNodeCliInspectArguments` fuses should be disabled in production | Medium | `auto-updater.ts` handles the update flow |

**Dependency:** Update mechanism is independent of other areas but its severity is amplified by the public repo (noted in CLAUDE.md: "Repo must be public for electron-updater").

### 8. Credential and Secret Storage

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Audit `safeStorage` usage | Verify encryption is actually applied to all stored secrets | Medium | App uses Electron's safeStorage which delegates to macOS Keychain |
| Check for plaintext secrets in config/state | Secrets in JSON files, localStorage, or Zustand stores are exposed | Medium | Check session store, preferences, and any persisted state |
| Verify build-time secret handling | `.env` with signing credentials must not leak into builds | Low | CLAUDE.md documents signing secrets in `.env` (not committed) |
| Audit memory handling of secrets | SSH keys and tokens should be zeroed after use, not left in heap | High | Difficult in JS/V8 due to garbage collection, but best-effort matters |

**Dependency:** Connects to SSH audit (key storage) and file system audit (where secrets are written).

### 9. Network Communication Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Inventory all outbound connections | Every endpoint the app contacts must be identified and justified | Medium | OpenClaw WebSocket, GitHub (updater), any other endpoints |
| Verify TLS on all connections | Any plaintext connection is a data exposure risk | Low | Check WebSocket uses WSS, HTTP uses HTTPS |
| Audit WebSocket client security | Origin validation, authentication, reconnection behavior | Medium | `openclaw-client.ts` connects to remote gateways |
| Check for data exfiltration patterns | Does terminal output, keystrokes, or user data flow to unexpected endpoints? | High | Critical trust question -- this is a terminal app with full shell access |

**Dependency:** WebSocket audit connects to IPC audit (how renderer triggers/receives WS data) and credential audit (auth tokens for WS).

### 10. Dependency Supply Chain Audit

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Run `npm audit` for known CVEs | Baseline vulnerability scan of all dependencies | Low | Standard first step; check node-pty, ssh2, electron-updater specifically |
| Audit postinstall/preinstall scripts | Malicious install scripts are a primary supply chain attack vector | Medium | node-pty has a native build postinstall; must verify it only does compilation |
| Check dependency legitimacy | Typosquatting, abandoned packages, suspicious maintainers | Medium | Focus on less-common packages, not well-known ones |
| Verify lockfile integrity | Lockfile should pin exact versions and hashes | Low | Check package-lock.json for integrity hashes |

**Dependency:** Independent of other audit areas; can run in parallel with everything.

### 11. Content Security Policy

| Aspect | Why Expected | Complexity | Clave-Specific Notes |
|--------|-------------|------------|----------------------|
| Check for CSP meta tag or header | Missing CSP removes a key XSS mitigation layer | Low | Electron renders local content; CSP should still be configured |
| Audit for `unsafe-eval` and `unsafe-inline` | These directives negate most CSP benefit | Low | Check index.html and any CSP configuration |
| Check `dangerouslySetInnerHTML` usage | Direct HTML injection without sanitization = XSS | Medium | PROJECT.md flags "dangerouslySetInnerHTML on syntax-highlighted content" |

**Dependency:** CSP findings compound with sandbox status. No sandbox + no CSP + dangerouslySetInnerHTML = critical XSS-to-RCE chain.

---

## Differentiators

Deep-dive areas that go above and beyond for a high-risk app like Clave. Not expected in a basic audit, but highly valued given this app has full shell access.

### 12. Terminal Output Injection Analysis

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| xterm.js escape sequence fuzzing | Terminal emulators can be exploited via crafted escape sequences to execute commands, exfiltrate data, or manipulate display | High | Clave renders PTY output in xterm.js; malicious `claude` output or compromised remote sessions could inject sequences |
| Bidirectional data flow tracing | Trace every byte from PTY to renderer and renderer to PTY to ensure no injection point exists | High | Must verify xterm.js write path and any transformation/sanitization |

### 13. Plugin System Security

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Audit plugin loading mechanism | Plugins loaded from `~/.claude/plugins/` at runtime could be malicious | Medium | App reads installed plugins; must verify no code execution from plugins, only configuration |
| Check plugin isolation | Plugins should not be able to modify app behavior or access app internals | Medium | Plugin scanners in `src/main/inventory/scanners/plugins.ts` |

### 14. Electron Fuses Hardening Assessment

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Verify `runAsNode` fuse is disabled | Prevents ELECTRON_RUN_AS_NODE abuse for TCC bypass on macOS | Medium | Critical for macOS security -- attacker could reuse app's TCC permissions |
| Check `enableNodeCliInspectArguments` | Prevents --inspect flag abuse for debugger attachment | Low | Should be disabled in production builds |
| Check `enableEmbeddedAsarIntegrityValidation` | Prevents ASAR tampering | Low | Protects against code injection via modified ASAR |

### 15. Session Data Privacy Analysis

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Audit what terminal data is persisted | JSONL session history may contain secrets typed in terminal | High | `claude-history.ts` reads session history; does the app persist raw terminal output? |
| Check for clipboard access | Does the app read/monitor clipboard beyond explicit user paste? | Low | Quick check for clipboard API usage |
| Screen capture / recording exposure | Does the app have or enable screen capture capabilities? | Low | Quick check for desktopCapturer usage |

### 16. Navigation and Window Controls

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Audit `will-navigate` handler | Prevents navigation to malicious pages from within the renderer | Medium | Must check if navigation is restricted in main process |
| Audit `setWindowOpenHandler` | Prevents unexpected popup windows that could load malicious content | Medium | Check new window creation controls |
| Check `webview` tag usage | Webviews are a secondary attack surface if used | Low | Check if app uses webview tags |

### 17. macOS-Specific Hardening

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Entitlements and TCC permissions audit | What system permissions does the app request? Does it have camera, microphone, full disk access? | Medium | Check Info.plist and entitlements in electron-builder config |
| Hardened runtime verification | macOS Hardened Runtime restricts dangerous capabilities | Low | Should be enabled for notarization |
| Code signing chain validation | Verify the signing certificate is valid and the chain is intact | Low | App is signed and notarized per CLAUDE.md |

---

## Anti-Features

Things NOT worth auditing in this context. Including them would waste time without meaningful security signal.

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Performance profiling of crypto operations | Not a security concern; performance optimization is explicitly out of scope | Note if crypto is obviously broken (e.g., weak algorithms), ignore speed |
| UI/UX security review (phishing resistance, etc.) | This is a developer tool, not a consumer-facing app; social engineering via UI is not a realistic threat model | Focus on technical attack surfaces |
| Cross-platform audit (Windows/Linux) | Clave is macOS-only; Windows and Linux attack vectors (DLL hijacking, .desktop file exploits, etc.) are irrelevant | Note macOS-specific vectors only |
| Obfuscation/anti-tampering assessment | Open-source app; code is publicly available; obfuscation provides no security value | Focus on runtime protections (sandbox, CSP, fuses) |
| Formal threat modeling document (STRIDE, etc.) | Overhead for a source-code-only audit; the audit structure itself serves as implicit threat model | Use audit findings to create actionable recommendations, not process documents |
| Dynamic analysis / runtime fuzzing | Explicitly out of scope per project constraints (source code audit only) | Note where dynamic analysis would add value as a future recommendation |
| Renderer-side state management security (Zustand) | Zustand stores are in-memory in the renderer; with sandbox disabled, protecting renderer state is moot -- the real boundary is IPC | Focus audit effort on IPC boundary validation |
| Third-party SaaS integration security | The app connects to OpenClaw and GitHub; auditing those services' security posture is out of scope | Verify transport security and auth on the client side only |

---

## Feature Dependencies

```
Sandbox Status (2) ──────────────> Severity multiplier for ALL findings
      |
      v
IPC Surface (1) ─────────────────> PTY Spawn Chain (4)
      |                                    |
      |                                    v
      ├─────────────────────────> SSH Connection (6)
      |                                    |
      |                                    v
      ├─────────────────────────> File System Access (5) ──> Credential Storage (8)
      |                                    |
      |                                    v
      ├─────────────────────────> Network Comms (9)
      |
      v
CSP + XSS (11) ──────────────────> Terminal Output Injection (12)
      |
      v
shell.openExternal (3) 

Supply Chain (10) ──────────────── [Independent, parallel]
Auto-Updater (7) ──────────────── [Independent, parallel]
Electron Fuses (14) ───────────── [Independent, parallel]
```

**Critical path:** Sandbox status (2) must be assessed first because it determines whether every XSS finding is "medium" or "critical." IPC surface (1) must be mapped before auditing any specific feature area because IPC is the mechanism through which all renderer-to-main interactions occur.

---

## MVP Audit Recommendation

### Must Complete (table stakes -- audit is incomplete without these):

1. **Sandbox + Process Isolation** (item 2) -- establishes severity baseline for everything else
2. **IPC Surface** (item 1) -- maps the entire attack surface between processes
3. **shell.openExternal** (item 3) -- known-flagged issue, quick win, potentially critical
4. **PTY Spawn Chain** (item 4) -- highest-privilege operation in the app
5. **File System Access** (item 5) -- path traversal is a known concern
6. **SSH Connection Security** (item 6) -- handles private keys and remote access
7. **Auto-Updater** (item 7) -- compromised updates = full system compromise
8. **Credential Storage** (item 8) -- secrets handling is fundamental
9. **Network Communication** (item 9) -- data exfiltration is the primary trust concern
10. **Supply Chain** (item 10) -- npm ecosystem risk is high
11. **CSP + XSS** (item 11) -- known dangerouslySetInnerHTML usage flagged

### Should Complete (differentiators, high value for this specific app):

12. **Terminal Output Injection** (item 12) -- unique to terminal apps, underexplored attack surface
13. **Plugin System** (item 13) -- runtime code loading from user-writable directory
14. **Electron Fuses** (item 14) -- macOS TCC bypass prevention

### Defer:

- **Session Data Privacy** (item 15) -- valuable but lower severity than RCE vectors
- **Navigation/Window Controls** (item 16) -- relevant but app loads local content only
- **macOS Hardening** (item 17) -- nice-to-have; signing/notarization already in place

---

## Sources

### Official Documentation (HIGH confidence)
- [Electron Security Tutorial](https://www.electronjs.org/docs/latest/tutorial/security) -- canonical 20-point security checklist
- [Electron Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation)
- [Electron Process Sandboxing](https://www.electronjs.org/docs/latest/tutorial/sandbox)
- [Electron Fuses](https://www.electronjs.org/docs/latest/tutorial/fuses)
- [Electron safeStorage API](https://www.electronjs.org/docs/latest/api/safe-storage)
- [Electron contextBridge API](https://www.electronjs.org/docs/latest/api/context-bridge)

### Security Research (HIGH confidence)
- [Doyensec: Electron-Updater Signature Bypass](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html)
- [Doyensec: Building a Secure Electron Auto-Updater](https://blog.doyensec.com/2026/02/16/electron-safe-updater.html)
- [Doyensec: Electron APIs Misuse](https://blog.doyensec.com/2021/02/16/electron-apis-misuse.html)
- [shell.openExternal Dangers](https://benjamin-altpeter.de/shell-openexternal-dangers/) -- comprehensive RCE path analysis
- [Doyensec: Electronegativity](https://github.com/doyensec/electronegativity) -- open-source Electron security scanner
- [DeepChat openExternal RCE via XSS](https://blog.securelayer7.net/deepchat-openexternal-rce-via-xss-in-electron/) -- real-world CVE in similar app
- [electron-updater Code Signing Bypass GHSA](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq)

### Penetration Testing Methodologies (MEDIUM confidence)
- [DeepStrike: Penetration Testing of Electron Apps](https://deepstrike.io/blog/penetration-testing-of-electron-based-applications)
- [HackTricks: macOS Electron Applications Injection](https://book.hacktricks.xyz/macos-hardening/macos-security-and-privilege-escalation/macos-proces-abuse/macos-electron-applications-injection)
- [Bishop Fox: Reasonably Secure Electron](https://bishopfox.com/blog/reasonably-secure-electron)

### Standards (MEDIUM confidence)
- [OWASP DASVS](https://afine.com/desktop-application-security-standard-introducing-dasvs) -- Desktop Application Security Verification Standard
- [OWASP Path Traversal](https://owasp.org/www-community/attacks/Path_Traversal)
- [OWASP WebSocket Testing Guide](https://owasp.org/www-project-web-security-testing-guide/v41/4-Web_Application_Security_Testing/11-Client_Side_Testing/10-Testing_WebSockets)

### Supply Chain Context (MEDIUM confidence)
- [npm Supply Chain Attack (September 2025)](https://www.trendmicro.com/en_us/research/25/i/npm-supply-chain-attack.html) -- chalk, debug, ansi-styles compromised
- [Axios Supply Chain Attack (March 2026)](https://www.malwarebytes.com/blog/news/2026/03/axios-supply-chain-attack-chops-away-at-npm-trust)
