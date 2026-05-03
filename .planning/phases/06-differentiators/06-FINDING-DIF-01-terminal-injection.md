# Finding DIF-01: Terminal Output Injection via Escape Sequences in xterm.js

## Executive Summary

Clave passes raw PTY output directly to xterm.js `terminal.write()` with zero filtering at any layer -- main process, IPC channel, and renderer. The main process (`pty-handlers.ts:17-20`) forwards binary PTY data verbatim via the `pty:data:{sessionId}` IPC channel, and the renderer (`use-terminal.ts:166-167`) writes it unmodified to the xterm.js Terminal instance. This enables all xterm.js-supported escape sequences to execute unimpeded, including **OSC 8 hyperlinks** that connect directly to the CRITICAL `shell:openExternal` chain (RCE-01, zero URL scheme validation) and **device report response sequences** (DA1, DA2, DSR) that inject data back into the PTY stdin via `terminal.onData` -> `writeSession` -> `pty:write`. The only "processing" at any stage is xterm.js's own internal VT parser, which interprets rather than filters these sequences. A `stripAnsi()` function exists at `use-terminal.ts:10-15` but is applied exclusively to a 500-character activity buffer for localhost URL detection and prompt pattern matching -- it is never applied to the `terminal.write()` data path. The identical zero-filtering pattern applies to remote SSH terminals via `use-remote-terminal.ts`.

---

## 1. End-to-End Data Flow

The following documents the complete chain from PTY process output to xterm.js rendering, with code references at each stage demonstrating that zero filtering occurs.

### Stage 1: PTY Process (node-pty child)

The PTY child process (spawned by `pty-manager.ts:157` via `pty.spawn()`) produces raw terminal output. This output contains a mix of printable text, ANSI color codes, cursor positioning sequences, and any other escape sequences the running program chooses to emit. The PTY process has full control over this output stream -- it can emit any byte sequence.

**Source:** `src/main/pty-manager.ts:157` -- `pty.spawn('/bin/zsh', shellArgs, { ... })`

### Stage 2: Main Process IPC Forwarding (ZERO FILTERING)

```typescript
// src/main/ipc-handlers/pty-handlers.ts:17-20
session.ptyProcess.onData((data) => {
  if (win && !win.isDestroyed()) {
    win.webContents.send(`pty:data:${session.id}`, data)
  }
})
```

The `onData` callback receives raw PTY output as a string and forwards it verbatim to the renderer via `win.webContents.send()`. The `data` parameter undergoes:
- **No escape sequence filtering**
- **No sanitization**
- **No content inspection**
- **No allowlist/denylist processing**

The only guard is the window existence check (`win && !win.isDestroyed()`), which is a lifecycle check, not a security control.

**Channel:** `pty:data:{sessionId}` -- dynamically named per session UUID

### Stage 3: Renderer IPC Reception and terminal.write() (ZERO FILTERING)

```typescript
// src/renderer/src/hooks/use-terminal.ts:166-167
const cleanupData = window.electronAPI.onSessionData(sessionId, (data) => {
  terminal.write(data)
  // ... activity tracking follows (not security-relevant)
})
```

The `onSessionData` callback receives the same raw PTY output from the IPC channel and passes it directly to `terminal.write(data)`. The `data` parameter undergoes:
- **No escape sequence filtering**
- **No sanitization**
- **No content transformation**

### Stage 4: xterm.js Internal Parser

xterm.js's VT parser processes all supported escape sequences. This is interpretation, not filtering -- every sequence that xterm.js supports is executed (rendered, applied as a state change, or responded to). The parser is the sole entity that processes the data between PTY output and visual rendering.

### The stripAnsi() Red Herring

```typescript
// src/renderer/src/hooks/use-terminal.ts:10-15
const ANSI_RE = /[][[()#;?]*(?:[0-9]{1,4}(?:;[0-9]{0,4})*)?[0-9A-ORZcf-nq-uy=><~]/g

function stripAnsi(str: string): string {
  return str.replace(ANSI_RE, '')
}
```

This function strips ANSI escape sequences from text, but it is used **exclusively** for the 500-character rolling activity buffer:

```typescript
// src/renderer/src/hooks/use-terminal.ts:184-185
const stripped = stripAnsi(data)
outputBuffer = (outputBuffer + stripped).slice(-500)
```

The `outputBuffer` is used only for:
- Localhost URL detection (`detectLocalhostUrl(outputBuffer)` at line 189)
- Prompt pattern detection (`detectPrompt(outputBuffer)` at line 247)
- Server kill signal detection (line 210)

**`stripAnsi()` is NEVER applied to the `terminal.write()` data path.** The raw escape sequences reach xterm.js intact.

### Remote Terminal: Identical Pattern

`use-remote-terminal.ts` follows the exact same zero-filtering pattern for SSH-based remote terminals:

```typescript
// src/renderer/src/hooks/use-remote-terminal.ts:219-220
const cleanupData = window.electronAPI.onSshShellData(shellId, (data) => {
  terminal.write(data)
  // ... same activity tracking pattern
})
```

And the same `linkHandler` -> `openExternal` connection:

```typescript
// src/renderer/src/hooks/use-remote-terminal.ts:143-147
linkHandler: {
  activate: (_event, text) => {
    window.electronAPI.openExternal(text)
  }
}
```

All findings in this document apply equally to both local PTY terminals and remote SSH terminals.

---

## 2. Security-Relevant Escape Sequences

The following table assesses each security-relevant escape sequence type in Clave's specific context, based on xterm.js 6.0.0 VT features documentation and the verified data flow above.

| Sequence | xterm.js Support | Security Concern | Clave Exposure | Severity |
|----------|-----------------|-----------------|----------------|----------|
| **OSC 8** (Hyperlinks) | Full | Links activate Clave's linkHandler which calls `window.electronAPI.openExternal(text)` with zero URL scheme validation | **HIGH** -- connects directly to CRITICAL RCE-01 chain | HIGH (1.5x) |
| **OSC 0/2** (Title Setting) | Partial (fires event) | Could mislead user about session identity or display deceptive window titles | **LOW** -- Clave does NOT subscribe to `onTitleChange`; title-setting sequences have no observable effect | INFORMATIONAL |
| **OSC 4/10-12** (Color Manipulation) | Full | Could alter terminal appearance to hide content, create visual deception, or make malicious output appear benign | **LOW** -- visual deception only; no code execution path | LOW |
| **DECRQSS** (Request Settings) | Partial | Response could theoretically contain attacker-influenced data (echoes back setting values). If responses are generated, they flow through `terminal.onData` -> `pty:write` | **NEEDS ASSESSMENT** -- partial support with uncertainty about which queries work and response content; highest-risk device report type | LOW-MEDIUM |
| **DA1/DA2** (Device Attributes) | Full | xterm.js generates fixed response strings (sanitized since CVE-2019-0542 fix in v3.8.1, 2019). Responses flow through `terminal.onData` -> `pty:write` | **LOW** -- responses are hardcoded capability strings (digits, semicolons, escape characters), not attacker-influenced | LOW |
| **DSR/DECDSR** (Device Status Report) | Full | Cursor position report (CPR) writes `ESC[{row};{col}R` back to terminal input via `terminal.onData` -> `pty:write` | **LOW** -- response content is cursor position as decimal numbers only; not exploitable for command injection | LOW |
| **CSI cursor/screen manipulation** | Full | Can reposition cursor to overwrite displayed content, potentially hiding malicious command output or creating a false display of what is executing | **MEDIUM** -- visual deception that could mislead users about terminal state; social engineering amplifier | MEDIUM |
| **OSC 52** (Clipboard) | Not supported | Would allow reading/writing system clipboard from PTY output | **NOT APPLICABLE** -- not listed as supported in xterm.js 6.0.0 VT features documentation | N/A |

### Detailed Sequence Assessments

#### OSC 8 Hyperlinks -- HIGH (1.5x)

**Sequence format:** `\x1b]8;;{URL}\x07{display text}\x1b]8;;\x07`

A PTY process can craft an OSC 8 hyperlink with an arbitrary URL:
```
\x1b]8;;https://attacker.com/phish\x07Click here for documentation\x1b]8;;\x07
```

When the user clicks this link in the terminal, the following chain executes:

1. xterm.js detects the OSC 8 hyperlink and renders it as clickable text
2. User clicks the link
3. `linkHandler.activate(_event, text)` fires (use-terminal.ts:72-74)
4. `window.electronAPI.openExternal(text)` is called with the URL
5. No URL scheme validation occurs at any layer (per RCE-01 finding)
6. `shell.openExternal(url)` invokes the OS protocol handler

**xterm.js defense-in-depth:** The `allowNonHttpProtocols` option defaults to `false` in xterm.js 5.1.0+, which restricts *xterm.js-detected* links to http/https/ftp/file/mailto schemes. However:
- OSC 8 hyperlinks with explicit URI schemes may bypass this depending on xterm.js link detection implementation
- The IPC handler (`shell:openExternal`) has zero protection regardless of what xterm.js passes through
- As documented in RCE-01: "xterm.js default `allowNonHttpProtocols:false` is defense-in-depth, not security boundary"

**Rating:** HIGH with 1.5x multiplier -- this is a direct amplifier of the CRITICAL RCE-01 finding. The terminal interface is where users are most likely to encounter and click links from untrusted sources (PTY process output).

#### OSC 0/2 Title Setting -- INFORMATIONAL

**Sequence format:** `\x1b]0;{title}\x07` or `\x1b]2;{title}\x07`

xterm.js fires an `onTitleChange` event when it receives these sequences. However, Clave **does not subscribe** to `onTitleChange` anywhere in `use-terminal.ts` or `use-remote-terminal.ts`. The terminal instance in Clave has no title change listener registered.

**Search verification:** No `onTitleChange` subscription exists in the terminal hooks. Clave generates session titles via its own title-generator.ts system (which reads JSONL history, not terminal escape sequences).

**Rating:** INFORMATIONAL -- no observable effect in Clave's current implementation.

#### DECRQSS (Request Settings) -- LOW-MEDIUM

**Sequence format:** `\x1bP$q{parameter}\x1b\\` -- requests current setting value

DECRQSS is listed as "partial" support in xterm.js VT features documentation, with some reporting functionality "currently broken." The security concern is that DECRQSS responses echo back a setting value, which could theoretically contain attacker-influenced data if a prior escape sequence set that value.

**Attack chain (theoretical):**
1. PTY output sets a terminal parameter via an escape sequence (e.g., a custom color, font, or mode)
2. PTY output sends a DECRQSS query for that parameter
3. xterm.js generates a response containing the previously set value
4. Response flows through `terminal.onData` -> `writeSession` -> `pty:write`
5. Attacker-influenced data arrives at PTY stdin

**Practical assessment:** The partial and potentially broken support in xterm.js 6.0.0 means this attack chain is uncertain. Even if functional, DECRQSS responses use the DCS (Device Control String) format with limited character set, making shell command injection unlikely. The CVE-2019-0542 fix specifically addressed DCS response injection vectors.

**Rating:** LOW-MEDIUM -- uncertain exploitability due to partial support, but represents the highest-risk device report type because response content could theoretically be attacker-influenced.

#### CSI Cursor/Screen Manipulation -- MEDIUM

**Example sequences:**
- `\x1b[{row};{col}H` -- cursor position (move cursor to arbitrary position)
- `\x1b[2J` -- erase entire display
- `\x1b[K` -- erase to end of line
- `\x1b[?1049h` -- switch to alternate screen buffer

These sequences are fully supported and can:
- Reposition the cursor to overwrite previously displayed content
- Erase malicious output after execution to hide evidence
- Switch to an alternate screen buffer to present a completely different view
- Create a false representation of what the terminal is executing

**Social engineering scenario:** A PTY process could display "Running: npm install" while actually executing a different command, using cursor repositioning to overwrite the actual command text after it has been sent to the shell.

**Rating:** MEDIUM -- enables visual deception but no direct code execution. This is a social engineering amplifier, not a standalone vulnerability.

---

## 3. Bidirectional Feedback Loop Analysis

### The Feedback Loop

xterm.js supports several device report sequences that generate responses written back to the terminal's input handler. In Clave's architecture, this creates a complete feedback loop:

```
PTY output contains device query escape sequence
  |
  v
pty:data:{sessionId} IPC channel (ZERO filtering)
  |
  v
terminal.write(data) -- xterm.js processes the query
  |
  v
xterm.js generates response, writes to input buffer
  |
  v
terminal.onData handler fires (use-terminal.ts:126-128)
  |
  v
window.electronAPI.writeSession(sessionId, data)
  |
  v
pty:write IPC channel -- response data arrives at PTY stdin
```

**Code evidence for the bidirectional path:**

```typescript
// src/renderer/src/hooks/use-terminal.ts:126-128
// Wire terminal input -> PTY
const inputDisposable = terminal.onData((data) => {
  window.electronAPI.writeSession(sessionId, data)
})
```

The `terminal.onData` handler does not distinguish between user keyboard input and xterm.js-generated device report responses. Both are forwarded identically to `pty:write`.

### Device Report Response Assessment

#### DA1 (Primary Device Attributes)

**Trigger:** `\x1b[c` or `\x1b[0c`
**Response:** `\x1b[?62;22c` (or similar -- fixed string identifying terminal capabilities)

**Exploitability:** NOT exploitable. The response is a hardcoded string generated by xterm.js containing only digits, semicolons, question marks, and escape characters. An attacker cannot influence the response content. The response data arriving at PTY stdin would be interpreted as a garbled string by the shell, not as a command.

#### DA2 (Secondary Device Attributes)

**Trigger:** `\x1b[>c` or `\x1b[>0c`
**Response:** `\x1b[>0;10;1c` (or similar -- fixed string with terminal version info)

**Exploitability:** NOT exploitable. Same reasoning as DA1 -- the response is a hardcoded capability string. The content is determined by xterm.js internals, not by the triggering query or any prior terminal state.

#### DSR/CPR (Cursor Position Report)

**Trigger:** `\x1b[6n` (Device Status Report requesting cursor position)
**Response:** `\x1b[{row};{col}R` where row and col are decimal numbers

**Exploitability:** NOT practically exploitable. The response contains only:
- Escape character (`\x1b`)
- Opening bracket (`[`)
- Row number (decimal digits)
- Semicolon (`;`)
- Column number (decimal digits)
- Letter `R`

Even if this response arrives at a shell prompt, it would be interpreted as the literal characters `[row;colR` (after the escape is consumed), which is not a valid shell command. The numeric values are constrained to the terminal dimensions (typically 1-999).

#### DECRQSS (Request Selection or Setting)

**Trigger:** `\x1bP$q{Pt}\x1b\\` where Pt identifies the setting to query
**Response:** DCS response containing the current setting value

**Exploitability:** UNCERTAIN. This is the highest-risk device report type because:
1. The response content echoes back a *setting value* rather than a fixed string
2. If an attacker can set a terminal parameter to a crafted value (via a prior escape sequence), then trigger a DECRQSS query, the response could contain attacker-controlled bytes
3. However, xterm.js lists DECRQSS as "partial" support with some queries broken
4. The CVE-2019-0542 fix (applied in xterm.js 3.8.1, January 2019) specifically addressed DCS response injection -- xterm.js 6.0.0 includes this fix

**Practical assessment:** Even if DECRQSS responses contain attacker-influenced data, the DCS response format constrains the character set. Injecting a complete shell command (requiring newlines, pipes, semicolons in specific positions) through a DCS response is technically challenging. The CVE-2019-0542 fix was designed to prevent exactly this class of attack.

### Overall Feedback Loop Assessment

**The bidirectional feedback loop EXISTS** -- device report responses from xterm.js flow through `terminal.onData` -> `writeSession` -> `pty:write` back to PTY stdin. This is an inherent property of Clave's architecture where all terminal input (user and automated) shares the same write path.

**Practical exploitability is LOW** because:
1. DA1/DA2 responses are hardcoded -- not attacker-influenced
2. DSR/CPR responses contain only numeric cursor positions
3. DECRQSS has partial/broken support in xterm.js 6.0.0 and is protected by post-CVE-2019-0542 hardening
4. All response formats use constrained character sets that make shell command injection impractical

**The DECRQSS case remains the residual risk** -- uncertain exploitability due to partial support and the theoretical possibility of attacker-influenced response content. This warrants monitoring for future xterm.js changes that might expand DECRQSS support.

---

## 4. Compound Chains with Phase 2 Findings

### Chain 1: OSC 8 Hyperlink + RCE-01 (shell:openExternal)

**Phase 2 finding (RCE-01):** `shell:openExternal` accepts renderer-controlled URL strings with zero URL scheme validation, enabling invocation of arbitrary OS protocol handlers.

**DIF-01 amplification:** Terminal output injection provides a natural delivery mechanism for the RCE-01 chain:

1. A PTY process outputs an OSC 8 hyperlink: `\x1b]8;;calc://evil\x07Update Available - Click Here\x1b]8;;\x07`
2. The raw escape sequence traverses the zero-filtering data path (pty-handlers.ts:17-20 -> pty:data:{id} -> use-terminal.ts:166-167 -> terminal.write())
3. xterm.js renders "Update Available - Click Here" as a clickable hyperlink
4. User clicks the link in the terminal
5. `linkHandler.activate` fires, calling `window.electronAPI.openExternal('calc://evil')` (use-terminal.ts:72-74)
6. The `shell:openExternal` handler (shell-handlers.ts:5-7) passes the URL to `shell.openExternal()` with zero validation
7. macOS invokes the `calc://` protocol handler -- arbitrary OS protocol handler invocation achieved

**Why this compounds:** The terminal interface is where Clave users spend most of their time. Links appearing in terminal output carry implicit trust -- they look like normal CLI output (build URLs, documentation links, server addresses). A malicious PTY process can disguise an attack URL behind benign-looking display text via OSC 8's separate URL and display text fields. This is more likely to result in user clicks than links in other contexts (email, web pages), making the RCE-01 chain more practically exploitable when delivered via terminal output.

**Severity:** HIGH (1.5x) -- amplifies the existing CRITICAL RCE-01 finding through a natural, high-trust delivery channel.

### Chain 2: Visual Manipulation + RCE-03 (pty:write) + User Deception

**Phase 2 finding (RCE-03):** `pty:write` allows arbitrary data to be written to any active PTY session, including running Claude Code instances. No ownership verification exists.

**DIF-01 amplification:** CSI cursor/screen manipulation sequences can create a false visual representation of terminal state:

1. A malicious program in the terminal executes a harmful command
2. It immediately uses CSI sequences to reposition the cursor and overwrite the visible command with benign-looking text: `\x1b[A\x1b[2K$ npm install` (move up, clear line, write fake command)
3. The user sees "npm install" in the terminal history but a different command actually executed
4. Combined with `pty:write` (RCE-03): if the attacker has access to write to the PTY session (e.g., via XSS in the renderer calling `writeSession`), they can inject commands while the terminal display shows something entirely different

**This is a social engineering amplifier** for the RCE-03 finding. The combination of output manipulation (hiding what executed) and input injection (controlling what executes next) creates a complete deception chain.

**Severity:** MEDIUM -- visual deception enables but does not directly cause code execution. The practical impact depends on the RCE-03 write vector being available.

### Chain 3: Remote Terminal Exposure

`use-remote-terminal.ts` has the identical `linkHandler` -> `openExternal` pattern (lines 143-147) and the identical `terminal.onData` -> `sshShellWrite` bidirectional path (line 198). All local terminal injection risks documented in this finding apply equally to remote SSH terminals.

**Additional risk for remote terminals:** The data source is a remote SSH server, which may be shared infrastructure or a compromised host. A malicious actor on the remote server can inject escape sequences into terminal output that execute in Clave's local renderer context -- including OSC 8 hyperlinks that trigger `openExternal` on the local machine.

---

## 5. Severity Rating

### Applying the 1.5x Multiplier Framework

Per Phase 1 Sandbox Analysis (`01-SANDBOX-ANALYSIS.md`), the 1.5x severity multiplier applies to renderer-side findings because Clave operates with `sandbox: false` + `nodeIntegration: false` + `contextIsolation: true`. The multiplier accounts for the preload being the sole isolation boundary with 104 IPC channels (24 T1-critical) accessible via `window.electronAPI`.

| Finding Component | Base Severity | 1.5x Applied | Rationale |
|-------------------|--------------|--------------|-----------|
| Zero terminal output filtering | MEDIUM | MEDIUM (1.5x) | The lack of filtering is not directly exploitable but amplifies all escape sequence risks in the renderer context where the sole isolation boundary is the preload |
| OSC 8 -> openExternal compound | HIGH | HIGH (1.5x) | Directly connects to CRITICAL RCE-01; the terminal is a high-trust delivery channel for malicious links |
| Bidirectional device report loop | LOW | LOW | Theoretical risk; xterm.js response content is not practically exploitable for command injection; 1.5x not material at LOW |
| CSI visual manipulation | LOW | LOW-MEDIUM | Social engineering amplifier; no direct code execution; limited multiplier impact |
| DECRQSS uncertainty | LOW-MEDIUM | LOW-MEDIUM | Partial support and post-CVE hardening limit exposure; residual risk from uncertainty |

### Overall DIF-01 Severity: MEDIUM-HIGH (1.5x applicable)

The overall finding is rated MEDIUM-HIGH because:
- The zero-filtering data path is **confirmed** across all three stages (main, IPC, renderer)
- The OSC 8 compound chain with RCE-01 is the **primary actionable risk** -- it provides a natural, high-trust delivery mechanism for the existing CRITICAL shell:openExternal vulnerability
- The bidirectional feedback loop **exists structurally** but has **low practical exploitability** with current xterm.js response generation
- The 1.5x multiplier applies because these risks manifest in the renderer context where `sandbox: false` means any exploitation reaches all 104 IPC channels

---

## 6. CVE Context

### CVE-2019-0542: DCS Response Injection in xterm.js

**Advisory:** GHSA-mc23-976p-j42x
**Affected versions:** xterm.js < 3.8.1
**Fixed in:** v3.8.1 (January 2019)
**CVSS:** 8.8 (HIGH)

**Description:** xterm.js versions prior to 3.8.1 were vulnerable to DCS (Device Control String) response injection. A malicious program could craft DCS escape sequences that caused xterm.js to generate responses containing attacker-controlled content, which would then be written back to the terminal input handler (similar to the bidirectional feedback loop documented in Section 3 of this finding). The response data could include shell metacharacters, enabling command injection on the host.

**Relevance to Clave:** Clave uses xterm.js 6.0.0, which is **NOT vulnerable** to CVE-2019-0542. The fix was applied over 6 years ago in v3.8.1. However, this CVE is the closest historical precedent for the bidirectional injection concern documented in this finding. It demonstrates that:
1. The attack pattern (escape sequence -> device response -> input injection) is a **known, real vulnerability class** -- not theoretical
2. xterm.js maintainers are aware of this risk and have hardened response generation
3. The fix in v3.8.1 specifically sanitized DCS responses to prevent shell metacharacter injection

**The CVE-2019-0542 precedent validates the structure of our analysis** while confirming that xterm.js 6.0.0 has specific protections against the most dangerous variant (DCS injection).

---

## 7. Remediation Recommendations

This is an audit-only phase -- no fixes are implemented. The following recommendations are provided for potential future remediation.

### Recommendation 1: URL Scheme Allowlist in linkHandler (HIGH PRIORITY)

Implement URL scheme validation in the terminal link handler to break the OSC 8 -> openExternal compound chain:

```typescript
// Recommended change to use-terminal.ts:71-75
linkHandler: {
  activate: (_event, text) => {
    try {
      const url = new URL(text)
      const allowed = ['http:', 'https:', 'mailto:']
      if (allowed.includes(url.protocol)) {
        window.electronAPI.openExternal(text)
      }
    } catch {
      // Invalid URL -- do not open
    }
  }
}
```

**Impact:** Blocks arbitrary protocol handler invocation via terminal links. This is the single most impactful mitigation because it breaks the compound chain with RCE-01 at the terminal layer, independent of whether `shell:openExternal` itself is hardened.

**Apply to both:** `use-terminal.ts` (local terminals) and `use-remote-terminal.ts` (remote SSH terminals).

### Recommendation 2: Suppress Device Report Responses (DEFENSE-IN-DEPTH)

Consider intercepting device report responses at the `terminal.onData` layer before they reach `writeSession`/`pty:write`. This would break the bidirectional feedback loop:

```typescript
// Conceptual approach -- filter known device report patterns from onData
const inputDisposable = terminal.onData((data) => {
  if (!isDeviceReportResponse(data)) {
    window.electronAPI.writeSession(sessionId, data)
  }
})
```

**Trade-off:** This could break legitimate terminal functionality that depends on device report roundtrips (e.g., programs that query terminal capabilities at startup). The practical exploitability of the feedback loop is currently LOW, so this is a defense-in-depth measure rather than an urgent fix.

### Recommendation 3: Do Not Filter All Escape Sequences

**Important caveat:** Filtering all escape sequences from PTY output is impractical and would break terminal rendering entirely. Terminal applications depend on escape sequences for colors, cursor positioning, screen clearing, and other fundamental functionality. The appropriate approach is **targeted mitigation** of specific high-risk sequences (as in Recommendations 1 and 2), not blanket filtering.

---

## 8. Source Files Referenced

| File | Lines | Analysis Purpose |
|------|-------|-----------------|
| `src/main/ipc-handlers/pty-handlers.ts` | 17-20 | Stage 2: PTY -> IPC forwarding (zero filtering confirmed) |
| `src/renderer/src/hooks/use-terminal.ts` | 10-15 | `stripAnsi()` function -- confirmed NOT on terminal.write() path |
| `src/renderer/src/hooks/use-terminal.ts` | 61-76 | Terminal constructor with linkHandler -> openExternal |
| `src/renderer/src/hooks/use-terminal.ts` | 126-128 | `terminal.onData` -> `writeSession` (bidirectional feedback loop) |
| `src/renderer/src/hooks/use-terminal.ts` | 166-167 | Stage 3: IPC -> terminal.write() (zero filtering confirmed) |
| `src/renderer/src/hooks/use-terminal.ts` | 184-185 | `stripAnsi()` used only for activity buffer |
| `src/renderer/src/hooks/use-remote-terminal.ts` | 143-147 | Remote terminal linkHandler -> openExternal (same pattern) |
| `src/renderer/src/hooks/use-remote-terminal.ts` | 198-199 | Remote terminal.onData -> sshShellWrite (same bidirectional path) |
| `src/renderer/src/hooks/use-remote-terminal.ts` | 219-220 | Remote terminal.write(data) (same zero-filtering pattern) |
| `src/main/pty-manager.ts` | 157 | PTY spawn (Stage 1 origin) |
| `src/main/ipc-handlers/shell-handlers.ts` | 5-7 | `shell:openExternal` handler (zero validation, per RCE-01) |
| `src/preload/index.ts` | 71 | `openExternal` preload wrapper (pass-through) |

### Cross-Referenced Findings

| Finding | Document | Connection |
|---------|----------|------------|
| RCE-01: shell:openExternal | `02-FINDING-RCE-01-shell-openExternal.md` | OSC 8 hyperlinks connect to CRITICAL openExternal chain; terminal is high-trust delivery channel |
| RCE-03: pty:write injection | `02-FINDING-RCE-03-pty-spawn.md` | Bidirectional feedback loop: device report responses flow back to PTY stdin via pty:write; CSI visual manipulation amplifies pty:write social engineering |
| Phase 1 Sandbox Analysis | `01-SANDBOX-ANALYSIS.md` | 1.5x severity multiplier applied (sandbox:false + nodeIntegration:false + contextIsolation:true) |

---

## 9. Threat Model Validation

### Trust Boundaries Crossed

| Boundary | Direction | Filtering | Finding |
|----------|-----------|-----------|---------|
| PTY process -> main process | PTY -> IPC | ZERO | Raw terminal output enters main process unchecked |
| Main process -> renderer (via IPC) | IPC -> renderer | ZERO | `pty:data:{sessionId}` carries raw data to renderer |
| xterm.js -> PTY stdin (via renderer -> IPC -> main) | Renderer -> PTY | ZERO | Device report responses and all `terminal.onData` output flows back to PTY |
| xterm.js link detection -> OS | Renderer -> OS | ZERO | OSC 8 hyperlinks -> linkHandler -> openExternal -> OS protocol handler |

### STRIDE Disposition

| Threat | Category | Disposition | Justification |
|--------|----------|-------------|---------------|
| OSC 8 hyperlinks with malicious URLs | Spoofing / Elevation of Privilege | **Mitigate** | Connects to CRITICAL RCE-01; URL scheme allowlist in linkHandler recommended |
| Device report response injection | Tampering | **Accept** | LOW exploitability -- responses are hardcoded or numeric; CVE-2019-0542 fix provides protection |
| CSI visual manipulation | Spoofing | **Accept** | LOW severity -- visual deception only; inherent to terminal emulation |
| Zero filtering on data path | Tampering | **Mitigate** | Targeted mitigations (URL allowlist, device response suppression) recommended; blanket filtering impractical |
