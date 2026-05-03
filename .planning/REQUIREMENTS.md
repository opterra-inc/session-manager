# Requirements: Clave Security Audit

**Defined:** 2026-05-02
**Core Value:** Produce a clear, evidence-based verdict on whether Clave is safe to install and run

## v1 Requirements

Requirements for the complete security audit. Each maps to roadmap phases.

### IPC & Process Security

- [ ] **IPC-01**: All IPC channels enumerated and tiered by privilege level (T1: process spawn/file system/remote exec, T2: data read/config, T3: UI state)
- [ ] **IPC-02**: Sandbox impact documented — how `sandbox: false` amplifies severity of every renderer-side finding
- [ ] **IPC-03**: Sender origin verification assessed — whether any handler validates `event.sender` against known `webContents.id`
- [ ] **IPC-04**: Every T1 handler traced end-to-end from renderer call site through preload to privileged main-process operation

### Critical RCE Vectors

- [ ] **RCE-01**: `shell.openExternal` audit — URL scheme validation, exploit chain from terminal link → renderer → system browser with arbitrary protocol
- [ ] **RCE-02**: SSH command injection audit — `cd ${cwd}` string interpolation, `ssh:exec` arbitrary command passthrough, `privateKeyPath` traversal
- [ ] **RCE-03**: PTY spawn chain audit — `initialCommand` injection, `dangerousMode` flag behavior, CWD validation from renderer
- [ ] **RCE-04**: Clave file handler audit — `clave:read-file`, `clave:write-file`, `clave:read-image` accepting absolute paths bypassing `validatePath()`

### Data Exposure & Network

- [ ] **NET-01**: OpenClaw WebSocket audit — plaintext `ws://` transport, auth token in cleartext handshake, received data schema validation
- [ ] **NET-02**: Credential storage audit — safeStorage platform limitations, plaintext OpenClaw tokens in `locations.json`, SSH key file permissions
- [ ] **NET-03**: Auto-updater audit — electron-updater version vs CVE-2024-39698, downgrade protection, HTTPS enforcement, signature verification
- [ ] **NET-04**: CSP + XSS audit — all 3 `dangerouslySetInnerHTML` sites, CSP header completeness, shiki HTML output chain analysis

### Supply Chain & Build

- [ ] **SCH-01**: npm dependency audit — `npm audit` + `retire.js` results for all security-sensitive deps (node-pty, ssh2, ws, simple-git, electron-updater)
- [ ] **SCH-02**: Postinstall script audit — review all npm lifecycle hooks for suspicious behavior across dependency tree
- [ ] **SCH-03**: Electron fuses audit — binary fuse inspection for RunAsNode, EnableNodeCliInspectArguments, ASAR integrity
- [ ] **SCH-04**: macOS entitlements audit — review `allow-dyld-environment-variables`, hardened runtime flags, code signing configuration

### Differentiators

- [ ] **DIF-01**: Terminal output injection audit — xterm.js escape sequence analysis, bidirectional PTY data flow, control character handling
- [ ] **DIF-02**: Plugin system security audit — runtime loading from user-writable `~/.claude/plugins/`, code execution surface, trust model
- [ ] **DIF-03**: Session data privacy audit — what terminal output/history is captured, where it's stored, who can access it

### Synthesis

- [ ] **SYN-01**: All findings severity-rated using CVSS or equivalent, with full exploit chains documented
- [ ] **SYN-02**: Final verdict document produced — safe/unsafe/conditional with specific evidence for each conclusion

## v2 Requirements

Deferred to future audit cycles if needed.

### Dynamic Analysis

- **DYN-01**: Runtime network traffic capture during actual app usage
- **DYN-02**: File system monitoring during app lifecycle
- **DYN-03**: Memory analysis for credential handling

### Extended Hardening

- **EXT-01**: Navigation control audit (will-navigate, setWindowOpenHandler edge cases)
- **EXT-02**: macOS TCC permission analysis
- **EXT-03**: Cross-platform security differences (Linux safeStorage fallback)

## Out of Scope

| Feature | Reason |
|---------|--------|
| Performance optimization | Not a security concern |
| UI/UX quality | Irrelevant to safety |
| Feature completeness | Not the goal of this audit |
| Fixing issues found | Audit-only — report findings, don't remediate |
| Cross-platform audit | Clave targets macOS only |
| Dynamic/runtime analysis | Source code audit only — no instrumented execution |
| Obfuscation assessment | Open source — full source available |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| IPC-01 | TBD | Pending |
| IPC-02 | TBD | Pending |
| IPC-03 | TBD | Pending |
| IPC-04 | TBD | Pending |
| RCE-01 | TBD | Pending |
| RCE-02 | TBD | Pending |
| RCE-03 | TBD | Pending |
| RCE-04 | TBD | Pending |
| NET-01 | TBD | Pending |
| NET-02 | TBD | Pending |
| NET-03 | TBD | Pending |
| NET-04 | TBD | Pending |
| SCH-01 | TBD | Pending |
| SCH-02 | TBD | Pending |
| SCH-03 | TBD | Pending |
| SCH-04 | TBD | Pending |
| DIF-01 | TBD | Pending |
| DIF-02 | TBD | Pending |
| DIF-03 | TBD | Pending |
| SYN-01 | TBD | Pending |
| SYN-02 | TBD | Pending |

**Coverage:**
- v1 requirements: 21 total
- Mapped to phases: 0
- Unmapped: 21 (awaiting roadmap)

---
*Requirements defined: 2026-05-02*
*Last updated: 2026-05-02 after initial definition*
