---
phase: 05-build-pipeline
plan: 02
subsystem: security-audit
tags: [macos-entitlements, dyld-injection, code-signing, notarization, build-scripts, hardening-scorecard]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: 1.5x severity multiplier framework for sandbox:false (assessed as NOT applicable to local-access entitlement attacks)
  - phase: 05-build-pipeline
    provides: SCH-03 Electron fuse audit for combined build hardening scorecard
provides:
  - SCH-04 finding document -- entitlements, code signing, build scripts, severity ratings
  - Build hardening scorecard summarizing all 13 mechanisms across SCH-03 and SCH-04
  - Minimal entitlements plist remediation (remove allow-dyld-environment-variables)
affects: [07-final-verdict, 05-build-pipeline]

# Tech tracking
tech-stack:
  added: []
  patterns: [entitlement-least-privilege-assessment, build-hardening-scorecard-methodology]

key-files:
  created:
    - .planning/phases/05-build-pipeline/05-FINDING-SCH-04-entitlements-build-scripts.md
  modified: []

key-decisions:
  - "1.5x multiplier NOT applied to allow-dyld-environment-variables -- local-access-only attack, not renderer-triggered"
  - "Overall SCH-04 severity rated MEDIUM -- single unnecessary entitlement with local-access prerequisite"
  - "Build hardening scorecard: 5 insecure, 5 configured, 2 need change, 1 defense-in-depth -- all config-only remediations"

patterns-established:
  - "Build hardening scorecard: comprehensive single-table summary of all build-time security mechanisms for Phase 7 synthesis"

requirements-completed: [SCH-04]

# Metrics
duration: 4min
completed: 2026-05-03
---

# Phase 5 Plan 02: macOS Entitlements & Build Script Integrity Summary

**Unnecessary allow-dyld-environment-variables entitlement enables DYLD injection (MEDIUM); code signing properly configured; 13-mechanism build hardening scorecard produced for Phase 7**

## Performance

- **Duration:** 4 min
- **Started:** 2026-05-03T20:31:37Z
- **Completed:** 2026-05-03T20:36:04Z
- **Tasks:** 2
- **Files modified:** 1

## Accomplishments
- Assessed all 3 macOS entitlements against principle of least privilege: `allow-dyld-environment-variables` is unnecessary, enables DYLD_INSERT_LIBRARIES code injection with TCC permission inheritance
- Verified code signing credential management is sound: CSC_LINK in .env excluded from source control, notarization working (36+ releases), hardened runtime enforced
- Reviewed all 3 build scripts + package.json scripts: CLEAN with one `git add -A` LOW concern
- Produced comprehensive 13-mechanism build hardening scorecard spanning SCH-03 fuses and SCH-04 entitlements/signing/scripts for Phase 7 synthesis

## Task Commits

Each task was committed atomically:

1. **Task 1: Audit entitlements and code signing configuration** - `6845fb4` (docs)
2. **Task 2: Severity rating, remediation, and build hardening scorecard** - `1209b49` (docs)

**Plan metadata:** pending

## Files Created/Modified
- `.planning/phases/05-build-pipeline/05-FINDING-SCH-04-entitlements-build-scripts.md` - Complete SCH-04 finding document (518 lines) covering entitlement assessment, code signing, build scripts, severity ratings, remediation, and 13-mechanism hardening scorecard

## Decisions Made
- Applied 1.5x severity multiplier as NOT applicable to allow-dyld-environment-variables finding. The entitlement is exploited via local execution with environment variables, not via renderer compromise -- consistent with SCH-03's treatment of RunAsNode/NODE_OPTIONS/inspector fuses.
- Rated overall SCH-04 as MEDIUM rather than HIGH because the finding is a single unnecessary entitlement requiring pre-existing local access, unlike SCH-03's CRITICAL ASAR compound chain.
- Produced combined build hardening scorecard covering both SCH-03 and SCH-04 to provide Phase 7 with a single-table overview of all 13 build-time security mechanisms.

## Deviations from Plan

None - plan executed exactly as written.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- Phase 5 complete (SCH-03 + SCH-04), ready for Phase 6 (Differentiators)
- Build hardening scorecard ready for Phase 7 synthesis cross-reference
- All build pipeline mechanisms documented with severity ratings and remediation guidance

## Self-Check: PASSED

- FOUND: `.planning/phases/05-build-pipeline/05-FINDING-SCH-04-entitlements-build-scripts.md` (518 lines)
- FOUND: `.planning/phases/05-build-pipeline/05-02-SUMMARY.md`
- FOUND: commit `6845fb4`
- FOUND: commit `1209b49`

---
*Phase: 05-build-pipeline*
*Completed: 2026-05-03*
