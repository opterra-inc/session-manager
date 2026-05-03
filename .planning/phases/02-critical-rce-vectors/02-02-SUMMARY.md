---
phase: 02-critical-rce-vectors
plan: 02
subsystem: security-audit
tags: [ssh, command-injection, rce, ssh2, node-pty, electron-ipc]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: severity multiplier framework (1.5x) and IPC channel inventory (T1 channels 3-6)
provides:
  - Complete SSH command injection audit covering 4 vectors with full chain traces
  - Severity ratings for ssh:exec (CRITICAL), cd ${cwd} (CRITICAL), privateKeyPath (HIGH), ssh:shell-write (HIGH)
  - Combined multi-step attack scenario demonstrating mass SSH server compromise
  - Discovery that privateKeyPath readFileSync is currently latent due to getCredentials() gap
affects: [03-remaining-rce-pty-file-handlers, final-verdict]

# Tech tracking
tech-stack:
  added: []
  patterns: [end-to-end exploit chain tracing from renderer through preload to privileged operation]

key-files:
  created:
    - .planning/phases/02-critical-rce-vectors/02-FINDING-RCE-02-ssh-injection.md
  modified: []

key-decisions:
  - "privateKeyPath rated as latent vulnerability (HIGH not CRITICAL) because getCredentials() currently omits the field -- readFileSync code path exists but is not reachable via standard ssh:connect flow"
  - "cd ${cwd} elevated from HIGH to CRITICAL with 1.5x multiplier due to trivial exploitability with 3 distinct injection payload types"

patterns-established:
  - "Latent vulnerability documentation: when code path exists but is not currently reachable, document both the gap preventing exploitation and the conditions that would activate it"

requirements-completed: [RCE-02]

# Metrics
duration: 3min
completed: 2026-05-03
---

# Phase 2 Plan 02: SSH Command Injection Audit Summary

**Four SSH injection vectors traced end-to-end: ssh:exec arbitrary command passthrough (CRITICAL), cd ${cwd} shell injection via string interpolation (CRITICAL), privateKeyPath latent file read (HIGH), ssh:shell-write ongoing command injection (HIGH)**

## Performance

- **Duration:** 3 min
- **Started:** 2026-05-03T05:48:28Z
- **Completed:** 2026-05-03T05:51:59Z
- **Tasks:** 1
- **Files created:** 1

## Accomplishments
- Traced all 4 SSH-related injection vectors from renderer call site through preload to privileged operation with exact file:line references
- Documented 3 concrete injection payloads for cd ${cwd} (semicolon chaining, $() substitution, backtick substitution)
- Discovered that privateKeyPath file read is currently latent -- getCredentials() in location-manager.ts does not copy privateKeyPath to SSHConnectionConfig despite the field existing in the type and being stored from renderer input
- Produced combined attack scenario showing 7-step mass compromise of all SSH-connected servers
- Applied 1.5x severity multiplier framework yielding 2 CRITICAL and 2 HIGH ratings

## Task Commits

Each task was committed atomically:

1. **Task 1: Trace ssh:exec and cd ${cwd} injection chains** - `9a5c162` (docs)

**Plan metadata:** [pending final commit]

## Files Created/Modified
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-02-ssh-injection.md` - Complete SSH command injection audit with 4 vectors, full chain traces, concrete exploits, combined attack scenario, and severity ratings (594 lines)

## Decisions Made
- **privateKeyPath severity classification:** Rated as HIGH (latent) rather than CRITICAL because `getCredentials()` at location-manager.ts:89-116 does not include `privateKeyPath` in the returned SSHConnectionConfig. The `readFileSync(config.privateKeyPath)` at ssh-manager.ts:59 is unreachable via the standard `ssh:connect` handler flow. However, the type definitions, UI defaults (`~/.ssh/id_ed25519`), and storage logic all indicate this is an unintentional gap, not a security boundary. One line added to `getCredentials()` would activate arbitrary file read.
- **cd ${cwd} elevation to CRITICAL:** The base severity of HIGH was elevated to CRITICAL with the 1.5x multiplier because: (a) three distinct injection payload types demonstrate trivial exploitability, (b) the injection achieves full command execution on the remote server, and (c) the code pattern (template literal string interpolation of user input into shell command) is a textbook vulnerability.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None.

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- SSH injection finding complete, ready for RCE-03 (PTY spawn chain) and RCE-04 (clave file handlers) audits
- The latent privateKeyPath finding should be cross-referenced when auditing credential storage in a later phase
- Combined attack scenario in this finding provides template for multi-vector scenarios in subsequent plans

## Self-Check: PASSED

- FOUND: `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-02-ssh-injection.md` (594 lines)
- FOUND: `.planning/phases/02-critical-rce-vectors/02-02-SUMMARY.md`
- FOUND: commit `9a5c162` (Task 1: SSH injection audit)

---
*Phase: 02-critical-rce-vectors*
*Completed: 2026-05-03*
