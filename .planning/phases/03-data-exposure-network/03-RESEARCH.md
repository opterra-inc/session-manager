# Phase 3: Data Exposure & Network - Research

**Researched:** 2026-05-03
**Domain:** Network transport security, credential storage, auto-updater integrity, XSS attack surface
**Confidence:** HIGH

## Summary

Phase 3 audits four distinct security domains: OpenClaw WebSocket transport, credential storage mechanisms, auto-updater integrity, and the CSP/XSS attack surface. All four areas have clear source code to audit with well-defined boundaries.

The OpenClaw WebSocket client (`src/main/openclaw-client.ts`) uses exclusively `ws://` (plaintext) connections, with the auth token transmitted in the JSON connect payload body rather than in HTTP headers. The token is stored in plaintext in `locations.json` alongside other location metadata -- it is NOT encrypted via `safeStorage` like SSH passwords are. The CSP in `src/renderer/index.html` defines `default-src 'self'` but notably omits `connect-src`, which in Electron's context means the main process (where WebSocket connections originate) is unaffected by CSP anyway since CSP only governs the renderer. Three `dangerouslySetInnerHTML` sites all consume output from shiki's `codeToHtml()`, which does HTML-escape source content, but the chain from file content to rendered HTML needs careful tracing. The auto-updater uses `electron-updater` 6.7.3, which is NOT affected by CVE-2024-39698 (Windows-only, patched in 6.3.0-alpha.6), but other auto-updater security properties need assessment.

**Primary recommendation:** Audit each of the four domains as separate findings documents, following the established Phase 2 methodology with source-verified chain traces and 1.5x severity multiplier.

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions
- **D-01:** Rate ws:// transport as HIGH severity regardless of intended deployment context -- users may deploy on public networks where traffic is interceptable. Document both LAN-only and internet exposure scenarios.
- **D-02:** Audit the full WebSocket lifecycle: connection handshake (auth token transmission), message schema validation, reconnection behavior, and whether received data is validated before rendering/execution.
- **D-03:** Check whether OpenClaw token is transmitted in cleartext during handshake (x-api-key header / URL param exposure).
- **D-04:** Comprehensive audit of ALL persistence mechanisms -- safeStorage encrypted credentials, plaintext tokens in JSON files (locations.json, clave-preferences.json), localStorage keys, and userData directory files. Any stored data in a terminal multiplexer could be security-sensitive.
- **D-05:** Document safeStorage platform limitations (availability depends on keychain/keyring, fallback behavior on Linux).
- **D-06:** Assess SSH key file handling -- privateKeyPath storage in location configs, whether file permissions are checked, whether key material is cached in memory.
- **D-07:** Full mechanism audit, not just version check. Trace: HTTPS enforcement (or lack), signature verification, downgrade protection, update channel authenticity.
- **D-08:** Verify electron-updater 6.7.3 against CVE-2024-39698 specifically -- check if the version is affected and what the vulnerability enables.
- **D-09:** Document the update flow end-to-end: check interval (30min), download behavior (autoDownload:false), install timing (autoInstallOnAppQuit:true), and whether any of these can be manipulated.
- **D-10:** Source-only analysis with theoretical exploit chain construction -- consistent with Phase 1-2 methodology. Do not require runtime testing.
- **D-11:** Trace all 3 dangerouslySetInnerHTML sites to their data sources. Assess whether attacker-controlled input can reach them.
- **D-12:** Assess shiki HTML output chain: does syntax highlighting produce HTML that could contain executable JavaScript? Can a malicious file name or content trigger XSS through the highlighting pipeline?
- **D-13:** Analyze CSP headers for completeness -- what's allowed, what's blocked, are there gaps that enable script injection?
- **D-14:** Apply 1.5x severity multiplier from Phase 1 framework consistently across all findings.
- **D-15:** Each finding document follows the same structure as Phase 2: executive summary, full chain trace, exploit scenario, severity rating, remediation guidance.
- **D-16:** Cross-reference findings with Phase 2 exploit chains where applicable (e.g., credential exfiltration via clave:read-image + network exfiltration via OpenClaw).

### Claude's Discretion
- Organization of findings across documents (one per requirement vs. combined) -- choose based on natural grouping
- Level of CVE research detail -- cite relevant CVEs where they exist, don't force citations where none apply
- Whether to include a combined attack scenario showing data exposure + Phase 2 RCE chaining

### Deferred Ideas (OUT OF SCOPE)
None -- discussion stayed within phase scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| NET-01 | OpenClaw WebSocket audit -- plaintext ws:// transport, auth token in cleartext handshake, received data schema validation | OpenClaw client source fully read; ws:// hardcoded at 2 sites; token sent in JSON body during connect RPC; zero schema validation on received messages |
| NET-02 | Credential storage audit -- safeStorage platform limitations, plaintext OpenClaw tokens in locations.json, SSH key file handling | Location manager source read; safeStorage used ONLY for SSH passwords; OpenClaw token stored as plaintext field in locations.json; privateKeyPath stored as string, no permission checks |
| NET-03 | Auto-updater audit -- electron-updater version vs CVE-2024-39698, downgrade protection, HTTPS enforcement, signature verification | Auto-updater source read; v6.7.3 confirmed in lockfile; CVE-2024-39698 is Windows-only and patched since 6.3.0-alpha.6; macOS uses Squirrel.Mac with code signing requirement |
| NET-04 | CSP + XSS audit -- all 3 dangerouslySetInnerHTML sites, CSP header completeness, shiki HTML output chain analysis | CSP meta tag read from index.html; all 3 dangerouslySetInnerHTML sites identified; shiki escapes content via codeToHtml; react-markdown does NOT use rehype-raw (no raw HTML rendering) |
</phase_requirements>

## Architectural Responsibility Map

| Capability | Primary Tier | Secondary Tier | Rationale |
|------------|-------------|----------------|-----------|
| OpenClaw WebSocket transport | Main Process | -- | WebSocket client (`ws` package) runs in Node.js main process, not renderer |
| Credential storage (safeStorage) | Main Process | -- | `electron.safeStorage` API only available in main process |
| Credential storage (localStorage) | Renderer | -- | `localStorage` runs in Chromium renderer context |
| Auto-updater | Main Process | -- | `electron-updater` runs entirely in main process |
| CSP enforcement | Renderer | -- | CSP meta tag governs renderer's Chromium context only |
| XSS / dangerouslySetInnerHTML | Renderer | Main Process | HTML rendered in renderer, but data originates from main process file reads |

## Standard Stack

This phase is a source code audit, not implementation. The "standard stack" is the set of Clave components being audited.

### Audit Targets
| Component | Version | Purpose | Audit Focus |
|-----------|---------|---------|-------------|
| `ws` | 8.19.0 | WebSocket client for OpenClaw | Transport security (ws vs wss), auth token handling |
| `electron-updater` | 6.7.3 (lockfile) | Auto-update via GitHub Releases | CVE status, signature verification, downgrade protection |
| `electron.safeStorage` | Electron 39.x | Credential encryption at rest | Platform limitations, what IS vs IS NOT encrypted |
| `shiki` | 3.22.0 | Syntax highlighting producing HTML | XSS potential in HTML output chain |
| `react-markdown` | 10.1.0 | Markdown rendering | XSS potential via plugins/components |
| CSP meta tag | -- | Content Security Policy | Completeness and gaps |

## Architecture Patterns

### OpenClaw WebSocket Connection Flow

```
RENDERER (AddLocationDialog)
  |
  | locationTestConnection(id) -- tests SSH, reads openclawToken from remote ~/.openclaw/openclaw.json
  | locationUpdate(id, { openclawToken, openclawPort }) -- stores token in Location object
  |
  v
MAIN PROCESS (location-handlers.ts)
  |
  | sshManager.exec(id, 'cat ~/.openclaw/openclaw.json') -- reads token via SSH
  | locationManager.updateLocation(id, updates) -- saves to locations.json AS PLAINTEXT
  |
  v
LOCATIONS.JSON (userData directory)
  |
  | openclawToken: "abc123..."  -- PLAINTEXT, not encrypted via safeStorage
  |
  v
MAIN PROCESS (index.ts:116 or agent-handlers.ts:29)
  |
  | openclawClient.connect(id, `ws://${host}:${port}`, token)
  |                              ^^^ ALWAYS ws://, never wss://
  v
OPENCLAW CLIENT (openclaw-client.ts)
  |
  | new WebSocket(wsUrl) -- plaintext connection
  | On connect.challenge event:
  |   request('connect', { auth: { token } }) -- token in JSON body over ws://
  |
  v
REMOTE OPENCLAW GATEWAY
```

### Credential Storage Map

```
ENCRYPTED (safeStorage + macOS Keychain):
  locations-credentials.json -> { locationId: { password: "<base64-encrypted>" } }
  Only SSH passwords are encrypted here.

PLAINTEXT (userData JSON files):
  locations.json -> Location[] with fields:
    - host, port, username, authMethod -- connection metadata
    - privateKeyPath -- filesystem path to SSH private key (not the key itself)
    - openclawToken -- auth token for OpenClaw gateway, PLAINTEXT
    - openclawPort, openclawVersion -- connection parameters

PLAINTEXT (localStorage in renderer):
  clave-theme, clave-app-icon, clave-git-view-mode -- UI preferences (low sensitivity)
  clave-pinned-groups -- workspace definitions (medium sensitivity)
  clave-user-profile -- user display name/email (medium sensitivity)
  clave-ai-assistant-enabled, clave-ai-summaries-enabled -- feature flags (low sensitivity)
  update-dismissed-version -- update state (low sensitivity)
```

### Auto-Updater Flow

```
MAIN PROCESS (auto-updater.ts)
  |
  | initAutoUpdater() called from index.ts:104
  | autoUpdater.autoDownload = false
  | autoUpdater.autoInstallOnAppQuit = true
  |
  | setTimeout(check, 5000) -- initial check after 5s
  | setInterval(check, 30*60*1000) -- every 30 minutes
  |
  v
ELECTRON-UPDATER 6.7.3
  |
  | checkForUpdates() -> fetches latest-mac.yml from GitHub Releases
  | Provider: github (codika-io/clave, public repo, no auth token)
  | Transport: HTTPS (GitHub Releases default)
  |
  v
IF UPDATE AVAILABLE:
  | Renderer notified via 'updater:update-available' IPC
  | User triggers download via 'updater:start-download' IPC
  | autoUpdater.downloadUpdate() -- downloads update
  |
  v
ON DOWNLOAD COMPLETE:
  | Renderer notified via 'updater:update-downloaded' IPC
  | User triggers install via 'updater:install' IPC
  | autoUpdater.quitAndInstall() -- Squirrel.Mac handles replacement
  |
  v
SQUIRREL.MAC
  | Waits for app quit, replaces binary, relaunches
  | macOS code signing verification enforced by the OS
```

### dangerouslySetInnerHTML Chain

```
FILE CONTENT SOURCE
  |
  | fs:read-file (main process) or sftp:read-file (remote)
  |                                                     
  v
USE-SYNTAX-HIGHLIGHT HOOK (src/renderer/src/hooks/use-syntax-highlight.ts)
  |
  | Content > 100KB? -> manual HTML escape (replace &, <, >) -> safe
  | Content <= 100KB? -> shiki.codeToHtml(content, { lang, theme })
  |                      shiki internally escapes content tokens
  |                      Output: HTML string with <pre><code><span> elements
  v
DANGEROUSLY-SET-INNER-HTML (3 sites)
  |
  | FilePreview.tsx:347 -- file preview floating panel
  | FileContentRenderer.tsx:229 -- file tab content area  
  | MarkdownRenderer.tsx:27 -- code blocks inside markdown
  |
  v
RENDERER DOM -- HTML injected into page
```

### Anti-Patterns to Avoid
- **Reporting CVE impact without version verification:** Must confirm the exact installed version against the CVE's affected range before rating severity.
- **Conflating renderer CSP with main process security:** CSP only governs the renderer's Chromium context. Main process Node.js code (where WebSocket connections originate) is entirely unaffected by CSP.
- **Treating safeStorage as full-coverage:** Only SSH passwords use safeStorage. The OpenClaw token, location metadata, and all other stored data are plaintext.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| CVE verification | Manual changelog reading | NVD/GitHub Advisory Database lookup | Authoritative affected version ranges |
| CSP analysis | Manual header parsing | Systematic directive-by-directive comparison against Electron hardening guides | Easy to miss omitted directives |
| Credential storage assessment | Checking one storage location | Comprehensive catalog of ALL persistence mechanisms | Credentials can leak through any storage path |

## Common Pitfalls

### Pitfall 1: Confusing Renderer CSP with Main Process Security
**What goes wrong:** Analyst concludes CSP blocks WebSocket connections or network access
**Why it happens:** CSP meta tag in `index.html` appears to restrict all connections, but WebSocket connections in Clave originate from the main process (Node.js), which CSP does not govern
**How to avoid:** Clearly separate findings about renderer CSP (governs script execution, image loading, font loading in Chromium) from main process network behavior (ungoverned by CSP)
**Warning signs:** Any claim that "CSP prevents WebSocket connections" is incorrect for this architecture

### Pitfall 2: Dismissing ws:// as LAN-Only
**What goes wrong:** Analyst rates ws:// transport as low severity because OpenClaw is "intended for local networks"
**Why it happens:** Assuming deployment context based on typical usage
**How to avoid:** Per D-01, rate as HIGH regardless. Document both LAN and internet scenarios. Users control deployment, not developers.
**Warning signs:** Any severity rating that assumes the deployment environment

### Pitfall 3: Incomplete Credential Inventory
**What goes wrong:** Only auditing the obviously sensitive storage (safeStorage) while missing plaintext tokens
**Why it happens:** The code correctly encrypts SSH passwords, creating an impression of comprehensive credential protection
**How to avoid:** Enumerate ALL fields stored in ALL persistence files. Cross-reference with the INTEGRATIONS.md data storage catalog.
**Warning signs:** Audit mentions safeStorage without mentioning openclawToken plaintext storage

### Pitfall 4: CVE-2024-39698 Misapplication
**What goes wrong:** Rating electron-updater as vulnerable based on CVE-2024-39698 without checking platform scope
**Why it happens:** CVE description mentions electron-updater generally; easy to miss the Windows-only scope
**How to avoid:** CVE-2024-39698 affects Windows executable signature verification only. Clave is macOS-primary. The installed version (6.7.3) is also well past the fix (6.3.0-alpha.6). Both facts must be documented.
**Warning signs:** Any finding rating Clave as affected by CVE-2024-39698

### Pitfall 5: Shiki XSS Overstating
**What goes wrong:** Claiming shiki introduces XSS without verifying its escaping behavior
**Why it happens:** `dangerouslySetInnerHTML` looks inherently dangerous
**How to avoid:** Trace the actual `codeToHtml()` output. Shiki uses TextMate grammar tokenization and wraps tokens in `<span>` elements. Content characters are HTML-escaped. The risk is theoretical (a shiki bug), not a current exploitable vulnerability.
**Warning signs:** Any finding claiming active XSS through shiki without a specific bypass

## Code Examples

### OpenClaw Token Transmission (Plaintext ws://)

```typescript
// Source: src/main/openclaw-client.ts:236-249
// Token is sent in JSON body during connect RPC over plaintext WebSocket
this.request(locationId, 'connect', {
  minProtocol: 3,
  maxProtocol: 3,
  client: {
    id: 'gateway-client',
    displayName: 'Clave',
    version: '1.14.0',  // NOTE: hardcoded, actual app version is 1.36.1
    platform: process.platform,
    mode: 'backend'
  },
  caps: [],
  auth: entry.token ? { token: entry.token } : undefined,  // TOKEN IN PLAINTEXT
  role: 'operator',
  scopes: ['operator.admin']
})
```

### OpenClaw Token Storage (Plaintext in locations.json)

```typescript
// Source: src/main/ipc-handlers/location-handlers.ts:31-47
// Token read from remote server via SSH, returned to renderer, stored in Location object
let openclawToken: string | undefined
try {
  const cfgResult = await sshManager.exec(id, 'cat ~/.openclaw/openclaw.json 2>/dev/null || echo "{}"')
  try {
    const cfg = JSON.parse(cfgResult.stdout)
    openclawPort = cfg.gateway?.port || 18789
    openclawToken = cfg.gateway?.auth?.token  // Token extracted from remote config
  } catch { openclawPort = 18789 }
} catch { /* no openclaw */ }
return { success: true, openclawVersion, openclawPort, openclawToken }
// Token then stored via locationManager.updateLocation() -> locations.json (PLAINTEXT)
```

### safeStorage Encryption (Only for SSH Passwords)

```typescript
// Source: src/main/location-manager.ts:49-53
// ONLY SSH passwords get safeStorage encryption
if (password) {
  const credentials = this.loadCredentials()
  const encrypted = safeStorage.encryptString(password)
  credentials[newLocation.id] = { password: encrypted.toString('base64') }
  this.saveCredentials(credentials)
}
// OpenClaw tokens are stored directly in the Location object in locations.json
// with NO encryption
```

### CSP Meta Tag (Renderer Only)

```html
<!-- Source: src/renderer/index.html:6-10 -->
<meta
  http-equiv="Content-Security-Policy"
  content="default-src 'self'; script-src 'self' blob:; worker-src 'self' blob:; style-src 'self' 'unsafe-inline'; img-src 'self' data: file:; font-src 'self' data:"
/>
```

**Directive analysis:**
- `default-src 'self'` -- restricts most resources to same origin
- `script-src 'self' blob:` -- scripts from self and blob URLs; `blob:` allows dynamically created scripts (potential concern)
- `worker-src 'self' blob:` -- web workers from self and blob URLs
- `style-src 'self' 'unsafe-inline'` -- styles from self and inline styles (required by Tailwind/Framer Motion)
- `img-src 'self' data: file:` -- images from self, data URIs, and file:// protocol
- `font-src 'self' data:` -- fonts from self and data URIs
- **MISSING: `connect-src`** -- falls back to `default-src 'self'`; but WebSocket is in main process (Node.js) so CSP is irrelevant to it
- **MISSING: `object-src`** -- falls back to `default-src 'self'`; should explicitly be `'none'`
- **MISSING: `base-uri`** -- not set; could allow `<base>` tag injection
- **MISSING: `form-action`** -- not set; falls back to default-src
- **NOTE: `'unsafe-inline'` in style-src** -- allows inline style injection; not directly exploitable for script execution but weakens defense-in-depth

### Shiki HTML Escaping (Content Sanitization)

```typescript
// Source: src/renderer/src/hooks/use-syntax-highlight.ts:56-63
// Large file fallback -- manual HTML escaping
if (content.length > MAX_HIGHLIGHT_SIZE) {
  const escaped = content
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
  setHtml(`<pre style="margin:0;white-space:pre-wrap;">${escaped}</pre>`)
  return
}

// Source: src/renderer/src/hooks/use-syntax-highlight.ts:79-82  
// Normal path -- shiki handles escaping internally
const result = highlighter.codeToHtml(content, {
  lang: actualLang,
  theme: shikiTheme
})
// shiki.codeToHtml() produces HTML with escaped content characters
// Output contains <pre><code><span> elements with HTML-escaped text
```

### react-markdown Safety (No Raw HTML)

```typescript
// Source: src/renderer/src/components/files/MarkdownRenderer.tsx:135-141
// react-markdown does NOT render raw HTML by default
// No rehype-raw plugin is installed or used
// Package.json has no rehype-raw dependency
<ReactMarkdown
  remarkPlugins={remarkPlugins}  // only remark-gfm
  urlTransform={urlTransform}    // custom: allows clave:// URLs, delegates others to default
  children={content}
  components={components}        // custom renderers for heading, code, link, etc.
/>
// Code blocks are rendered via CodeBlock component which uses dangerouslySetInnerHTML
// with shiki output -- the XSS risk is in the shiki chain, not react-markdown itself
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| electron-updater Windows signature bypass (CVE-2024-39698) | Path comparison in Get-AuthenticodeSignature | v6.3.0-alpha.6 (2024) | Windows signature validation now compares output path to intended path |
| electron-updater signature parse error bypass (Doyensec 2020) | Fixed in electron-builder v22.3.5 | 2020 | Parse error no longer allows bypass, but fail-open condition noted |
| `sandbox: true` default in Electron | Default since Electron 20 | August 2022 | Clave explicitly opts out with `sandbox: false` |
| CSP via `session.defaultSession.webRequest` | CSP via HTML meta tag | Both valid | Clave uses meta tag approach; equivalent security |

## Assumptions Log

| # | Claim | Section | Risk if Wrong |
|---|-------|---------|---------------|
| A1 | shiki's `codeToHtml()` HTML-escapes all content characters by default | dangerouslySetInnerHTML Chain | If shiki has an escaping bug, XSS is possible through file preview |
| A2 | macOS Squirrel.Mac verifies code signing on update installation | Auto-Updater Flow | If Squirrel.Mac does not verify, malicious updates could be installed |
| A3 | `electron-updater` fetches `latest-mac.yml` over HTTPS from GitHub Releases | Auto-Updater Flow | If HTTP fallback exists, MITM could serve malicious update metadata |
| A4 | `electron.safeStorage` on macOS uses Keychain for encryption | Credential Storage Map | If it uses a weaker mechanism, encrypted credentials may be recoverable |

**Verification notes:**
- A1: shiki is based on VS Code's tokenizer which escapes content. No known CVEs for shiki XSS. But this is based on training knowledge, not a verified source. [ASSUMED]
- A2: Squirrel.Mac documentation states code signing is required, and macOS Gatekeeper enforces this. [CITED: https://www.electron.build/auto-update.html]
- A3: GitHub Releases serves over HTTPS; electron-updater uses the `publish` config which points to GitHub. [VERIFIED: electron-builder.yml publish config + GitHub HTTPS default]
- A4: Electron docs state safeStorage uses the platform's native secret store (Keychain on macOS). [ASSUMED -- Electron docs are authoritative but not directly verified in this session]

## Open Questions

1. **Does electron-updater 6.7.3 have downgrade protection?**
   - What we know: `checkForUpdates()` compares versions; `autoDownload: false` requires user action
   - What's unclear: Whether the version comparison prevents installing an older version if the update manifest is tampered with
   - Recommendation: Trace the version comparison logic in the source audit; check if `latest-mac.yml` SHA verification is enforced

2. **Can the OpenClaw WebSocket reconnection loop be exploited?**
   - What we know: Exponential backoff reconnection (1s to 30s max); reconnects to the same `wsUrl` with the same `token`
   - What's unclear: If a MITM redirects the connection during reconnection, does the token get sent to the attacker?
   - Recommendation: Document as part of the ws:// transport finding -- reconnection amplifies the exposure window

3. **Is there a path from XSS to OpenClaw token exfiltration?**
   - What we know: OpenClaw token is stored in locations.json (userData), accessible via `location:list` IPC which returns full Location objects
   - What's unclear: Whether `location:list` returns the openclawToken field to the renderer
   - Recommendation: Verify in location-handlers.ts whether the full Location object (including token) is returned

4. **Does `blob:` in script-src CSP create an XSS escalation path?**
   - What we know: `blob:` allows creation of executable JavaScript from blob URLs
   - What's unclear: Whether an attacker who achieves limited injection can escalate to full script execution via blob URL creation
   - Recommendation: Document as a CSP gap finding; `blob:` in script-src weakens the CSP significantly

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | None detected -- zero test coverage across entire codebase |
| Config file | None |
| Quick run command | N/A |
| Full suite command | N/A |

### Phase Requirements -> Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| NET-01 | OpenClaw WebSocket transport audit | manual-only | N/A -- source code audit, not implementation | N/A |
| NET-02 | Credential storage audit | manual-only | N/A -- source code audit, not implementation | N/A |
| NET-03 | Auto-updater audit | manual-only | N/A -- source code audit, not implementation | N/A |
| NET-04 | CSP + XSS audit | manual-only | N/A -- source code audit, not implementation | N/A |

### Sampling Rate
- **Per task commit:** Manual review of finding documents
- **Per wave merge:** Cross-reference findings across all NET requirements
- **Phase gate:** All 4 requirements have findings with chain traces and severity ratings

### Wave 0 Gaps
None -- this is an audit phase producing findings documents, not implementation code. No test infrastructure needed.

## Security Domain

This phase IS the security domain audit. All four requirements (NET-01 through NET-04) are security findings.

### Applicable ASVS Categories

| ASVS Category | Applies | Standard Control |
|---------------|---------|-----------------|
| V2 Authentication | Yes | OpenClaw token auth, SSH authentication methods |
| V3 Session Management | Yes | WebSocket session lifecycle, reconnection |
| V4 Access Control | No | Not in scope for this phase |
| V5 Input Validation | Yes | WebSocket message schema validation (or lack thereof) |
| V6 Cryptography | Yes | safeStorage encryption, ws:// vs wss:// transport encryption |
| V8 Data Protection | Yes | Credential storage, plaintext tokens |
| V9 Communication | Yes | ws:// transport, HTTPS for auto-updater |
| V14 Configuration | Yes | CSP headers, auto-updater settings |

### Known Threat Patterns for This Stack

| Pattern | STRIDE | Standard Mitigation | Clave Status |
|---------|--------|---------------------|--------------|
| Plaintext WebSocket eavesdropping | Information Disclosure | Use wss:// with TLS | NOT mitigated -- ws:// only |
| Auth token in transit | Information Disclosure | TLS transport encryption | NOT mitigated -- token sent over ws:// |
| Auth token at rest | Information Disclosure | OS keychain / encrypted storage | NOT mitigated -- plaintext in locations.json |
| Auto-updater MITM | Tampering | HTTPS + code signing verification | Partially mitigated -- HTTPS via GitHub, code signing via macOS |
| XSS via dangerouslySetInnerHTML | Tampering/Elevation | CSP + HTML sanitization | Partially mitigated -- shiki escapes content, CSP exists but has gaps |
| CSP bypass via blob: | Elevation of Privilege | Remove blob: from script-src | NOT mitigated -- blob: allowed in script-src |
| Downgrade attack on auto-updater | Tampering | Version comparison, signed manifests | Unknown -- needs audit |

## Sources

### Primary (HIGH confidence)
- `src/main/openclaw-client.ts` -- Full source read, ws:// hardcoded, token in connect payload
- `src/main/location-manager.ts` -- Full source read, safeStorage for passwords only, locations.json plaintext
- `src/main/auto-updater.ts` -- Full source read, electron-updater config and flow
- `src/renderer/index.html` -- CSP meta tag read verbatim
- `src/renderer/src/hooks/use-syntax-highlight.ts` -- Full source read, shiki HTML output chain
- `src/renderer/src/components/files/FilePreview.tsx` -- dangerouslySetInnerHTML site #1
- `src/renderer/src/components/files/FileContentRenderer.tsx` -- dangerouslySetInnerHTML site #2
- `src/renderer/src/components/files/MarkdownRenderer.tsx` -- dangerouslySetInnerHTML site #3
- `package-lock.json` -- electron-updater resolved version 6.7.3 [VERIFIED: lockfile parse]
- `electron-builder.yml` -- publish provider: github, codika-io/clave [VERIFIED: file read]
- `build/entitlements.mac.plist` -- macOS entitlements [VERIFIED: file read]

### Secondary (MEDIUM confidence)
- [CVE-2024-39698 GitHub Advisory](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq) -- Windows-only, patched in 6.3.0-alpha.6, CVSS 7.5 [VERIFIED: GitHub Advisory Database]
- [NVD CVE-2024-39698](https://nvd.nist.gov/vuln/detail/CVE-2024-39698) -- Confirms Windows executable signature verifier scope [VERIFIED: NVD]
- [electron-builder auto-update docs](https://www.electron.build/auto-update.html) -- macOS requires code signing, latest-mac.yml manifest [CITED]
- [Doyensec 2020 electron-updater signature bypass](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html) -- Historical vulnerability context [CITED]
- npm registry: electron-updater latest version 6.8.3 [VERIFIED: npm view]

### Tertiary (LOW confidence)
- shiki HTML escaping behavior -- based on training knowledge of TextMate grammar tokenization [ASSUMED]
- safeStorage macOS Keychain backend -- based on Electron documentation knowledge [ASSUMED]

## Metadata

**Confidence breakdown:**
- Standard stack: HIGH -- all source files read directly, versions verified from lockfile and npm registry
- Architecture: HIGH -- all connection flows traced through source code
- Pitfalls: HIGH -- based on direct source code observations and CVE verification
- CVE-2024-39698: HIGH -- verified against NVD and GitHub Advisory (Windows-only, v6.7.3 not affected)
- Shiki XSS: MEDIUM -- shiki's escaping is assumed safe based on training knowledge; no known CVE found, but not verified against official security docs

**Research date:** 2026-05-03
**Valid until:** 2026-06-03 (30 days -- stable domain, no fast-moving dependencies)
