---
phase: 04-defense-in-depth
plan: 01
subsystem: security-audit
tags: [npm-audit, supply-chain, simple-git, electron-cve, picomatch, dependency-security]

# Dependency graph
requires:
  - phase: 01-foundation-sandbox-ipc-surface
    provides: 1.5x severity multiplier framework
  - phase: 02-critical-rce-vectors
    provides: T1 coverage matrix showing 83% unvalidated handlers, git handler argument flow
  - phase: 03-data-exposure-network
    provides: electron-updater CVE assessment (NET-03), CSP+XSS assessment (NET-04)
provides:
  - Complete npm dependency audit with contextual vulnerability classification
  - simple-git compound risk chain trace (CVE-2026-28292 + CVE-2026-28291 + Phase 2 unvalidated IPC)
  - Per-CVE Electron exploitability assessment (18 CVEs, all NOT EXPLOITABLE in Clave)
  - Security-sensitive package status table (6 packages individually assessed)
  - Remediation priority list ordered by actionability
affects: [07-synthesis-verdict, security-remediation]

# Tech tracking
tech-stack:
  added: []
  patterns: [contextual-vulnerability-classification, compound-risk-chain-trace]

key-files:
  created:
    - .planning/phases/04-defense-in-depth/04-FINDING-SCH-01-npm-dependency-audit.md
    - .planning/phases/04-defense-in-depth/04-npm-audit-raw.json
  modified: []

key-decisions:
  - "picomatch has two installations: 2.3.1 (RUNTIME via fast-glob) and 4.0.3 (DEV-ONLY via tailwindcss) -- both vulnerable, only RUNTIME copy is security-relevant"
  - "Electron classified as RUNTIME despite being devDependency in package.json -- Electron ships its own binary in packaged app"
  - "simple-git rated HIGH-CRITICAL (not just CRITICAL) reflecting compound risk with Phase 2 unvalidated IPC"
  - "git.raw() open question documented: either CVE enables exploitation OR raw() was always unprotected -- both interpretations yield CRITICAL severity"

patterns-established:
  - "Contextual vulnerability classification: every npm audit finding rated in context of Clave's actual attack surface, not in isolation"
  - "Compound risk documentation: dependency CVEs cross-referenced with prior phase IPC findings to show end-to-end exploit chains"

requirements-completed: [SCH-01]

# Metrics
duration: 4min
completed: 2026-05-03
---

# Phase 4 Plan 01: npm Dependency Audit Summary

**Contextual npm audit classifying 13 vulnerabilities by runtime context, with simple-git@3.31.1 compound risk chain trace and per-CVE Electron exploitability assessment**

## Performance

- **Duration:** 4 min
- **Started:** 2026-05-03T17:58:39Z
- **Completed:** 2026-05-03T18:03:15Z
- **Tasks:** 2
- **Files created:** 2

## Accomplishments
- Captured machine-parseable npm audit JSON (13 vulnerabilities across 943 packages) and classified each by runtime context (3 RUNTIME, 10+ DEV-ONLY)
- Documented simple-git@3.31.1 as HIGH-CRITICAL compound risk with end-to-end chain trace through unvalidated git IPC handlers to git.raw() calls
- Individually assessed all 18 Electron CVEs against Clave's actual API usage (all NOT EXPLOITABLE or LOW)
- Produced security-sensitive package status table covering node-pty, ssh2, ws, simple-git, electron-updater, shiki
- Established remediation priority list: simple-git upgrade (CRITICAL), Electron upgrade (MEDIUM), picomatch (LOW), dev-only (INFORMATIONAL)

## Task Commits

Each task was committed atomically:

1. **Task 1: Run npm audit and capture machine-parseable output** - `1e1235e` (chore)
2. **Task 2: Produce SCH-01 finding document with contextual vulnerability classification** - `1152e30` (docs)

## Files Created/Modified
- `.planning/phases/04-defense-in-depth/04-npm-audit-raw.json` - Raw npm audit JSON (machine output per D-03)
- `.planning/phases/04-defense-in-depth/04-FINDING-SCH-01-npm-dependency-audit.md` - Complete finding document (363 lines)

## Decisions Made
- Classified picomatch as having two separate installations (RUNTIME 2.3.1 + DEV-ONLY 4.0.3) rather than the single entry npm audit reports
- Rated Electron as RUNTIME despite devDependency listing (standard Electron practice -- binary ships in app)
- Documented git.raw() open question about whether option filtering applies to raw() calls
- Applied 1.5x multiplier to simple-git finding since the chain originates from renderer via IPC

## Deviations from Plan

### Auto-fixed Issues

**1. [Rule 1 - Bug] Corrected picomatch runtime context classification**
- **Found during:** Task 1 (contextual classification script)
- **Issue:** Research expected picomatch@2.3.1 as the only runtime instance. Actual lockfile has TWO picomatch versions: 2.3.1 (RUNTIME, under micromatch/node_modules/) and 4.0.3 (DEV-ONLY, top-level). npm audit aggregates them as one entry.
- **Fix:** Separated the two installations in the finding document with distinct runtime context classifications
- **Files modified:** 04-FINDING-SCH-01-npm-dependency-audit.md
- **Verification:** Both versions documented with correct dev flags from lockfile
- **Committed in:** 1152e30 (Task 2 commit)

---

**Total deviations:** 1 auto-fixed (1 bug correction)
**Impact on plan:** Data accuracy improvement. No scope creep.

## Issues Encountered
None

## User Setup Required
None - no external service configuration required.

## Next Phase Readiness
- SCH-01 complete; SCH-02 (postinstall script audit) is the parallel Plan 02
- Phase 4 findings provide dependency context for Phase 7 synthesis and verdict
- simple-git compound risk finding should be prominently featured in the final verdict document

## Self-Check: PASSED

- [x] 04-npm-audit-raw.json exists (1115 lines)
- [x] 04-FINDING-SCH-01-npm-dependency-audit.md exists (363 lines, above 250 minimum)
- [x] 04-01-SUMMARY.md exists
- [x] Commit 1e1235e found (Task 1)
- [x] Commit 1152e30 found (Task 2)
- [x] Finding doc contains all required elements (simple-git, both CVEs, DEV-ONLY/RUNTIME, all 6 packages, 1.5x, remediation)

---
*Phase: 04-defense-in-depth*
*Completed: 2026-05-03*
