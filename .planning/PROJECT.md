# Clave Security Audit

## What This Is

A thorough security audit of Clave, an open-source Mac desktop app (Electron + React + TypeScript) for managing multiple Claude Code terminal sessions. The goal is to determine whether this app is safe to run — checking for malware patterns, data exfiltration, hidden network activity, privilege abuse, and supply chain risks.

## Core Value

Produce a clear, evidence-based verdict on whether Clave is safe to install and run, with specific findings for every concern area.

## Requirements

### Validated

- ✓ Audit IPC surface — 104 channels enumerated, 24 T1-critical, 0/18 handlers validate sender — Phase 1
- ✓ Sandbox impact assessed — sandbox: false confirmed, 1.5x severity multiplier established — Phase 1

### Active

- [ ] Audit all outbound network calls — identify every endpoint the app contacts and why
- [ ] Audit file system access — what does it read/write beyond its own data directory?
- [ ] Audit dependency supply chain — are npm packages legitimate? Known vulnerabilities?
- [ ] Audit code signing and build pipeline — any suspicious postinstall hooks or build scripts?
- [ ] Audit data handling — does it capture keystrokes, clipboard, screen, or terminal output beyond expected scope?
- [ ] Audit the PTY spawn chain — what commands does it run, with what privileges?
- [ ] Audit credential storage — how are SSH keys, tokens, and passwords handled?
- [ ] Audit the auto-updater — can it be MITM'd or serve malicious updates?
- [ ] Produce a final verdict document with severity-rated findings

### Out of Scope

- Fixing any issues found — this is audit-only
- Performance optimization recommendations — not a security concern
- UI/UX quality assessment — irrelevant to safety
- Feature completeness evaluation — not the goal

## Context

Clave is a three-process Electron app:
- **Main process** (Node.js): window management, PTY spawning via node-pty, SSH connections, IPC handlers, file system access, auto-updater, WebSocket client to OpenClaw gateway
- **Preload**: contextBridge-based typed API surface (`window.electronAPI`)
- **Renderer** (React): UI layer with Zustand state, xterm.js terminal emulation

Key integration points that need scrutiny:
- PTY spawns `/bin/zsh -l -c claude` per session (shell access)
- SSH manager connects to remote machines via ssh2
- OpenClaw WebSocket client connects to remote gateways
- electron-updater checks GitHub Releases for updates
- File system access to `~/.claude/projects/` (JSONL session history)
- `shell.openExternal` IPC handler (opens URLs in system browser)
- `safeStorage` for encrypted credential storage
- `sandbox: false` in BrowserWindow webPreferences

The codebase mapping already flagged several security-relevant concerns:
- No URL scheme validation on `shell:openExternal`
- `sandbox: false` gives renderer full Node.js access
- `dangerouslySetInnerHTML` on syntax-highlighted content
- SSH private key read without path validation
- No IPC input validation or sender origin checks
- Zero test coverage across the entire codebase

## Constraints

- **Scope**: Source code audit only — no runtime/dynamic analysis
- **Platform**: macOS-targeted Electron app
- **Access**: Full source code available in this directory

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Source-level audit (no dynamic analysis) | Full source available; static analysis covers all code paths | — Pending |
| Brownfield audit with codebase map | Existing codebase mapping provides architecture context | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-02 after Phase 1 completion*
