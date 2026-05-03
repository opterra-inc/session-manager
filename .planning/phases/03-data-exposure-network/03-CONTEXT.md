# Phase 3: Data Exposure & Network - Context

**Gathered:** 2026-05-03
**Status:** Ready for planning

<domain>
## Phase Boundary

Audit Clave's network transport, credential storage, auto-updater integrity, and XSS attack surface to determine whether the app leaks credentials, transmits sensitive data insecurely, or can be tricked into installing malicious updates. This phase examines data-at-rest and data-in-transit security -- complementing Phase 2's code execution audit with data exposure and network-level concerns.

</domain>

<decisions>
## Implementation Decisions

### OpenClaw WebSocket Transport (NET-01)
- **D-01:** Rate ws:// transport as HIGH severity regardless of intended deployment context -- users may deploy on public networks where traffic is interceptable. Document both LAN-only and internet exposure scenarios.
- **D-02:** Audit the full WebSocket lifecycle: connection handshake (auth token transmission), message schema validation, reconnection behavior, and whether received data is validated before rendering/execution.
- **D-03:** Check whether OpenClaw token is transmitted in cleartext during handshake (x-api-key header / URL param exposure).

### Credential Storage (NET-02)
- **D-04:** Comprehensive audit of ALL persistence mechanisms -- safeStorage encrypted credentials, plaintext tokens in JSON files (locations.json, clave-preferences.json), localStorage keys, and userData directory files. Any stored data in a terminal multiplexer could be security-sensitive.
- **D-05:** Document safeStorage platform limitations (availability depends on keychain/keyring, fallback behavior on Linux).
- **D-06:** Assess SSH key file handling -- privateKeyPath storage in location configs, whether file permissions are checked, whether key material is cached in memory.

### Auto-Updater Integrity (NET-03)
- **D-07:** Full mechanism audit, not just version check. Trace: HTTPS enforcement (or lack), signature verification, downgrade protection, update channel authenticity.
- **D-08:** Verify electron-updater 6.7.3 against CVE-2024-39698 specifically -- check if the version is affected and what the vulnerability enables.
- **D-09:** Document the update flow end-to-end: check interval (30min), download behavior (autoDownload:false), install timing (autoInstallOnAppQuit:true), and whether any of these can be manipulated.

### CSP + XSS Chain Assessment (NET-04)
- **D-10:** Source-only analysis with theoretical exploit chain construction -- consistent with Phase 1-2 methodology. Do not require runtime testing.
- **D-11:** Trace all 3 dangerouslySetInnerHTML sites to their data sources. Assess whether attacker-controlled input can reach them.
- **D-12:** Assess shiki HTML output chain: does syntax highlighting produce HTML that could contain executable JavaScript? Can a malicious file name or content trigger XSS through the highlighting pipeline?
- **D-13:** Analyze CSP headers for completeness -- what's allowed, what's blocked, are there gaps that enable script injection?

### Methodology
- **D-14:** Apply 1.5x severity multiplier from Phase 1 framework consistently across all findings.
- **D-15:** Each finding document follows the same structure as Phase 2: executive summary, full chain trace, exploit scenario, severity rating, remediation guidance.
- **D-16:** Cross-reference findings with Phase 2 exploit chains where applicable (e.g., credential exfiltration via clave:read-image + network exfiltration via OpenClaw).

### Claude's Discretion
- Organization of findings across documents (one per requirement vs. combined) -- choose based on natural grouping
- Level of CVE research detail -- cite relevant CVEs where they exist, don't force citations where none apply
- Whether to include a combined attack scenario showing data exposure + Phase 2 RCE chaining

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase 1 Foundations (severity framework + IPC inventory)
- `.planning/phases/01-foundation-sandbox-ipc-surface/01-SANDBOX-ANALYSIS.md` -- Severity multiplier framework (1.5x for sandbox:false)
- `.planning/phases/01-foundation-sandbox-ipc-surface/01-IPC-INVENTORY.md` -- Complete IPC channel inventory with T1/T2/T3 tiering

### Phase 2 RCE Findings (attack context for data exposure chains)
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-01-shell-openExternal.md` -- URL handling vulnerabilities
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-04-file-handlers.md` -- File exfiltration channels (clave:read-image as base64 exfil)
- `.planning/phases/02-critical-rce-vectors/02-T1-COVERAGE-MATRIX.md` -- T1 handler coverage reference

### Source Files (primary audit targets)
- `src/main/openclaw-client.ts` -- OpenClaw WebSocket client (ws:// transport, auth, reconnection)
- `src/main/location-manager.ts` -- Location storage including encrypted credentials
- `src/main/ssh-manager.ts` -- SSH connection with privateKeyPath handling
- `src/main/auto-updater.ts` -- electron-updater configuration and update flow
- `src/main/index.ts` -- CSP headers, window configuration
- `src/renderer/src/components/files/FilePreview.tsx` -- dangerouslySetInnerHTML usage
- `src/renderer/src/hooks/use-syntax-highlight.ts` -- shiki HTML output chain

### Codebase Maps
- `.planning/codebase/INTEGRATIONS.md` -- External service connections and data storage catalog
- `.planning/codebase/CONCERNS.md` -- Known security considerations

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- Phase 1 IPC inventory provides complete channel listing with T2 channels relevant to this phase (data read/config channels)
- Phase 2 chain trace methodology can be replicated for network-facing code paths

### Established Patterns
- Finding document structure: Executive Summary, Chain Trace, Exploit Scenario, Severity Rating (with 1.5x multiplier), Remediation
- Source-verified claims: every assertion cross-referenced against actual source code with file:line references

### Integration Points
- `electron-updater` 6.7.3 in `src/main/auto-updater.ts` -- GitHub provider, public repo
- `ws` 8.19.0 in `src/main/openclaw-client.ts` -- WebSocket to remote gateway
- `electron.safeStorage` in `src/main/location-manager.ts` -- credential encryption
- `shiki` 3.22.0 lazy-loaded via `src/renderer/src/hooks/use-syntax-highlight.ts` -- syntax highlighting
- `dangerouslySetInnerHTML` at 3 known sites (FilePreview, MarkdownRenderer, and syntax highlight output)

</code_context>

<specifics>
## Specific Ideas

- OpenClaw hardcoded version string (1.14.0 vs actual 1.36.1) at `openclaw-client.ts:242` is a tech debt finding but also relevant to protocol security (version mismatch could affect security behavior)
- CSP analysis should check both the BrowserWindow webPreferences and any meta tags in the HTML
- localStorage stores feature flags and user preferences -- assess whether any stored values could be manipulated to affect security (e.g., disabling security features)

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 3-data-exposure-network*
*Context gathered: 2026-05-03*
