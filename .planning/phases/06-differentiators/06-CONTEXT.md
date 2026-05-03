# Phase 6: Differentiators - Context

**Gathered:** 2026-05-03
**Status:** Ready for planning

<domain>
## Phase Boundary

Audit security concerns unique to Clave's terminal-multiplexer architecture that generic Electron security guides don't cover. Three areas: (1) terminal output injection via escape sequences in xterm.js, (2) plugin system trust model for code loaded from user-writable directories, (3) session data privacy for captured terminal output and history. These are Clave-specific risks that arise from its role as a terminal session manager.

</domain>

<decisions>
## Implementation Decisions

### Terminal Output Injection (DIF-01)
- **D-01:** Assess xterm.js escape sequence handling end-to-end: PTY output -> main process -> IPC channel -> renderer -> xterm.js terminal instance. Document what filtering (if any) exists at each stage.
- **D-02:** Focus on security-relevant escape sequences: OSC 8 hyperlinks (already partially covered in Phase 2 shell:openExternal), title-setting sequences (can mislead users), bracketed paste mode manipulation, and cursor/screen manipulation that could hide malicious content.
- **D-03:** Assess bidirectional PTY data flow -- can xterm.js output be manipulated to inject input back to the PTY? Document whether xterm.js's input handling could be abused via crafted escape sequences.
- **D-04:** Cross-reference with Phase 2 PTY findings (pty:write injection, pty:spawn initialCommand). The terminal injection assessment should build on rather than duplicate those findings.

### Plugin System Trust Model (DIF-02)
- **D-05:** Document the full plugin loading chain: where plugins are discovered (~/.claude/plugins/), how they're loaded at runtime, what code execution surface they have, and whether any integrity checking or sandboxing exists.
- **D-06:** Assess the trust boundary: plugins live in a user-writable directory. Can a malicious plugin: execute arbitrary code? Access the main process? Intercept IPC? Modify other plugins? Persist across updates?
- **D-07:** Document the inventory system's plugin scanning (src/main/inventory/inventory-manager.ts) and whether it reads plugin content or just metadata.
- **D-08:** Note that the Clave plugin system is separate from Claude Code's plugin system -- Clave reads installed plugins but the loading mechanism and trust model may differ.

### Session Data Privacy (DIF-03)
- **D-09:** Catalog what terminal output/history is captured: session summarization (session-summarizer.ts), title generation (title-generator.ts), Claude Code JSONL history files, session status files, journal entries.
- **D-10:** Document storage locations and access controls for each captured data type. Assess whether sensitive data (passwords, tokens, API keys) that appears in terminal output could be persisted.
- **D-11:** Assess the session-summarizer specifically -- it pipes terminal content to Claude CLI for AI-generated summaries. Does this mean terminal content leaves the local machine? Document the data flow.
- **D-12:** Check whether xterm.js scrollback buffer is accessible to the renderer and whether it persists across session restarts.

### Methodology
- **D-13:** Apply 1.5x severity multiplier from Phase 1 framework where applicable.
- **D-14:** Follow established finding document structure.
- **D-15:** Cross-reference with Phase 2 findings (PTY spawn, pty:write) to show compound chains where terminal-specific risks amplify existing vulnerabilities.

### Claude's Discretion
- Whether to produce three separate finding documents (one per requirement) or combine related areas
- Depth of xterm.js escape sequence analysis beyond security-relevant sequences
- Whether to include a privacy scorecard similar to Phase 5's hardening scorecard

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Phase 1-2 Foundations
- `.planning/phases/01-foundation-sandbox-ipc-surface/01-SANDBOX-ANALYSIS.md` -- Severity multiplier framework
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-01-shell-openExternal.md` -- OSC 8 hyperlink context
- `.planning/phases/02-critical-rce-vectors/02-FINDING-RCE-03-pty-spawn.md` -- PTY spawn chain, pty:write injection

### Source Files (primary audit targets)
- `src/renderer/src/hooks/use-terminal.ts` -- xterm.js terminal setup, data listeners
- `src/renderer/src/hooks/use-remote-terminal.ts` -- Remote terminal setup
- `src/main/pty-manager.ts` -- PTY spawn and data flow
- `src/main/inventory/inventory-manager.ts` -- Plugin/skill scanning
- `src/main/session-summarizer.ts` -- Session summarization (AI-generated)
- `src/main/title-generator.ts` -- Title generation (AI-generated)
- `src/main/session-status-manager.ts` -- Session status file handling
- `src/main/journal-manager.ts` -- Journal entries

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- Phase 2 PTY findings provide the foundation for terminal injection assessment
- Phase 2 shell:openExternal finding already partially covers OSC 8 hyperlinks

### Established Patterns
- Finding document structure from Phases 2-5
- Severity rating with 1.5x multiplier framework

### Integration Points
- xterm.js 6.0.0 terminal emulator in renderer
- node-pty 1.1.0 PTY spawning in main process
- Claude CLI subprocess for summarization/title generation
- ~/.claude/plugins/ directory for plugin discovery

</code_context>

<specifics>
## Specific Ideas

- CLAUDE.md notes "No WebGL: WebGL addon for xterm was removed (context loss issues) — canvas renderer only" -- this is relevant to the rendering pipeline
- The inventory system scans Claude config including skills, plugins, hooks, MCP, memory -- assess what it reads and whether it executes anything
- Session status files in userData/cc-status/ may contain sensitive session metadata

</specifics>

<deferred>
## Deferred Ideas

None -- discussion stayed within phase scope

</deferred>

---

*Phase: 6-differentiators*
*Context gathered: 2026-05-03*
