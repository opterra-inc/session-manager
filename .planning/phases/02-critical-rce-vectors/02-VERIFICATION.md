---
phase: 02-critical-rce-vectors
verified: 2026-05-02T23:45:00Z
status: passed
score: 5/5 must-haves verified
overrides_applied: 0
---

# Phase 2: Critical RCE Vectors Verification Report

**Phase Goal:** Determine whether a compromised renderer can achieve arbitrary code execution on the host or connected remote machines by tracing every T1 handler end-to-end
**Verified:** 2026-05-02T23:45:00Z
**Status:** PASSED
**Re-verification:** No -- initial verification

## Goal Achievement

### Observable Truths

| # | Truth | Status | Evidence |
|---|-------|--------|----------|
| 1 | shell.openExternal exploit chain is fully traced from terminal link click through renderer to system browser, with URL scheme validation (or absence) documented | VERIFIED | Finding RCE-01 (554 lines) traces 5 renderer call sites with exact file:line refs. Zero URL scheme validation confirmed at shell-handlers.ts:5-7 (source verified). Contrast with guarded setWindowOpenHandler at index.ts:71-79 (source verified). Click-free autoLaunchLocalhost variant documented at session-store.ts:582-589 (source verified). |
| 2 | SSH command injection paths are documented -- cd ${cwd} interpolation, ssh:exec passthrough, and privateKeyPath traversal each have a finding with exploit scenario | VERIFIED | Finding RCE-02 (594 lines) documents 4 vectors. ssh:exec at ssh-manager.ts:94 passes renderer-controlled command directly to client.exec() (source verified). cd ${cwd} string interpolation at ssh-manager.ts:143 (source verified -- `channel.write(\`cd ${cwd}\n\`)`). privateKeyPath readFileSync at ssh-manager.ts:59 (source verified) with latent status due to getCredentials() gap at location-manager.ts:99-104 (source verified -- privateKeyPath not copied). 3 concrete injection payloads provided. |
| 3 | PTY spawn chain is traced from renderer input through initialCommand and dangerousMode flag to shell execution, with injection vectors identified | VERIFIED | Finding RCE-03 (535 lines) traces from 11 renderer call sites through preload to pty.spawn() at pty-manager.ts:157 (source verified) and initialCommand write at pty-manager.ts:183-190 (source verified -- `ptyProcess.write(execute ? cmd + '\r' : cmd)`). dangerousMode flag at pty-manager.ts:145-146 pushes --dangerously-skip-permissions (source verified). .clave supply-chain attack fully traced through resolveGroup(). |
| 4 | Clave file handlers (clave:read-file, clave:write-file, clave:read-image) are audited for path traversal, with validatePath() bypass paths documented | VERIFIED | Finding RCE-04 (725 lines) traces all three channels. clave:read-file at clave-file-handlers.ts:116-143 uses fs.readFileSync(absolutePath) (source verified). clave:read-image at clave-file-handlers.ts:404-406 calls readImageAsDataUrl helper (lines 4-20, source verified -- reads any file as binary, returns base64). validatePath() at file-manager.ts:31-37 uses renderer-controlled rootCwd (source verified -- rootCwd='/' bypass confirmed). |
| 5 | Every T1 handler identified in Phase 1 has been traced end-to-end from renderer call site through preload to main-process privileged operation | VERIFIED | T1 Coverage Matrix (255 lines) cross-references all 24 T1 channels. 20 traced in primary finding documents (RCE-01 through RCE-04), 4 in supplementary traces (shell:showItemInFolder, location:install-plugin, location:test-connection, app:set-icon). Phase 1 inventory confirms exactly 24 T1 channels. Matrix table contains exactly 24 numbered rows (grep verified). |

**Score:** 5/5 truths verified

### Required Artifacts

| Artifact | Expected | Status | Details |
|----------|----------|--------|---------|
| `02-FINDING-RCE-01-shell-openExternal.md` | Complete shell.openExternal/openPath exploit chain audit, min 100 lines | VERIFIED | 554 lines. Traces 5 call sites, documents guarded vs unguarded contrast, xterm.js analysis, CVE precedents, severity rating with 1.5x multiplier (3 non-header refs). |
| `02-FINDING-RCE-02-ssh-injection.md` | Complete SSH command injection audit covering 3+ vectors, min 120 lines | VERIFIED | 594 lines. Covers 4 vectors (ssh:exec, cd ${cwd}, privateKeyPath, ssh:shell-write). 3 injection payloads for cd ${cwd}. Combined 7-step attack scenario. Severity rating with 1.5x multiplier (8 non-header refs). |
| `02-FINDING-RCE-03-pty-spawn.md` | Complete PTY spawn chain audit, min 120 lines | VERIFIED | 535 lines. Covers initialCommand injection, dangerousMode, pty:write, .clave supply-chain. 11 renderer call sites enumerated. Two attack scenarios. Severity with 1.5x multiplier (6 non-header refs). |
| `02-FINDING-RCE-04-file-handlers.md` | Complete file handler audit, min 150 lines | VERIFIED | 725 lines. Covers 12 channels (8 clave:*, 3 fs:*, 1 app:save-avatar). Identifies clave:read-image as most powerful exfiltration channel. validatePath bypass documented. Severity with 1.5x multiplier (16 non-header refs). |
| `02-T1-COVERAGE-MATRIX.md` | Cross-reference matrix confirming all 24 T1 handlers traced, min 40 lines | VERIFIED | 255 lines. 24 numbered rows, 4 supplementary traces, severity distribution table. "24/24 T1 channels traced" claim verified by row count. |

### Key Link Verification

| From | To | Via | Status | Details |
|------|----|-----|--------|---------|
| renderer linkHandler/button click | shell.openExternal(url) | preload passthrough -> IPC handler -> Electron API | VERIFIED | Finding RCE-01 traces 5 call sites: use-terminal.ts:71-75 (source verified), use-remote-terminal.ts:143-147, session-store.ts:582-589 (source verified), AppShell.tsx:680-682, TerminalHeader.tsx:33-35. All pass through preload index.ts:71 to shell-handlers.ts:5-7 (source verified). |
| renderer sshExec/sshOpenShell call | client.exec(command) / channel.write(cd ${cwd}) | preload passthrough -> ssh-handlers.ts -> ssh-manager.ts | VERIFIED | ssh:exec: preload index.ts:220-221 -> ssh-handlers.ts:19-21 -> ssh-manager.ts:86-116, client.exec(command) at line 94 (source verified). ssh:open-shell: ssh-handlers.ts:23 -> ssh-manager.ts:118-149, cd interpolation at line 143 (source verified). |
| renderer spawnSession/pty:write call | pty.spawn() + pty.write(initialCommand) | preload passthrough -> pty-handlers.ts -> pty-manager.ts | VERIFIED | pty:spawn: preload index.ts:17-18 -> pty-handlers.ts:6 -> pty-manager.ts:100, pty.spawn at line 157 (source verified), initialCommand write at lines 183-190 (source verified). pty:write: preload index.ts:20 -> pty-handlers.ts:49 -> pty-manager.ts write() (source verified). |
| renderer readClaveFile/writeClaveFile/readImageAsDataUrl call | fs.readFileSync/writeFileSync | preload passthrough -> clave-file-handlers.ts -> direct fs ops | VERIFIED | clave:read-file: preload index.ts:253-254 -> clave-file-handlers.ts:116-143, readFileSync at line 120 (source verified). clave:read-image: handler at line 404-406 calls readImageAsDataUrl helper (lines 4-20, source verified). clave:write-file: handler at line 147-215, writeFileSync at line 210 (source verified). |

### Data-Flow Trace (Level 4)

Not applicable. This phase produces security audit analysis documents (finding reports), not dynamic data-rendering components. No data-flow traces needed.

### Behavioral Spot-Checks

Step 7b: SKIPPED (no runnable entry points). This phase produces static audit analysis documents (markdown findings), not executable code or APIs. The deliverables are finding reports with code references, not code changes.

### Requirements Coverage

| Requirement | Source Plan | Description | Status | Evidence |
|-------------|-----------|-------------|--------|----------|
| IPC-04 | 02-04-PLAN.md | Every T1 handler traced end-to-end from renderer call site through preload to privileged main-process operation | SATISFIED | T1 Coverage Matrix confirms 24/24 channels traced. 20 in primary findings, 4 supplementary. Verified by counting matrix rows (24) and cross-referencing Phase 1 inventory (24 T1 channels). |
| RCE-01 | 02-01-PLAN.md | shell.openExternal audit -- URL scheme validation, exploit chain from terminal link to system browser with arbitrary protocol | SATISFIED | Finding RCE-01 traces 5 call sites end-to-end, documents zero URL scheme validation (shell-handlers.ts:5-7 source verified), contrasts with guarded setWindowOpenHandler, documents CVE precedents. CRITICAL severity with 1.5x multiplier. |
| RCE-02 | 02-02-PLAN.md | SSH command injection audit -- cd ${cwd} string interpolation, ssh:exec arbitrary command passthrough, privateKeyPath traversal | SATISFIED | Finding RCE-02 covers all 3 required vectors plus ssh:shell-write. cd ${cwd} interpolation at ssh-manager.ts:143 (source verified) with 3 injection payloads. ssh:exec at ssh-manager.ts:94 (source verified). privateKeyPath at ssh-manager.ts:59 (source verified, documented as latent). |
| RCE-03 | 02-03-PLAN.md | PTY spawn chain audit -- initialCommand injection, dangerousMode flag behavior, CWD validation from renderer | SATISFIED | Finding RCE-03 traces pty:spawn from 11 call sites through to pty.spawn() and initialCommand write. dangerousMode flag traced from .clave parsing through to --dangerously-skip-permissions (pty-manager.ts:145-146, source verified). CWD validation absence documented at all three layers. |
| RCE-04 | 02-04-PLAN.md | Clave file handler audit -- clave:read-file, clave:write-file, clave:read-image accepting absolute paths bypassing validatePath() | SATISFIED | Finding RCE-04 traces all three channels. Absolute path acceptance confirmed (clave-file-handlers.ts:120, 210, 404-406, all source verified). validatePath() bypass via rootCwd='/' documented (file-manager.ts:31-37, source verified). |

### Anti-Patterns Found

| File | Line | Pattern | Severity | Impact |
|------|------|---------|----------|--------|
| (none) | - | - | - | No anti-patterns found in finding documents. No TODO/FIXME/placeholder markers detected. All documents are substantive with verified code references. |

### Human Verification Required

None. This phase produces audit analysis documents (security finding reports). All verification is against static source code references which were programmatically checked. No visual, runtime, or interactive behaviors require human testing.

### Gaps Summary

No gaps found. All 5 roadmap success criteria are verified against the actual codebase. All 5 requirement IDs (IPC-04, RCE-01, RCE-02, RCE-03, RCE-04) are satisfied with evidence. All required artifacts exist, meet minimum line counts, and contain substantive analysis with source-verified code references. The T1 coverage matrix confirms 24/24 critical IPC handlers traced end-to-end. All severity ratings reference the 1.5x multiplier from Phase 1 framework.

**Disconfirmation check (Confirmation Bias Counter):**
1. Partially met requirement: None found. All 5 requirements have complete coverage with multiple evidence points.
2. Test that passes but does not test stated behavior: N/A (no test suite -- this is an audit, not code). The finding documents reference specific source file:line numbers that were independently verified against the actual codebase.
3. Uncovered error path: The privateKeyPath vector in RCE-02 was correctly identified as "latent" -- the code path exists but getCredentials() at location-manager.ts:99-104 does not copy privateKeyPath. This nuance was properly documented rather than overlooked.

---

_Verified: 2026-05-02T23:45:00Z_
_Verifier: Claude (gsd-verifier)_
