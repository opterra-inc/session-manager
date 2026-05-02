# Technology Stack: Electron Security Audit

**Project:** Clave Security Audit
**Researched:** 2026-05-02

## Recommended Stack

This is a source-code-only static audit of a Mac Electron app. No dynamic analysis, no runtime instrumentation, no fuzzing. The stack is organized by audit concern area rather than by "framework vs. library" because this is a toolchain for investigators, not a build system for developers.

### Layer 1: Electron-Specific Static Analysis

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **Electronegativity** | 1.10.3 | Detect Electron misconfigurations and security anti-patterns | The only open-source Electron-specific SAST tool. Checks 30+ patterns: nodeIntegration, contextIsolation, sandbox, webSecurity, CSP, shell.openExternal, allowRunningInsecureContent, enableRemoteModule, etc. AST + DOM parsing against Electron security checklist. Last published March 2023, but the checks it performs are still valid for auditing BrowserWindow config, preload exposure, and webPreferences. | MEDIUM -- stale (3 years without update) but still accurate for the config-level checks Clave needs. Will miss newer Electron 39-specific APIs. |
| **@electron/fuses** | latest | Read fuse configuration from packaged binary | `npx @electron/fuses read --app /path/to/Clave.app` reveals which Electron fuses are flipped: RunAsNode, EnableNodeCliInspectArguments, EnableEmbeddedAsarIntegrityValidation, OnlyLoadAppFromAsar, etc. CVE-2024-23738 through CVE-2024-23743 showed many apps ship with dangerous fuses enabled. Official Electron project tool. | HIGH -- maintained by Electron team, direct binary inspection |
| **Electron Security Checklist (manual)** | N/A | 20-point audit framework from official Electron docs | The authoritative checklist covering nodeIntegration, contextIsolation, sandbox, CSP, webSecurity, shell.openExternal validation, IPC sender validation, navigation restrictions, fuses, and more. Use this as the master audit framework; tools verify subsets of it. | HIGH -- official Electron documentation, current |

### Layer 2: General JavaScript/TypeScript SAST

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **Semgrep CE** | latest | Custom rule-based static analysis for security patterns | Free open-source SAST supporting 30+ languages including TypeScript/JavaScript. Write custom rules for Clave-specific patterns: unvalidated `shell.openExternal`, `dangerouslySetInnerHTML` with tainted input, IPC handlers without sender validation, SSH key reads without path sanitization. The Semgrep registry has 3,000+ community rules but limited Electron-specific coverage -- the value here is writing 5-10 custom rules targeting the known concerns from the codebase mapping. | HIGH -- well-maintained, widely adopted, custom rules are the power feature |
| **eslint-plugin-security** | latest | Detect common Node.js security anti-patterns | Catches child_process misuse, eval() on variables, non-literal require(), regex DoS patterns. Complements Semgrep by running within the existing ESLint setup (Clave already uses ESLint 9). Low friction to add. | HIGH -- maintained by eslint-community, actively updated |

### Layer 3: Dependency / Supply Chain Auditing

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **npm audit** | built-in | Baseline vulnerability scan of dependency tree | Zero-install, runs against GitHub Advisory Database. Start here. Clave has 22 production deps and 16 dev deps -- several are security-sensitive: `node-pty` (PTY spawning), `ssh2` (SSH connections), `ws` (WebSocket), `electron-updater` (auto-update). npm audit catches known CVEs in these. | HIGH -- built into npm, always current |
| **Socket CLI** | latest | Deep package inspection for malicious behavior | Goes beyond CVE matching. Analyzes 70+ behavioral signals: obfuscated code, suspicious network calls, filesystem access, shell execution, install scripts. Critical because npm supply chain attacks (Shai-Hulud worm, Sept 2025 -- 500+ packages compromised) target exactly the kind of packages Clave depends on. Free tier available. Install: `npm install -g @socketsecurity/cli` | MEDIUM -- newer tool, but addresses a real gap npm audit cannot cover. Free tier may have limits. |
| **retire.js** | latest | Detect known-vulnerable JavaScript libraries | Scans both node_modules and bundled JS files. Generates SBOM in CycloneDX format. Catches vulnerabilities npm audit misses in bundled/vendored libraries. | HIGH -- OWASP-endorsed, actively maintained |

### Layer 4: Secrets Detection

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **Gitleaks** | latest | Scan source code and git history for leaked credentials | Fast regex-based scanner. Catches API keys, tokens, passwords, private keys in source files. Clave handles SSH keys, `safeStorage` credentials, and connects to remote gateways -- any hardcoded credential is a critical finding. Install: `brew install gitleaks` | HIGH -- 17k+ GitHub stars, actively maintained, fast |
| **grep/ripgrep (manual)** | system | Targeted searches for security-sensitive patterns | `rg -n "password|secret|token|api_key|private_key" --type ts` plus targeted searches for base64 blobs, hex strings, URLs with credentials. Complements automated tools with investigator judgment. | HIGH -- always works, zero false negatives for exact patterns |

### Layer 5: IPC and Architecture Analysis (Manual)

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **Manual code review** | N/A | Map IPC surface, trace data flows, validate trust boundaries | No automated tool adequately maps Electron IPC attack surface. Must manually enumerate every `ipcMain.handle`/`ipcMain.on` handler, every `contextBridge.exposeInMainWorld` call, every `ipcRenderer.invoke` callsite. Check: input validation, sender verification, privilege scope. This is where the highest-severity findings live. | HIGH -- manual review is the gold standard for IPC auditing |
| **TypeScript compiler** | 5.9.x (installed) | Type-check the codebase for type safety gaps | `npm run typecheck` already configured. TypeScript's type system is a security control -- `any` types, type assertions, and missing null checks in IPC handlers create exploit paths. Run and review all type errors. | HIGH -- already in the project |

### Layer 6: Auto-Updater Security

| Tool | Version | Purpose | Why | Confidence |
|------|---------|---------|-----|------------|
| **Manual review of electron-updater config** | N/A | Verify update integrity, MITM resistance, downgrade protection | Clave uses `electron-updater ^6.7.3`. Historical vulnerabilities include CVE signature validation bypass (pre-6.3.0-alpha.6). Check: (1) updates fetched over HTTPS, (2) signature verification enabled, (3) publisherName pinned correctly, (4) no HTTP fallback, (5) update manifest integrity. Doyensec published detailed guidance (Feb 2026) on building secure Electron auto-updaters. | HIGH -- well-documented attack surface, clear audit criteria |

## What NOT to Waste Time On

| Tool/Approach | Why Skip |
|---------------|----------|
| **ElectroNG** (commercial Doyensec SAST) | Paid tool. Electronegativity OSS + Semgrep custom rules cover the same ground for a source-code audit. |
| **Dynamic analysis / Burp Suite / OWASP ZAP** | PROJECT.md explicitly scopes this as source-code-only audit. No runtime interception needed. |
| **Snyk CLI** | npm audit + Socket CLI cover the same space. Snyk's free tier is limited and adds another account/auth dependency for marginal gain. |
| **Positron** (Electron static analyzer) | Abandoned project with minimal rule coverage. Electronegativity is strictly superior. |
| **Inspectron** (black-box Electron auditor) | Requires running the app with instrumented Electron binary. This is a dynamic analysis tool; out of scope. |
| **OWASP Dependency-Check** | Primarily for Java/.NET ecosystems. npm audit + retire.js are better fits for Node.js/npm. |
| **Electrolint** | Academic project, not maintained. Covered by Electronegativity. |
| **Fuzzing / property-based testing** | Out of scope per PROJECT.md (source audit only, no runtime). |
| **Full Semgrep AppSec Platform** | The paid platform adds CI/CD integration, supply chain scanning, and secrets. For a one-time audit, the free CE CLI is sufficient. |

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| Electron SAST | Electronegativity + Semgrep custom rules | ElectroNG (paid) | Free tools sufficient for source audit; ElectroNG justified only for ongoing CI/CD integration |
| Dependency audit | npm audit + Socket CLI + retire.js | Snyk CLI | Another account/auth for marginal delta; npm audit + Socket cover known CVEs + behavioral signals |
| Secrets scanning | Gitleaks | TruffleHog | TruffleHog's verification feature (checks if secrets are live) is irrelevant for source-code-only audit; Gitleaks is faster and simpler |
| General SAST | Semgrep CE | CodeQL | CodeQL is more powerful but has steeper setup cost; Semgrep custom rules are faster to write for targeted Electron patterns |
| XSS detection | Semgrep rule + manual review | eslint-plugin-no-unsanitized | Mozilla's plugin focuses on innerHTML/insertAdjacentHTML which isn't the React pattern; dangerouslySetInnerHTML needs a custom Semgrep rule |

## Installation

```bash
# Electron-specific analysis
npm install -g @doyensec/electronegativity
npm install -g @electron/fuses

# General SAST (Semgrep installs via pip/brew, not npm)
brew install semgrep
# Or: pip install semgrep

# Dependency auditing (npm audit is built-in)
npm install -g @socketsecurity/cli
npm install -g retire

# Secrets detection
brew install gitleaks

# ESLint security plugin (add to project devDeps)
npm install -D eslint-plugin-security

# Fast source searching
brew install ripgrep
```

## Audit Execution Order

This order minimizes wasted effort by front-loading automated scans and using their output to guide manual review:

1. **npm audit + retire.js + Socket CLI** -- dependency scan first to establish baseline risk profile
2. **Gitleaks** -- quick secrets sweep to catch any hardcoded credentials
3. **Electronegativity** -- automated Electron-specific misconfiguration detection
4. **@electron/fuses read** -- check fuse configuration on a built binary
5. **eslint-plugin-security** -- add to ESLint config, run `npm run lint`
6. **Semgrep with custom rules** -- targeted patterns for Clave-specific concerns (shell.openExternal validation, IPC sender checks, SSH path validation, dangerouslySetInnerHTML)
7. **Manual IPC surface audit** -- enumerate all ipcMain handlers, trace data flows, validate trust boundaries
8. **Manual auto-updater review** -- verify electron-updater configuration and integrity checks
9. **Manual PTY/SSH audit** -- trace spawn chain, verify no command injection paths
10. **Synthesize findings** -- severity-rate all issues, produce verdict document

## Key Clave-Specific Concerns Mapped to Tools

| Concern (from PROJECT.md) | Primary Tool | Secondary Tool |
|---------------------------|-------------|----------------|
| No URL scheme validation on shell.openExternal | Semgrep custom rule | Electronegativity |
| sandbox: false in BrowserWindow | Electronegativity | Manual checklist |
| dangerouslySetInnerHTML on syntax-highlighted content | Semgrep custom rule | Manual review |
| SSH private key read without path validation | Semgrep custom rule | Manual review |
| No IPC input validation or sender origin checks | Manual IPC audit | Semgrep custom rule |
| Zero test coverage | N/A (not fixable in audit) | Flag in findings |
| Outbound network calls | Manual code review (grep for fetch, http, ws, ssh2) | ripgrep |
| Auto-updater MITM risk | Manual electron-updater review | npm audit (for CVEs) |
| Credential storage (safeStorage) | Manual review | Gitleaks (for leaks) |
| PTY spawn chain privileges | Manual review | Semgrep (child_process patterns) |

## Sources

- [Electronegativity (GitHub)](https://github.com/doyensec/electronegativity) -- Electron-specific SAST, last updated 2023
- [Electron Official Security Docs](https://www.electronjs.org/docs/latest/tutorial/security) -- 20-point security checklist
- [Electron Fuses](https://www.electronjs.org/docs/latest/tutorial/fuses) -- Package-time security toggles
- [@electron/fuses (npm)](https://www.npmjs.com/package/@electron/fuses) -- CLI for reading fuse status
- [Doyensec awesome-electronjs-hacking](https://github.com/doyensec/awesome-electronjs-hacking) -- Curated Electron security resources
- [Doyensec Secure Electron Auto-Updater](https://blog.doyensec.com/2026/02/16/electron-safe-updater.html) -- Auto-updater threat model
- [Doyensec Signature Validation Bypass](https://blog.doyensec.com/2020/02/24/electron-updater-update-signature-bypass.html) -- Historical electron-updater CVE
- [Semgrep (GitHub)](https://github.com/semgrep/semgrep) -- Multi-language SAST, 3k+ rules
- [eslint-plugin-security (GitHub)](https://github.com/eslint-community/eslint-plugin-security) -- Node.js security ESLint rules
- [Socket CLI (npm)](https://www.npmjs.com/package/@socketsecurity/cli) -- Behavioral dependency analysis
- [retire.js (GitHub)](https://github.com/RetireJS/retire.js) -- Known-vulnerable JS library scanner
- [Gitleaks (GitHub)](https://github.com/gitleaks/gitleaks) -- Secrets scanner
- [TruffleHog (GitHub)](https://github.com/trufflesecurity/trufflehog) -- Alternative secrets scanner (not recommended for this audit)
- [npm audit docs](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities/) -- Built-in dependency auditing
- [electron-builder auto-update docs](https://www.electron.build/auto-update.html) -- Auto-updater configuration
- [electron-builder security advisory GHSA-9jxc-qjr9-vjxq](https://github.com/electron-userland/electron-builder/security/advisories/GHSA-9jxc-qjr9-vjxq) -- Code signing bypass CVE
- [Bishop Fox: Reasonably Secure Electron](https://bishopfox.com/blog/reasonably-secure-electron) -- Architecture hardening guide
- [DeepStrike Electron Pentest Guide](https://deepstrike.io/blog/penetration-testing-of-electron-based-applications) -- Methodology reference
