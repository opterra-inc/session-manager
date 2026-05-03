---
phase: 02-critical-rce-vectors
plan: 01
subsystem: security-audit
tags: [electron, shell-openExternal, shell-openPath, rce, xterm, ipc, exploit-chain]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: "Sandbox analysis (1.5x multiplier), IPC channel inventory (T1 classification)"
provides:
  - "Complete shell.openExternal and shell:openPath exploit chain audit (RCE-01)"
  - "5 renderer call sites traced end-to-end with file:line references"
  - "Click-free autoLaunchLocalhost variant documented"
  - "Guarded vs unguarded setWindowOpenHandler contrast"
  - "xterm.js allowNonHttpProtocols defense-in-depth analysis"
  - "CRITICAL severity rating with 1.5x multiplier applied"
affects: [02-critical-rce-vectors, final-verdict]

# Tech tracking
tech-stack:
  added: []
  patterns: ["exploit-chain-trace: renderer -> preload -> handler -> privileged API with validation gap documentation"]

key-files:
  created:
    - ".planning/phases/02-critical-rce-vectors/02-FINDING-RCE-01-shell-openExternal.md"
  modified: []

key-decisions:
  - "Rated shell:openExternal as CRITICAL (not HIGH) due to 1.5x sandbox multiplier, click-free auto-launch variant, and CVE precedents"
  - "xterm.js default allowNonHttpProtocols:false is a defense-in-depth layer, not a security boundary -- IPC handler remains unprotected"

patterns-established:
  - "Exploit chain trace format: 5 call sites documented with file:line -> preload:line -> handler:line -> API call"
  - "Guarded vs unguarded contrast pattern: same API correctly protected in one path, unguarded in another"

requirements-completed: [RCE-01]

# Metrics
duration: 3min
completed: 2026-05-03
---

# Phase 2 Plan 1: shell.openExternal/openPath Exploit Chain Audit Summary

**CRITICAL-rated shell.openExternal RCE vector: 5 renderer call sites traced through unvalidated IPC handler to arbitrary OS protocol invocation, with click-free autoLaunchLocalhost variant and CVE-2020-25019 precedent**

## Performance

- **Duration:** 3 min
- **Started:** 2026-05-03T05:41:50Z
- **Completed:** 2026-05-03T05:45:19Z
- **Tasks:** 1
- **Files created:** 1

## Accomplishments

- Traced all 5 shell:openExternal renderer call sites end-to-end: use-terminal.ts:73, use-remote-terminal.ts:145, session-store.ts:588, AppShell.tsx:682, TerminalHeader.tsx:35
- Documented the click-free autoLaunchLocalhost exploit variant originating from .clave file parsing (clave-file-handlers.ts:108)
- Traced shell:openPath chain from FilePreview.tsx:168 through preload to shell.openPath()
- Documented the inconsistency between guarded setWindowOpenHandler (index.ts:71-79) and unguarded IPC handler (shell-handlers.ts:5-7)
- Analyzed xterm.js allowNonHttpProtocols default behavior as partial defense-in-depth
- Applied Phase 1 severity framework: HIGH base x 1.5 multiplier = CRITICAL, with CVSS estimate 8.6-9.1
- Cited CVE-2020-25019 (Jitsi Meet) and CVE-2020-16608 as direct precedents

## Task Commits

Each task was committed atomically:

1. **Task 1: Trace shell:openExternal and shell:openPath full exploit chains** - `0378773` (docs)

**Plan metadata:** (pending final commit)

## Files Created/Modified

- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-01-shell-openExternal.md` - Complete exploit chain audit document (554 lines)

## Decisions Made

- Rated as CRITICAL rather than HIGH because the 1.5x severity multiplier from sandbox:false elevates the base HIGH severity, and the click-free autoLaunchLocalhost variant removes the user interaction requirement that would otherwise moderate the rating
- Classified xterm.js default link detection as defense-in-depth rather than a security boundary, because the IPC handler itself has no protection and XSS bypasses xterm.js entirely

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered

None.

## User Setup Required

None - no external service configuration required.

## Next Phase Readiness

- RCE-01 finding complete and ready for cross-reference by subsequent plans (RCE-02, RCE-03, RCE-04)
- The exploit chain trace format established here serves as the template for remaining T1 handler audits
- Remediation guidance provided for all three threat model items (T-02-01, T-02-02, T-02-03)

## Self-Check: PASSED

- FOUND: `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-01-shell-openExternal.md` (554 lines)
- FOUND: `.planning/phases/02-critical-rce-vectors/02-01-SUMMARY.md`
- FOUND: commit `0378773`
- Verification: shell:openExternal count >= 3, shell-handlers.ts count >= 3, setWindowOpenHandler count >= 1, 1.5x multiplier referenced

---
*Phase: 02-critical-rce-vectors*
*Completed: 2026-05-03*
