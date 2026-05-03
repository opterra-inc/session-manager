# Phase 4: Defense-in-Depth - Context

**Gathered:** 2026-05-03
**Status:** Ready for planning

<domain>
## Phase Boundary

Assess whether Clave's dependency management and supply chain hygiene meaningfully reduce the attack surface identified in Phases 2-3. This phase audits npm dependencies for known vulnerabilities and reviews all npm lifecycle hooks for suspicious behavior. The question is not "are there vulnerabilities?" but "do the dependencies compound or mitigate the risks already documented?"

</domain>

<decisions>
## Implementation Decisions

### npm Dependency Audit (SCH-01)
- **D-01:** Run `npm audit` on the full dependency tree AND deep-dive on security-sensitive packages: node-pty, ssh2, ws, simple-git, electron-updater, shiki. These are the packages that handle privileged operations (process spawning, SSH connections, WebSocket transport, git operations, auto-updates, code rendering).
- **D-02:** Rate dependency vulnerabilities in context of Clave's attack surface, not in isolation. A vulnerability in node-pty (main process, spawns shells) is more severe than one in a dev-only linting package. Apply the Phase 1 severity multiplier (1.5x for sandbox:false) where the dependency runs in the renderer context.
- **D-03:** Document both the `npm audit` machine output AND a human-readable summary table with: package name, version, vulnerability description, severity, whether it's exploitable in Clave's architecture, and whether it compounds a Phase 2-3 finding.
- **D-04:** Check whether `node-pty` 1.1.0 has known vulnerabilities related to spawn-helper permissions or PTY escape sequences. This is the most security-critical native addon.

### Postinstall Script Audit (SCH-02)
- **D-05:** Review every npm lifecycle hook (postinstall, preinstall, prepare, install) across the FULL dependency tree, not just top-level packages. Use `npm ls --all --json` + grep for lifecycle scripts.
- **D-06:** Flag any lifecycle hook that: downloads external resources, executes shell commands beyond compilation, writes outside its own node_modules directory, or accesses network resources. These are indicators of supply chain attack or overly broad install scripts.
- **D-07:** Document the node-pty postinstall specifically -- it chmod's the spawn-helper binary. Assess whether this is the minimum necessary privilege and whether the permissions are appropriate.
- **D-08:** Check for `preinstall` scripts specifically -- these run before the package is installed and are the highest-risk lifecycle hook for supply chain attacks.

### Methodology
- **D-09:** Apply 1.5x severity multiplier from Phase 1 framework consistently.
- **D-10:** Follow Phase 2-3 finding document structure (executive summary, chain trace, exploit scenario, severity rating, remediation).
- **D-11:** Cross-reference findings with Phase 2 (unvalidated IPC, file handler access) and Phase 3 (network exposure, credential storage) to show how dependency vulnerabilities could be chained with existing attack surface.

### Claude's Discretion
- Whether to split into one or two finding documents (one per requirement vs combined)
- Depth of analysis for dev-only dependencies (devDependencies in package.json)
- Whether to include a dependency graph visualization or just a table

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase 1 Foundations
- `.planning/phases/01-foundation-sandbox-ipc-surface/01-SANDBOX-ANALYSIS.md` -- Severity multiplier framework (1.5x)

### Phase 2-3 Attack Surface (context for dependency risk assessment)
- `.planning/phases/02-critical-rce-vectors/02-T1-COVERAGE-MATRIX.md` -- Which T1 handlers are unprotected
- `.planning/phases/03-data-exposure-network/03-FINDING-NET-01-openclaw-websocket.md` -- ws:// transport (ws package risk context)
- `.planning/phases/03-data-exposure-network/03-FINDING-NET-03-auto-updater.md` -- electron-updater assessment

### Source Files (primary audit targets)
- `package.json` -- Direct dependencies and scripts
- `package-lock.json` -- Full dependency tree with versions
- `node_modules/node-pty/scripts/` -- Postinstall script (spawn-helper chmod)

### Codebase Maps
- `.planning/codebase/STACK.md` -- Technology stack and dependency inventory

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- Phase 1 severity multiplier framework applies to dependency findings
- Phase 2-3 finding document structure provides consistent template

### Established Patterns
- `npm audit` output format is well-known and machine-parseable
- `npm ls --all --json` provides the full dependency tree for lifecycle hook scanning

### Integration Points
- `package.json` scripts section defines project-level lifecycle hooks
- `electron-builder.yml` afterSign/afterPack hooks (build-time only)
- `node-pty` postinstall is the primary native addon lifecycle hook

</code_context>

<specifics>
## Specific Ideas

- node-pty's spawn-helper chmod is documented as a gotcha in CLAUDE.md — verify it's doing the right thing
- Check whether any dependencies pull in native addons that could have their own lifecycle hooks
- simple-git 3.31.1 deserves attention — it executes git commands and could be a vector if it has known command injection vulnerabilities

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 4-defense-in-depth*
*Context gathered: 2026-05-03*
