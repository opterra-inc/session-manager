---
phase: 02-critical-rce-vectors
plan: 03
subsystem: security-audit
tags: [pty, node-pty, initialCommand, dangerousMode, clave-file, supply-chain, keystroke-injection, rce]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: "1.5x severity multiplier framework and IPC channel inventory (pty:spawn T1, pty:write T1)"
provides:
  - "Complete PTY spawn chain audit with 4 attack vectors documented end-to-end"
  - ".clave supply-chain attack vector fully traced from file parsing to auto-execution"
  - "dangerousMode flag abuse traced from .clave file to --dangerously-skip-permissions"
  - "pty:write keystroke injection documented with session enumeration via pty:list"
affects: [final-verdict, remediation-priorities]

# Tech tracking
tech-stack:
  added: []
  patterns: [".clave trust model analysis (analogous to VS Code workspace trust)"]

key-files:
  created:
    - ".planning/phases/02-critical-rce-vectors/02-FINDING-RCE-03-pty-spawn.md"
  modified: []

key-decisions:
  - ".clave supply-chain attack requires TWO user interactions (add workspace + click toolbar button), not zero-click -- rated CRITICAL but with Medium attack complexity"
  - "dangerousMode combined with pty:write escalated from HIGH to CRITICAL due to enabling unrestricted AI-assisted code execution"
  - "pty:write rated HIGH (not CRITICAL) because it requires an existing active session and session ID, though IDs are obtainable via pty:list"

patterns-established:
  - "Supply-chain trust analysis: compare to VS Code workspace trust model for .clave file evaluation"

requirements-completed: [RCE-03]

# Metrics
duration: 3min
completed: 2026-05-03
---

# Phase 02 Plan 03: PTY Spawn Chain Audit Summary

**Complete end-to-end PTY spawn chain audit covering initialCommand injection, dangerousMode flag abuse, pty:write keystroke injection, and .clave file supply-chain attack with 1.5x severity multiplier applied**

## Performance

- **Duration:** 3 min
- **Started:** 2026-05-03T05:55:27Z
- **Completed:** 2026-05-03T05:58:50Z
- **Tasks:** 1
- **Files modified:** 1

## Accomplishments
- Traced pty:spawn chain from all 11 renderer spawnSession call sites through preload to pty.spawn() and initialCommand write at pty-manager.ts:183-190
- Documented dangerousMode flag flow from .clave file parsing (clave-file-handlers.ts:100) through pinned-store.ts to --dangerously-skip-permissions at pty-manager.ts:145-146
- Documented pty:write keystroke injection with session ID obtainability via pty:list, covering injection into both bare shells and active Claude Code sessions
- Fully traced .clave supply-chain attack from malicious file content through resolveGroup() parsing, pinned group import, toolbar rendering, to ToolbarTerminalPopover auto-execution
- Documented CWD validation absence at all three layers (preload, IPC handler, manager)
- Provided two concrete attack scenarios (XSS and .clave supply chain) with step-by-step narratives
- Applied 1.5x severity multiplier: 3 CRITICAL ratings (pty:spawn+initialCommand, dangerousMode, .clave supply chain) and 1 HIGH rating (pty:write)

## Task Commits

Each task was committed atomically:

1. **Task 1: Trace PTY spawn chain and .clave file trust model** - `4826f30` (docs)

## Files Created/Modified
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-03-pty-spawn.md` - 535-line finding document with 9 sections covering all PTY attack vectors

## Decisions Made
- Rated .clave supply-chain attack as CRITICAL with Medium attack complexity (requires two user interactions) rather than Low complexity -- the user must explicitly add the workspace AND click the toolbar terminal button
- Escalated dangerousMode from base HIGH to final CRITICAL because combining it with pty:write enables completely unrestricted AI-driven code execution (Claude runs without permission checks + attacker can type prompts into the session)
- Kept pty:write at HIGH rather than CRITICAL because it requires a pre-existing active session, though session IDs are easily obtainable via pty:list

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Three of four RCE finding documents complete (RCE-01, RCE-02, RCE-03)
- Ready for RCE-04 (clave file handler arbitrary path audit)
- PTY findings cross-reference SSH findings (dangerousMode + pty:write creates compound attack surface)

---
*Phase: 02-critical-rce-vectors*
*Completed: 2026-05-03*
