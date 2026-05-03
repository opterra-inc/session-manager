# Phase 5: Build Pipeline - Context

**Gathered:** 2026-05-03
**Status:** Ready for planning

<domain>
## Phase Boundary

Determine whether Clave's build and packaging process introduces security weaknesses or fails to enable available hardening mechanisms. This phase audits Electron fuse states, macOS entitlements, and build script integrity -- the packaging layer that determines what protections the shipped binary actually has, regardless of what the source code does.

</domain>

<decisions>
## Implementation Decisions

### Electron Fuses (SCH-03)
- **D-01:** Source-only analysis -- inspect electron-builder.yml, afterSign scripts, and build configuration for fuse settings. Do NOT inspect the actual binary (consistent with source-only audit constraint from PROJECT.md). Document what the configuration SHOULD produce and note what binary inspection would verify.
- **D-02:** Document all security-relevant fuses: RunAsNode, EnableNodeCliInspectArguments, EnableEmbeddedAsarIntegrityValidation, OnlyLoadAppFromAsar, EnableCookieEncryption. For each fuse, document: what it controls, whether it's set, and the security implication of the current state.
- **D-03:** ASAR integrity validation is a critical fuse -- if disabled, an attacker with file write access (documented in Phase 2's clave:write-file finding) could modify the packaged app.asar to inject code that runs with full main process privileges.
- **D-04:** Check whether electron-builder.yml uses afterSign or afterPack hooks that might flip fuses. If no fuse configuration is found, document that as a finding (defaults may not be secure).

### macOS Entitlements (SCH-04)
- **D-05:** Review entitlements.plist (or equivalent in electron-builder.yml) for all entitlement flags. Assess each against principle of least privilege -- is this entitlement necessary for Clave's functionality?
- **D-06:** Focus on security-critical entitlements: `com.apple.security.cs.allow-dyld-environment-variables` (enables library injection), `com.apple.security.cs.disable-library-validation` (allows unsigned dylibs), hardened runtime flags, and any entitlements that weaken Gatekeeper or notarization protections.
- **D-07:** Document code signing configuration -- CSC_LINK, notarization settings, and whether the build process properly signs and notarizes for distribution. Note: credentials are in .env (not committed), so assess the configuration structure, not the actual credentials.

### Build Script Integrity
- **D-08:** Review all scripts in `scripts/` directory and `package.json` scripts section. Check for: credential exposure in build logs, privilege escalation, downloading external resources during build, and any integrity gaps.
- **D-09:** Assess electron-builder.yml `afterSign`, `afterPack`, and publish configuration for security implications.

### Methodology
- **D-10:** Apply 1.5x severity multiplier from Phase 1 framework.
- **D-11:** Follow established finding document structure (executive summary, analysis, security implications, severity rating, remediation).
- **D-12:** Cross-reference with Phase 2 file handler findings -- app.asar modification via clave:write-file would bypass all source-level protections if ASAR integrity is not validated.

### Claude's Discretion
- Whether to combine fuses and entitlements into one finding document or split into two
- Depth of build script analysis beyond what's in scripts/ and package.json
- Whether to include a "defense scorecard" summarizing all hardening mechanisms

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase 1 Foundations
- `.planning/phases/01-foundation-sandbox-ipc-surface/01-SANDBOX-ANALYSIS.md` -- Severity multiplier framework (1.5x)

### Phase 2 (file write context for ASAR integrity assessment)
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-04-file-handlers.md` -- clave:write-file can write arbitrary paths

### Source Files (primary audit targets)
- `electron-builder.yml` -- Packaging configuration, targets, publish settings
- `scripts/release.sh` -- Release script
- `scripts/build.sh` -- Build script (if exists)
- `package.json` -- Scripts section, build configuration
- `entitlements.plist` or `entitlements.mac.plist` -- macOS entitlements (if exists)

### Codebase Maps
- `.planning/codebase/STACK.md` -- Build tooling and configuration

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- electron-builder.yml already documented in CLAUDE.md (signing, notarization, targets)
- Phase 1 severity framework applies to build pipeline findings

### Established Patterns
- Finding document structure from Phases 2-4

### Integration Points
- electron-builder 26.0.12 packages the app
- electron-vite 5.0.0 builds the renderer/main/preload
- afterSign hook (if present) may configure fuses
- macOS code signing via CSC_LINK environment variable

</code_context>

<specifics>
## Specific Ideas

- CLAUDE.md mentions both dmg and zip targets are required -- verify this is correctly configured
- node-pty spawn-helper needs +x permissions -- postinstall handles this, but check if electron-builder preserves permissions in the packaged ASAR
- The `asarUnpack` configuration in electron-builder.yml determines what gets extracted from ASAR -- security-sensitive for native addons

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 5-build-pipeline*
*Context gathered: 2026-05-03*
