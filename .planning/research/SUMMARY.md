# Project Research Summary

**Project:** Clave Security Audit
**Domain:** Static source-code security audit of a Mac Electron desktop application
**Researched:** 2026-05-02
**Confidence:** HIGH

## Executive Summary

Clave is a macOS Electron app that spawns PTY/shell processes via node-pty, manages SSH connections, maintains a WebSocket client (OpenClaw), handles filesystem operations, and auto-updates via electron-updater. The combination of `sandbox: false`, ~100 exposed IPC channels with no runtime input validation, and deeply privileged operations (arbitrary process spawning, SSH exec, unrestricted filesystem read/write) creates a threat profile where a single XSS in the renderer is a direct path to arbitrary code execution and remote server compromise.

The audit must be organized around this threat model — sandbox status establishes the severity baseline, IPC surface mapping is the foundational deliverable, and the highest-severity findings come from tracing T1 IPC handlers end-to-end rather than from automated scanning.

## Key Findings

### Stack (Audit Toolchain)

- **Electronegativity 1.10.3**: Electron-specific SAST — 30+ config-level checks (sandbox, contextIsolation, CSP, nodeIntegration). Stale (2023) but valid for config analysis.
- **Semgrep CE**: Custom SAST rules for Clave-specific patterns (shell.openExternal, SSH string interpolation, dangerouslySetInnerHTML sources, IPC sender omission)
- **@electron/fuses**: Binary fuse inspection — RunAsNode, EnableNodeCliInspectArguments, ASAR integrity
- **npm audit + retire.js + Socket CLI**: Three-layer dependency audit
- **Gitleaks**: Secrets scanning (critical given SSH keys and safeStorage credentials)
- **Manual IPC surface audit**: Primary methodology — enumerate all handlers, tier by privilege, trace T1 end-to-end

### Table Stakes (Must Audit)

1. **IPC Surface** — 18 handler files, 60+ channels, zero runtime validation
2. **Sandbox + Process Isolation** — `sandbox: false` confirmed; severity multiplier for all findings
3. **shell.openExternal** — No URL scheme validation; known Electron RCE vector (CVE-2020-25019)
4. **PTY Spawn Chain** — `initialCommand` written directly to PTY; `dangerousMode` passes `--dangerously-skip-permissions`
5. **File System Access** — `clave:*` handlers bypass `validatePath()` entirely; 7+ unvalidated absolute-path operations
6. **SSH Connection** — `readFileSync(privateKeyPath)` no path restriction; `cd ${cwd}` no shell escaping; `ssh:exec` arbitrary remote commands
7. **Auto-Updater** — Verify post-CVE-2024-39698 fix; downgrade attack vector analysis
8. **Credential Storage** — SSH passwords via safeStorage; OpenClaw tokens in plaintext `locations.json`
9. **Network Communication** — OpenClaw `ws://` (plaintext); token in cleartext
10. **Dependency Supply Chain** — node-pty, ssh2, ws, simple-git are security-sensitive
11. **CSP + XSS** — Three `dangerouslySetInnerHTML` sites; CSP lacks `connect-src`

### Critical Attack Surfaces

1. **`shell.openExternal` with no URL scheme validation** — known Electron RCE vector with real-world CVEs
2. **SSH `cd ${cwd}` command injection** — direct string interpolation into remote shell command
3. **`clave:read-file`/`clave:write-file`** — accept absolute paths from renderer with zero validation
4. **OpenClaw WebSocket `ws://`** — auth tokens transmitted in cleartext

### Watch Out For (Top Pitfalls)

1. **Treating `sandbox: false` as a single finding** — it multiplies severity of every renderer-side finding
2. **Auditing IPC channels without tracing full chain** — the finding is "renderer can SSH exec arbitrary commands," not "no input validation"
3. **Missing OpenClaw plaintext WebSocket** — grep for `ws://`, not just `http://`
4. **Accepting `safeStorage` as secure** — any same-user app can decrypt on macOS
5. **Concluding path traversal is mitigated because `validatePath()` exists** — 7+ handlers bypass it entirely
6. **Missing `ssh:exec` as highest-severity finding** — renderer-supplied command passed directly to `client.exec()`

## Roadmap Implications

### Suggested Phases (6)

| # | Phase | Focus | Key Tools |
|---|-------|-------|-----------|
| 1 | Foundation | Sandbox impact + IPC handler inventory (T1/T2/T3 tiers) | Manual review |
| 2 | Critical RCE Vectors | Trace T1 handlers: shell.openExternal, SSH cd/exec, PTY initialCommand, clave file handlers | Semgrep custom rules, manual tracing |
| 3 | Data Exposure | OpenClaw plaintext WS, credential storage, auto-updater | ripgrep, manual config review |
| 4 | Defense-in-Depth | CSP effectiveness, shiki HTML chain, supply chain scan | Electronegativity, npm audit, Socket CLI, Gitleaks |
| 5 | Build Pipeline | Fuse inspection, macOS entitlements, ASAR integrity | @electron/fuses, manual plist review |
| 6 | Differentiators | Terminal output injection, session privacy, navigation | xterm.js escape analysis |

### Phase Ordering Rationale

- Sandbox state before individual findings — severity ratings are wrong without it
- IPC surface map before chain tracing — cannot trace chains without knowing which handlers exist
- Critical RCE (Phase 2) before data exposure (Phase 3) — RCE subsumes data exposure in severity
- Defense assessment (Phase 4) after attack vectors (Phases 2-3) — defense only meaningful relative to known attacks
- Build pipeline (Phase 5) needs built binary for fuse inspection

### Research Flags

- **Needs deeper research:** Phase 2 (shiki escaping guarantees), Phase 3 (electron-updater 6.7.3 downgrade specifics)
- **Standard patterns (skip research):** Phase 1, Phase 4, Phase 5

## Gaps to Address

- shiki XSS bypass potential — requires hands-on testing with malicious file content
- Electron 39 sandbox/nodeIntegration boundary exact behavior — needs runtime verification
- OpenClaw gateway trust model — `ws://` severity depends on intended deployment context
- electron-updater 6.7.3 downgrade protection — requires library changelog verification

---
*Research completed: 2026-05-02*
*Ready for roadmap: yes*
