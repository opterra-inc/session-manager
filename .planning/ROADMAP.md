# Roadmap: Clave Security Audit

## Overview

This audit systematically investigates Clave's security posture, starting from the foundational sandbox and IPC surface (which establishes the severity baseline for all subsequent findings), progressing through critical RCE vectors, data exposure risks, defense-in-depth mechanisms, build pipeline integrity, and Clave-specific differentiators, culminating in a severity-rated verdict document. Each phase builds on prior findings -- sandbox state multiplies severity, IPC maps guide chain tracing, and attack vectors contextualize defense assessments.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Foundation -- Sandbox & IPC Surface** - Establish severity baseline via sandbox state and enumerate all IPC channels by privilege tier
- [x] **Phase 2: Critical RCE Vectors** - Trace every T1 handler end-to-end for code execution and command injection paths
- [x] **Phase 3: Data Exposure & Network** - Audit network transport, credential storage, and auto-updater integrity
- [x] **Phase 4: Defense-in-Depth** - Assess CSP effectiveness, XSS chain viability, and supply chain hygiene
- [x] **Phase 5: Build Pipeline** - Inspect Electron fuses, macOS entitlements, and build script integrity
- [x] **Phase 6: Differentiators** - Audit terminal injection, plugin trust model, and session data privacy
- [x] **Phase 7: Synthesis & Verdict** - Severity-rate all findings and produce the final safe/unsafe/conditional verdict

## Phase Details

### Phase 1: Foundation -- Sandbox & IPC Surface
**Goal**: Establish the severity baseline that all subsequent findings depend on -- document sandbox state, enumerate every IPC channel, and tier them by privilege level
**Depends on**: Nothing (first phase)
**Requirements**: IPC-01, IPC-02, IPC-03
**Success Criteria** (what must be TRUE):
  1. Sandbox configuration (`sandbox: false`) is documented with precise impact on renderer-to-main privilege boundary
  2. Every IPC channel across all handler files is enumerated in a tiered inventory (T1: process spawn/file system/remote exec, T2: data read/config, T3: UI state)
  3. Sender origin verification (or lack thereof) is assessed for every handler, with specific code references showing whether `event.sender` is validated
  4. A severity multiplier framework is established that downstream phases reference when rating individual findings
**Plans:** 2 plans
Plans:
- [x] 01-01-PLAN.md -- Sandbox analysis and severity multiplier framework (IPC-02)
- [x] 01-02-PLAN.md -- Complete IPC channel inventory with tiering and sender verification assessment (IPC-01, IPC-03)

### Phase 2: Critical RCE Vectors
**Goal**: Determine whether a compromised renderer can achieve arbitrary code execution on the host or connected remote machines by tracing every T1 handler end-to-end
**Depends on**: Phase 1
**Requirements**: IPC-04, RCE-01, RCE-02, RCE-03, RCE-04
**Success Criteria** (what must be TRUE):
  1. `shell.openExternal` exploit chain is fully traced from terminal link click through renderer to system browser, with URL scheme validation (or absence) documented
  2. SSH command injection paths are documented -- `cd ${cwd}` interpolation, `ssh:exec` passthrough, and `privateKeyPath` traversal each have a finding with exploit scenario
  3. PTY spawn chain is traced from renderer input through `initialCommand` and `dangerousMode` flag to shell execution, with injection vectors identified
  4. Clave file handlers (`clave:read-file`, `clave:write-file`, `clave:read-image`) are audited for path traversal, with `validatePath()` bypass paths documented
  5. Every T1 handler identified in Phase 1 has been traced end-to-end from renderer call site through preload to main-process privileged operation
**Plans:** 4 plans
Plans:
**Wave 1**
- [x] 02-01-PLAN.md -- shell.openExternal and shell:openPath exploit chain audit (RCE-01)
- [x] 02-02-PLAN.md -- SSH command injection audit: ssh:exec, cd ${cwd}, privateKeyPath (RCE-02)
- [x] 02-03-PLAN.md -- PTY spawn chain audit: initialCommand, dangerousMode, .clave trust (RCE-03)

**Wave 2** *(blocked on Wave 1 completion)*
- [x] 02-04-PLAN.md -- File handler path traversal audit and T1 coverage verification (RCE-04, IPC-04)

**Cross-cutting constraints:**
- Severity rating applies 1.5x multiplier from Phase 1 framework

### Phase 3: Data Exposure & Network
**Goal**: Determine whether Clave leaks credentials, transmits sensitive data insecurely, or can be tricked into installing malicious updates
**Depends on**: Phase 1
**Requirements**: NET-01, NET-02, NET-03, NET-04
**Success Criteria** (what must be TRUE):
  1. OpenClaw WebSocket transport is documented -- protocol (ws vs wss), auth token transmission method, and received data validation (or lack thereof)
  2. All credential storage mechanisms are cataloged -- safeStorage platform limitations, plaintext tokens in config files, SSH key file handling -- with specific file paths and access controls
  3. Auto-updater version is verified against CVE-2024-39698, with downgrade protection, HTTPS enforcement, and signature verification status documented
  4. CSP headers are analyzed for completeness, all three `dangerouslySetInnerHTML` sites are traced to their data sources, and shiki HTML output chain is assessed for XSS viability
**Plans:** 2 plans
Plans:
**Wave 1** *(both plans run in parallel -- zero file overlap)*
- [x] 03-01-PLAN.md -- OpenClaw WebSocket transport audit and credential storage audit (NET-01, NET-02)
- [x] 03-02-PLAN.md -- Auto-updater integrity audit and CSP + XSS chain assessment (NET-03, NET-04)

**Cross-cutting constraints:**
- Severity rating applies 1.5x multiplier from Phase 1 framework
- All findings follow Phase 2 document structure (executive summary, chain trace, exploit scenario, severity rating, remediation)

### Phase 4: Defense-in-Depth
**Goal**: Assess whether existing defenses (CSP, input sanitization, dependency management) meaningfully reduce the attack surface identified in Phases 2-3
**Depends on**: Phase 2, Phase 3
**Requirements**: SCH-01, SCH-02
**Success Criteria** (what must be TRUE):
  1. `npm audit` results documented for all direct dependencies, with specific attention to security-sensitive packages (node-pty, ssh2, ws, simple-git, electron-updater)
  2. Every npm lifecycle hook (postinstall, preinstall, prepare) across the full dependency tree is reviewed for suspicious behavior, with findings documented
**Plans:** 2 plans
Plans:
**Wave 1** *(both plans run in parallel -- zero file overlap)*
- [x] 04-01-PLAN.md -- npm dependency audit with contextual vulnerability classification (SCH-01)
- [x] 04-02-PLAN.md -- Postinstall and lifecycle script supply chain audit (SCH-02)

**Cross-cutting constraints:**
- Severity rating applies 1.5x multiplier from Phase 1 framework where applicable
- All findings follow Phase 2-3 document structure (executive summary, chain trace, exploit scenario, severity rating, remediation)
- Cross-reference findings with Phase 2 (unvalidated IPC, file handler access) and Phase 3 (network exposure, credential storage)

### Phase 5: Build Pipeline
**Goal**: Determine whether the build and packaging process introduces security weaknesses or fails to enable available hardening mechanisms
**Depends on**: Phase 1
**Requirements**: SCH-03, SCH-04
**Success Criteria** (what must be TRUE):
  1. Electron fuse states are documented -- RunAsNode, EnableNodeCliInspectArguments, ASAR integrity -- with security implications of each setting
  2. macOS entitlements are reviewed -- `allow-dyld-environment-variables`, hardened runtime flags, code signing configuration -- with findings on whether entitlements are minimally scoped
**Plans:** 2 plans
Plans:
**Wave 1** *(both plans run in parallel -- zero file overlap)*
- [x] 05-01-PLAN.md -- Electron fuses audit: fuse state documentation, ASAR integrity cross-reference, attack scenarios (SCH-03)
- [x] 05-02-PLAN.md -- macOS entitlements audit, code signing configuration, build script integrity, and hardening scorecard (SCH-04)

**Cross-cutting constraints:**
- 1.5x severity multiplier from Phase 1 framework applied where applicable (ASAR+write-file compound chain); NOT applied to local-access-only attacks (RunAsNode, DYLD injection)
- All findings follow Phase 2-4 document structure (executive summary, analysis, severity rating, remediation)
- Cross-reference Phase 2 clave:write-file finding for ASAR integrity compound chain

### Phase 6: Differentiators
**Goal**: Audit security concerns unique to Clave's terminal-multiplexer architecture -- escape sequence injection, plugin code loading, and session data privacy
**Depends on**: Phase 2
**Requirements**: DIF-01, DIF-02, DIF-03
**Success Criteria** (what must be TRUE):
  1. Terminal output injection risk is assessed -- xterm.js escape sequence handling, bidirectional PTY data flow, and control character filtering (or absence) documented
  2. Plugin system trust model is documented -- runtime loading from user-writable `~/.claude/plugins/`, code execution surface, and whether any sandboxing or integrity checking exists
  3. Session data privacy is assessed -- what terminal output/history is captured, storage locations, access controls, and whether sensitive data (passwords, tokens) appears in stored session data
**Plans:** 3 plans
Plans:
**Wave 1** *(all three plans run in parallel -- zero file overlap)*
- [x] 06-01-PLAN.md -- Terminal output injection audit: xterm.js escape sequence handling, bidirectional PTY data flow, compound chains with Phase 2 (DIF-01)
- [x] 06-02-PLAN.md -- Plugin system trust model audit: inventory scanner analysis, read-only verification, Clave vs Claude Code responsibility (DIF-02)
- [x] 06-03-PLAN.md -- Session data privacy audit: 7 data capture mechanisms, storage locations, Anthropic API transmission, privacy scorecard (DIF-03)

**Cross-cutting constraints:**
- 1.5x severity multiplier from Phase 1 framework applied where applicable (terminal injection compound chains); NOT applied to privacy concerns or read-only metadata scanning
- All findings follow Phase 2-5 document structure (executive summary, analysis, severity rating, remediation)
- Cross-reference Phase 2 PTY findings (RCE-01, RCE-03) for terminal injection compound chains

### Phase 7: Synthesis & Verdict
**Goal**: Produce the final audit deliverable -- a severity-rated findings report with a clear safe/unsafe/conditional verdict backed by specific evidence
**Depends on**: Phase 1, Phase 2, Phase 3, Phase 4, Phase 5, Phase 6
**Requirements**: SYN-01, SYN-02
**Success Criteria** (what must be TRUE):
  1. Every finding from Phases 1-6 has a severity rating (Critical/High/Medium/Low/Informational) with CVSS score or equivalent, and full exploit chains documented where applicable
  2. A final verdict document exists stating safe/unsafe/conditional with specific evidence citations for each conclusion, actionable for a user deciding whether to install Clave
**Plans:** 1 plan
Plans:
- [x] 07-01-PLAN.md -- Consolidate all Phase 1-6 findings into SECURITY-AUDIT.md verdict document (SYN-01, SYN-02)

## Progress

**Execution Order:**
Phases execute in numeric order: 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation -- Sandbox & IPC Surface | 2/2 | Complete | 2026-05-03 |
| 2. Critical RCE Vectors | 4/4 | Complete | 2026-05-03 |
| 3. Data Exposure & Network | 2/2 | Complete | 2026-05-03 |
| 4. Defense-in-Depth | 2/2 | Complete | 2026-05-03 |
| 5. Build Pipeline | 2/2 | Complete | 2026-05-03 |
| 6. Differentiators | 3/3 | Complete | 2026-05-03 |
| 7. Synthesis & Verdict | 1/1 | Complete | 2026-05-03 |
