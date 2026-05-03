---
phase: 03-data-exposure-network
plan: 01
subsystem: security-audit
tags: [websocket, credential-storage, safeStorage, openclaw, ws, encryption, plaintext-token]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: 1.5x severity multiplier framework and IPC channel inventory
  - phase: 02-critical-rce-vectors
    provides: File handler exfiltration channels (clave:read-image, clave:read-file) for credential theft chains
provides:
  - OpenClaw WebSocket transport audit (NET-01) -- ws:// plaintext, cleartext token, zero message validation
  - Credential storage audit (NET-02) -- safeStorage scope, plaintext OpenClaw token, privateKeyPath handling
affects: [07-synthesis-verdict, 04-defense-in-depth]

# Tech tracking
tech-stack:
  added: []
  patterns: [credential-lifecycle-trace, data-at-rest-vs-transit-comparison]

key-files:
  created:
    - .planning/phases/03-data-exposure-network/03-FINDING-NET-01-openclaw-websocket.md
    - .planning/phases/03-data-exposure-network/03-FINDING-NET-02-credential-storage.md
  modified: []

key-decisions:
  - "OpenClaw ws:// rated HIGH (1.5x) regardless of deployment context per D-01 -- users may deploy on public networks"
  - "Plaintext OpenClaw token in locations.json rated HIGH (1.5x) -- auth credential stored without encryption despite safeStorage being available"
  - "safeStorage SSH password handling rated LOW -- appropriately encrypted with fail-closed behavior"
  - "location:list exposes openclawToken to renderer on every call -- recommended stripping sensitive fields"

patterns-established:
  - "Credential lifecycle tracing: creation -> storage -> usage -> deletion with encryption status at each stage"
  - "Data-at-rest vs data-in-transit comparison: same credential (token) vulnerable at both layers"

requirements-completed: [NET-01, NET-02]

# Metrics
duration: 6min
completed: 2026-05-03
---

# Phase 3 Plan 01: OpenClaw WebSocket Transport and Credential Storage Audit Summary

**Plaintext ws:// transport exposes OpenClaw auth tokens in transit; same tokens stored without encryption in locations.json despite safeStorage being available for SSH passwords**

## Performance

- **Duration:** 6 min
- **Started:** 2026-05-03T06:36:42Z
- **Completed:** 2026-05-03T06:42:50Z
- **Tasks:** 2
- **Files created:** 2

## Accomplishments
- Traced complete OpenClaw WebSocket lifecycle: ws:// hardcoded at agent-handlers.ts:29, token in cleartext JSON body, zero message schema validation, infinite reconnection loop amplifying exposure
- Cataloged all 6 credential persistence locations with encryption status: safeStorage (SSH passwords only), locations.json (plaintext tokens + metadata), localStorage, preferences, board, journal
- Documented safeStorage platform limitations: no isEncryptionAvailable() check, Linux keyring fallback concern
- Established cross-references with Phase 2 file exfiltration channels creating credential theft attack chains (XSS -> clave:read-file -> locations.json -> openclawToken)
- Identified location:list IPC returning openclawToken to renderer on every call (unnecessary exposure)

## Task Commits

Each task was committed atomically:

1. **Task 1: Audit OpenClaw WebSocket transport and message handling (NET-01)** - `ed4f1d7` (docs)
2. **Task 2: Audit all credential storage mechanisms (NET-02)** - `4c1db59` (docs)

## Files Created/Modified
- `.planning/phases/03-data-exposure-network/03-FINDING-NET-01-openclaw-websocket.md` - OpenClaw WebSocket transport audit: ws:// plaintext, cleartext token, zero validation, reconnection amplification, CVSS 9.0
- `.planning/phases/03-data-exposure-network/03-FINDING-NET-02-credential-storage.md` - Credential storage audit: safeStorage scope, plaintext OpenClaw token, privateKeyPath handling, platform limitations, CVSS 8.4

## Decisions Made
- Rated ws:// transport HIGH regardless of deployment context (per D-01) -- attackers on shared WiFi/LAN can passively capture tokens
- Rated plaintext OpenClaw token as the primary credential storage gap -- safeStorage exists but is only applied to SSH passwords
- Documented version string mismatch (hardcoded 1.14.0 at openclaw-client.ts:242) as trust/audit concern rather than active exploit
- Identified location:list returning full Location objects (including tokens) to renderer as unnecessary exposure surface

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- NET-01 and NET-02 complete; NET-03 (auto-updater) and NET-04 (CSP/XSS) remain in plan 03-02
- Cross-references established for Phase 7 synthesis: ws:// transport + plaintext token storage + Phase 2 file exfiltration create a multi-layer credential exposure chain
- Phase 4 (defense-in-depth) can reference these findings when assessing whether existing defenses mitigate data exposure

## Self-Check: PASSED

- 03-FINDING-NET-01-openclaw-websocket.md: FOUND (474 lines)
- 03-FINDING-NET-02-credential-storage.md: FOUND (547 lines)
- Commit ed4f1d7: FOUND
- Commit 4c1db59: FOUND

---
*Phase: 03-data-exposure-network*
*Completed: 2026-05-03*
