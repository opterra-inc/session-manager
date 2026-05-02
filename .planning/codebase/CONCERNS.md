# Codebase Concerns

**Analysis Date:** 2026-05-02

## Tech Debt

**Hardcoded version string in OpenClaw client:**
- Issue: `version: '1.14.0'` is hardcoded in the connect handshake payload
- Files: `src/main/openclaw-client.ts:242`
- Impact: Misreports client version to the OpenClaw gateway after every app update; currently at 1.36.1 per `package.json`
- Fix approach: Read version from `app.getVersion()` or inject at build time from `package.json`

**Oversized Sidebar component:**
- Issue: `Sidebar.tsx` is 1,546 lines containing session spawning, DnD, context menus, group management, pinned groups, remote sessions, and template logic
- Files: `src/renderer/src/components/layout/Sidebar.tsx`
- Impact: Very high cognitive load; adding any feature risks cross-contamination with existing logic; difficult to test in isolation
- Fix approach: Extract `RemoteSessionSection`, `SessionContextMenuController`, and `GroupManagementSection` into separate focused components

**Oversized session store:**
- Issue: `session-store.ts` is 862 lines and serves as a catch-all for UI state (theme, sidebar width, git view mode, diff preview, commit messages, agent IDs, file palette), mixing ephemeral UI with session lifecycle state
- Files: `src/renderer/src/store/session-store.ts`
- Impact: Any component that touches one part of the store re-renders on all unrelated changes
- Fix approach: Extract git/diff state into `git-store.ts`, file browsing state into `file-store.ts`, and leave session lifecycle in `session-store.ts`

**`AppShell.tsx` acting as a second store subscriber hub:**
- Issue: `AppShell.tsx` (722 lines) contains many `useEffect` hooks that react to store changes, agent syncing, SSH lifecycle, keyboard shortcuts, and notification routing — all in one component
- Files: `src/renderer/src/components/layout/AppShell.tsx`
- Impact: Effects are difficult to trace and test; any effect error can break unrelated features
- Fix approach: Move agent sync to `use-agent-sync.ts`, keyboard shortcuts to `use-keyboard-shortcuts.ts`, notification routing to `use-notification-routing.ts`

**SSH `openShell` sends unquoted `cd` command:**
- Issue: `channel.write(`cd ${cwd}\n`)` sends the working directory without shell quoting
- Files: `src/main/ssh-manager.ts:143`
- Impact: Paths with spaces (e.g., `~/My Projects/app`) break the shell initialization; `cd` fails silently
- Fix approach: Quote the path: `channel.write(`cd "${cwd.replace(/"/g, '\\"')}"\n`)`

**Task queue prompt delivery race condition:**
- Issue: `TaskQueue.tsx` writes the prompt then schedules an unconditional fallback `setTimeout(sendPrompt, 20000)` regardless of whether the primary data-event path already fired. The `sent` guard prevents double-send, but the 20s timer still holds a reference to the closed-over variables for 20 seconds after the session may have already been killed
- Files: `src/renderer/src/components/board/TaskQueue.tsx:112`
- Impact: Stale closure leak; can write to a dead session ID if the session is killed within 20 seconds of launch
- Fix approach: Capture a reference to the timeout and clear it in the session `onExit` handler

**Module-level mutable cache never evicted:**
- Issue: `expandedCacheMap` is a module-level `Map` that accumulates per-`cwd` UI state; it grows indefinitely as different repos are opened and never purges entries when sessions close
- Files: `src/renderer/src/components/git/GitStatusPanel.tsx:26`
- Impact: Minor memory leak for users who open many repos in a long-running session
- Fix approach: Add LRU eviction (max 20 entries) or hook into session close events to delete stale entries

**`summarizingIds` module-level Set is never cleared on failure path:**
- Issue: `summarizingIds.delete(sessionId)` only runs in the `finally` block of `fetchSummaryAndComplete`, but the function can be called with a `sessionId` that has already been deleted from the session store before summarization starts — in that case the entry is added but the corresponding session no longer exists in `completeEntry`
- Files: `src/renderer/src/hooks/use-journal-session-sync.ts:12`
- Impact: Low probability data loss; session may not get a completion entry
- Fix approach: Validate session exists before adding to `summarizingIds`

**`localStorage` fragmentation across stores:**
- Issue: UI preferences (theme, sidebar width, git view mode, pinned groups, assistant enable, work tracker, user profile) are scattered as raw `localStorage` calls across 8+ files with ad-hoc string keys like `'clave-theme'`, `'clave-pinned-groups'`, `'clave-git-view-mode'`
- Files: `src/renderer/src/store/session-store.ts`, `src/renderer/src/store/pinned-store.ts`, `src/renderer/src/store/assistant-store.ts`, `src/renderer/src/store/work-tracker-store.ts`, `src/renderer/src/store/user-store.ts`, `src/renderer/src/store/updater-store.ts`
- Impact: No versioning or migration path; a key rename in one store silently drops user preferences; no single place to inspect or reset all stored state
- Fix approach: Introduce a typed `preferences.ts` helper that namespaces all keys and provides a version-aware migration layer

**Model pricing table is manually maintained:**
- Issue: `MODEL_PRICING` in `usage-manager.ts` maps specific model IDs to hard-coded per-token prices; any new Claude model version will default to Sonnet pricing (`getDefaultPricing()`) which may be incorrect
- Files: `src/main/usage-manager.ts:49-57`
- Impact: Incorrect cost estimates displayed to users for new model versions
- Fix approach: Add a pattern-based fallback (prefix matching `claude-opus-*`, `claude-sonnet-*`, `claude-haiku-*`) before the hard default

## Security Considerations

**`shell:openExternal` IPC handler has no URL scheme validation:**
- Risk: Any URL that reaches `shell:openExternal` is opened in the system browser without checking the scheme; a malicious `file://`, `javascript:`, or custom protocol URL sent from a compromised renderer could execute code or exfiltrate files
- Files: `src/main/ipc-handlers/shell-handlers.ts:5-7`
- Current mitigation: `sandbox: false` in `webPreferences` (`src/main/index.ts:36`) means the renderer has full Node access anyway, reducing but not eliminating concern; the `will-navigate` handler blocks navigation but not the IPC path
- Recommendations: Validate that the URL scheme is `https:` or `http:` before calling `shell.openExternal`; consider enabling sandbox mode and using a preload-only API surface

**`sandbox: false` in BrowserWindow webPreferences:**
- Risk: Renderer process has full Node.js access; if any renderer-side code evaluates attacker-controlled content (e.g., via `dangerouslySetInnerHTML` with unsanitized content), it can access the filesystem and spawn processes directly
- Files: `src/main/index.ts:36`
- Current mitigation: contextIsolation is on by default in Electron; contextBridge enforces typed IPC surface; `dangerouslySetInnerHTML` usage is limited to syntax-highlighted code (server-side HTML from `shikijs`) and `react-markdown` rendered content
- Recommendations: Enable sandbox mode with a minimal preload; this is a significant refactor but is the correct Electron security model

**`dangerouslySetInnerHTML` on syntax-highlighted file content:**
- Risk: Syntax highlighting HTML is generated from the `shikijs` library applied to user-controlled file content; if `shikijs` has an XSS bypass, arbitrary HTML executes in the renderer
- Files: `src/renderer/src/components/files/FileContentRenderer.tsx:229`, `src/renderer/src/components/files/FilePreview.tsx:347`, `src/renderer/src/components/files/MarkdownRenderer.tsx:27`
- Current mitigation: HTML is generated by `shikijs` which does escape content; markdown uses `react-markdown` with a custom URL transformer
- Recommendations: Monitor `shikijs` for security advisories; add a CSP header in the main window configuration to limit script execution

**SSH private key read without validation:**
- Risk: `readFileSync(config.privateKeyPath)` reads the private key path stored in `locations.json` without checking if the path is absolute, within a safe directory, or a known key format
- Files: `src/main/ssh-manager.ts:58-61`
- Current mitigation: Private key paths are user-supplied via the Settings UI; the location manager stores them in `userData`; no path traversal protection
- Recommendations: Validate that `privateKeyPath` resolves to a path under `~/.ssh/` or a user-approved directory before reading

## Performance Bottlenecks

**Usage stats scan reads all JSONL files on every `getStats()` call:**
- Problem: `usageManager.getStats()` scans `~/.claude/projects/**/*.jsonl` using `fast-glob`, then parses each changed file line-by-line; on large history sets (hundreds of sessions) this blocks the main process event loop
- Files: `src/main/usage-manager.ts`
- Cause: File-based cache (`UsageCache`) avoids re-parsing unchanged files (mtime check), but the initial glob + stat + parse of all new/changed files runs synchronously in main process IPC handler context
- Improvement path: Move `getStats()` to a worker thread or schedule it as a background task; only recompute incrementally on `ipcMain.handle('usage:get-stats')` if a file watcher detects changes since last call

**Git status poll on every panel focus:**
- Problem: `use-git-status.ts` and `use-multi-repo-status.ts` re-fetch full git status on every panel activation with no caching; each call spawns `simple-git` processes
- Files: `src/renderer/src/hooks/use-git-status.ts`, `src/renderer/src/hooks/use-multi-repo-status.ts`
- Cause: No stale-while-revalidate pattern; results are discarded on component unmount
- Improvement path: Add a per-`cwd` result cache with a TTL of 2–5 seconds; tie invalidation to the existing `gitRefreshTrigger` in `session-store.ts`

**Claude CLI spawned synchronously for commit message generation on main process:**
- Problem: `generateCommitMessage` in `git-manager.ts` spawns `claude` CLI via `execFile` and resolves in a main-process IPC handler; the 60-second timeout means other IPC calls can be blocked if the claude CLI hangs
- Files: `src/main/git-manager.ts:419-455`, `src/main/git-manager.ts:731-771`
- Cause: IPC handlers that await `runClaudePrompt` block the handler queue for that channel until the CLI returns
- Improvement path: Stream progress back via IPC events instead of a single handle; implement a cancellation path

## Fragile Areas

**Title generation relies on file path convention matching:**
- Files: `src/main/title-generator.ts`
- Why fragile: `getJsonlPath` encodes `cwd` by replacing `/` and `.` with `-`, then looks for a matching file under `~/.claude/projects/`. If Claude Code changes its storage path convention, title generation silently stops working for all sessions; there is no fallback diagnostic
- Safe modification: Always test against real Claude Code session files; add `console.warn` when the expected JSONL path does not exist within 10 seconds of session spawn
- Test coverage: No tests exist for this module

**`preloadLoginShellEnv()` race condition on fast spawn:**
- Files: `src/main/pty-manager.ts:34-54`, `src/main/pty-manager.ts:56-76`
- Why fragile: `preloadLoginShellEnv()` starts an async `execFile` call. If `spawn()` is called before the async result arrives (e.g., on very fast startup or when the user immediately opens a session), it falls back to the sync `execFileSync` path which blocks the main thread; both paths can set `loginShellEnv` and the async path silently discards its result if `loginShellEnv !== null`
- Safe modification: The sync fallback is intentional; do not remove it; any change to shell env population must preserve the "sync fallback if not yet cached" guarantee
- Test coverage: None

**SSH shell cleanup is heuristic (cannot reliably map shell → location):**
- Files: `src/main/ssh-manager.ts:194-206`
- Why fragile: `cleanup()` iterates all shells and closes ones whose `channel.writable === false`; it cannot determine which shells belong to a specific location, so all non-writable shells for all locations are cleaned up simultaneously; a transient write error on one location's shell could prematurely close another location's shell
- Safe modification: Add a `shellId → locationId` mapping in `SSHManager` to make cleanup per-location
- Test coverage: None

**`fs.watch` recursive mode falls back silently on Linux:**
- Files: `src/main/ipc-handlers/fs-handlers.ts:52`
- Why fragile: `fs.watch(cwd, { recursive: true })` is only reliable on macOS; on Linux (if ever supported), it silently falls back to non-recursive and misses subdirectory changes; the try/catch at the call site swallows the error
- Safe modification: Check `process.platform` and use a polling fallback or `chokidar` for cross-platform support before adding Linux support

**`openclaw-client` connect handshake version is static:**
- Files: `src/main/openclaw-client.ts:242`
- Why fragile: `minProtocol: 3, maxProtocol: 3` is hardcoded; if the OpenClaw gateway introduces a protocol version 4 with a breaking change, all existing Clave builds will fail to connect without an update
- Safe modification: Expose protocol version constants at the top of the file; document the version compatibility matrix

## Scaling Limits

**PTY sessions accumulate indefinitely during app lifetime:**
- Current capacity: `ptyManager.sessions` is an in-memory `Map`; no upper bound
- Limit: Each PTY session holds a live file descriptor and a node-pty process; at hundreds of concurrent dead sessions (alive: false, not yet killed) memory usage climbs
- Scaling path: Implement a `maxDeadSessions` eviction policy in `PtyManager` that disposes the oldest dead sessions when the map exceeds a threshold (e.g., 50)

**Claude history parser loads all projects on every `historyListProjects` call:**
- Current capacity: Works fine up to a few hundred JSONL files; tested implicitly through usage panel
- Limit: `fast-glob('**/*.jsonl', { cwd: CLAUDE_PROJECTS_ROOT })` on a machine with thousands of sessions (common for power users) can take 1–5 seconds and blocks the IPC response
- Scaling path: Add a persistent index file under `userData` that is rebuilt incrementally using file watchers rather than a full glob on each call

## Missing Critical Features

**No error boundary around terminal panels:**
- Problem: `TerminalErrorBoundary` exists (`src/renderer/src/components/terminal/TerminalErrorBoundary.tsx`) but if the xterm.js instance throws during `FitAddon.fit()` (known fragile path), it propagates up; a single bad terminal can crash the renderer's entire React tree
- Blocks: Reliable multi-session usage when one session encounters a layout edge case

**No IPC input validation / sender origin check:**
- Problem: All `ipcMain.handle` and `ipcMain.on` handlers accept parameters from the renderer without validating sender identity; `_event.sender` is never checked against the known `mainWindow.webContents.id`
- Blocks: Defense-in-depth; currently the only protection is contextBridge preventing arbitrary code from reaching IPC

## Test Coverage Gaps

**Zero test files in the entire codebase:**
- What is not tested: All business logic — PTY session management, git operations, usage stats parsing, title generation, file path validation, SSH session management, OpenClaw WebSocket client reconnect logic
- Files: All of `src/main/`, `src/renderer/src/`
- Risk: Regressions in any core behavior are only caught manually; the `validatePath` traversal guard in `file-manager.ts`, the `shellQuote` function in `session-status-manager.ts`, and the `getLoginShellEnv` sync fallback are all untested critical paths
- Priority: High — especially `src/main/file-manager.ts`, `src/main/pty-manager.ts`, `src/main/git-manager.ts`

---

*Concerns audit: 2026-05-02*
