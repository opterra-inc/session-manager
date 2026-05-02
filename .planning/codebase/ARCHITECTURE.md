<!-- refreshed: 2026-05-02 -->
# Architecture

**Analysis Date:** 2026-05-02

## System Overview

```text
┌─────────────────────────────────────────────────────────────────┐
│                    Renderer Process (React)                      │
│  src/renderer/src/                                               │
│  ┌───────────────┐  ┌──────────────┐  ┌───────────────────────┐ │
│  │  Components   │  │ Zustand Stores│  │   Custom Hooks        │ │
│  │  (UI layer)   │  │ (state layer) │  │   (IPC bridge layer)  │ │
│  └───────┬───────┘  └──────┬───────┘  └──────────┬────────────┘ │
│          └─────────────────┴──────────────────────┘             │
│                             │                                    │
│                    window.electronAPI                            │
└─────────────────────────────┬───────────────────────────────────┘
                              │ contextBridge (IPC)
┌─────────────────────────────▼───────────────────────────────────┐
│                    Preload Script                                │
│  src/preload/index.ts — typed window.electronAPI surface        │
└─────────────────────────────┬───────────────────────────────────┘
                              │ ipcRenderer / ipcMain
┌─────────────────────────────▼───────────────────────────────────┐
│                    Main Process (Node.js / Electron)             │
│  src/main/                                                       │
│  ┌──────────────────┐  ┌──────────────────┐                     │
│  │  IPC Handlers    │  │  Domain Managers  │                     │
│  │  ipc-handlers/   │  │  (singletons)     │                     │
│  └──────────┬───────┘  └──────────┬───────┘                     │
│             │                     │                              │
│  ┌──────────▼─────────────────────▼───────────────────────────┐ │
│  │  ptyManager · sshManager · gitManager · locationManager    │ │
│  │  boardManager · journalManager · inventoryManager          │ │
│  │  openclawClient · usageManager · preferencesManager        │ │
│  └────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
         │                                      │
         ▼                                      ▼
  PTY (node-pty)                     SSH/SFTP (ssh2)
  Claude CLI / Gemini CLI            Remote machines (OpenClaw WS)
```

## Component Responsibilities

| Component | Responsibility | File |
|-----------|----------------|------|
| Main entry | Window creation, app lifecycle, manager init | `src/main/index.ts` |
| PtyManager | Spawn/kill/resize node-pty sessions, login-shell env | `src/main/pty-manager.ts` |
| SSHManager | SSH connections, shells, SFTP | `src/main/ssh-manager.ts` |
| GitManager | All git operations (status, commit, push, diff, log) | `src/main/git-manager.ts` |
| LocationManager | Persist local/remote locations, encrypted SSH creds | `src/main/location-manager.ts` |
| BoardManager | Persist task queue to userData/board.json | `src/main/board-manager.ts` |
| JournalManager | Persist daily journal entries, archive | `src/main/journal-manager.ts` |
| InventoryManager | Scan Claude config (skills, plugins, hooks, MCP, memory) | `src/main/inventory/inventory-manager.ts` |
| OpenClawClient | WebSocket connection to remote OpenClaw agents | `src/main/openclaw-client.ts` |
| SessionStatusManager | Watch CC statusLine hook output files → push to renderer | `src/main/session-status-manager.ts` |
| UsageManager | Parse Claude usage JSONL for cost/token stats | `src/main/usage-manager.ts` |
| PreferencesManager | Persist user preferences (appIcon) to userData | `src/main/preferences-manager.ts` |
| IPC Handlers | Route ipcMain calls to domain managers | `src/main/ipc-handlers/` |
| Preload | Expose typed `window.electronAPI` via contextBridge | `src/preload/index.ts` |
| AppShell | Root layout: sidebar, toolbar, main content area | `src/renderer/src/components/layout/AppShell.tsx` |
| SessionStore | Central Zustand store — sessions, groups, UI state | `src/renderer/src/store/session-store.ts` |
| PinnedStore | Workspace/pinned group persistence (localStorage) | `src/renderer/src/store/pinned-store.ts` |
| WorkspaceStore | .clave workspace file management | `src/renderer/src/store/workspace-store.ts` |
| useTerminal | Mount xterm.js, attach IPC data/exit listeners | `src/renderer/src/hooks/use-terminal.ts` |
| clave-channel | npm package: OpenClaw WebSocket server for remote agents | `packages/clave-channel/` |

## Pattern Overview

**Overall:** Three-process Electron app with typed IPC boundary, Zustand state management, and domain-manager singleton pattern in the main process.

**Key Characteristics:**
- All main↔renderer communication goes through the typed `window.electronAPI` surface defined in `src/preload/index.ts`. Direct `ipcRenderer` usage outside preload is forbidden by the contextBridge sandbox.
- Main process domain logic is organized as singletons (`ptyManager`, `sshManager`, `gitManager`, etc.) consumed by thin IPC handler modules in `src/main/ipc-handlers/`.
- Renderer state is entirely in Zustand stores (`src/renderer/src/store/`). Components read store slices via selectors; hooks encapsulate IPC calls and side effects.
- PTY sessions each get a unique UUID; data flows from node-pty → `win.webContents.send('pty:data:{id}')` → xterm.js in renderer via `useTerminal` hook.

## Layers

**Main Process — Domain Managers:**
- Purpose: Business logic, file I/O, process management, external connections
- Location: `src/main/`
- Contains: Class singletons exported as module-level constants, init functions
- Depends on: Node.js built-ins, electron APIs, npm packages (node-pty, ssh2, ws, simple-git)
- Used by: IPC handlers only

**Main Process — IPC Handlers:**
- Purpose: Translate `ipcMain.handle`/`ipcMain.on` calls into domain manager calls
- Location: `src/main/ipc-handlers/`
- Contains: One file per domain (`pty-handlers.ts`, `git-handlers.ts`, etc.)
- Depends on: Domain managers in `src/main/`
- Used by: Registered once at startup in `src/main/ipc-handlers/index.ts`

**Preload:**
- Purpose: Define the typed contract between renderer and main; expose via contextBridge
- Location: `src/preload/index.ts`
- Contains: `electronAPI` object with all `ipcRenderer.invoke` / `ipcRenderer.send` wrappers
- Depends on: Electron contextBridge, ipcRenderer
- Used by: Renderer `window.electronAPI.*` calls

**Renderer — Zustand Stores:**
- Purpose: All client-side state; persisted subset to localStorage
- Location: `src/renderer/src/store/`
- Contains: `session-store.ts` (primary), `pinned-store.ts`, `workspace-store.ts`, `board-store.ts`, `agent-store.ts`, `history-store.ts`, `inventory-store.ts`, `location-store.ts`, `template-store.ts`, `updater-store.ts`, `user-store.ts`, `work-tracker-store.ts`, `assistant-store.ts`
- Depends on: Zustand, `window.electronAPI` (inside actions)
- Used by: React components via selectors

**Renderer — Custom Hooks:**
- Purpose: Encapsulate IPC side effects, xterm lifecycle, git polling
- Location: `src/renderer/src/hooks/`
- Contains: `use-terminal.ts`, `use-git-status.ts`, `use-file-tree.ts`, `use-agent-chat.ts`, etc.
- Depends on: Zustand stores, `window.electronAPI`
- Used by: Components

**Renderer — Components:**
- Purpose: UI rendering
- Location: `src/renderer/src/components/`
- Contains: Feature directories (`layout/`, `terminal/`, `git/`, `files/`, `session/`, `agents/`, `settings/`, `board/`, `usage/`, `history/`, `assistant/`, `work-tracker/`, `inspector/`, `help/`, `ui/`)
- Depends on: Zustand stores, hooks, `lib/utils.ts`, design tokens from `main.css`

**Shared Types:**
- Purpose: Type definitions shared between main and renderer (avoids IPC type drift)
- Location: `src/shared/`
- Contains: `remote-types.ts` (Location, Agent, SSH types), `inventory-types.ts`, `journal-types.ts`

## Data Flow

### PTY Session Lifecycle

1. User triggers new session in renderer (`AppShell.tsx` keyboard shortcut or UI button)
2. `window.electronAPI.spawnSession(cwd, options)` → IPC `pty:spawn` → `src/main/ipc-handlers/pty-handlers.ts`
3. `ptyManager.spawn(cwd, options)` creates node-pty process running `zsh -l -c 'claude --session-id <uuid> --settings <path>'`
4. PTY data streamed via `win.webContents.send('pty:data:{sessionId}', data)`
5. Renderer `useTerminal` hook listens `window.electronAPI.onSessionData(id, cb)` → writes to xterm.js
6. Session metadata returned to renderer → `addSession()` on `useSessionStore`

### Claude Status Updates (statusLine hook)

1. Claude CLI writes JSON status to `{userData}/cc-status/{claudeSessionId}.json` via shell hook script
2. `SessionStatusManager` `fs.watch` detects file change → debounced read → `win.webContents.send('cc-status:update:{sessionId}', status)`
3. Renderer `AppShell.tsx` subscribes via `window.electronAPI.onSessionStatus(id, cb)` → `useSessionStore.setSessionStatus()`

### Remote Agent Connection

1. User adds SSH location → `locationManager.addLocation()` persists to `userData/locations.json`
2. On connect: `sshManager.connect()` → SSH tunnel established
3. If OpenClaw detected: `openclawClient.connect(locationId, wsUrl)` opens WebSocket
4. On agents message: `openclawClient` emits callback → main pushes via `win.webContents.send('agent:agents-updated', locationId, agents)`
5. Renderer `AppShell.tsx` `onAgentsUpdated` → `useAgentStore.setAgents()`

### File Preview / Diff Flow

1. User selects file in file tree or git panel → `useSessionStore.setPreviewFile()` or `setDiffPreview()`
2. `AppShell.tsx` conditionally renders `<FilePreview />` or `<GitDiffPreview />`
3. Components call `window.electronAPI.readFile()` / `window.electronAPI.gitDiff()` on demand

**State Management:**
- All session/UI state in `useSessionStore` (Zustand, in-memory, `src/renderer/src/store/session-store.ts`)
- Theme and app icon persisted to `localStorage` keys (`clave-theme`, `clave-app-icon`)
- Pinned workspace groups persisted to `localStorage` (`clave-pinned-groups`)
- Backend state (locations, board, journal, preferences) persisted to Electron `userData` directory as JSON files

## Key Abstractions

**Session:**
- Purpose: Represents any terminal pane — local PTY, remote SSH shell, remote Claude, or OpenClaw agent
- Examples: `src/renderer/src/store/session-types.ts` (`Session` interface)
- Pattern: Discriminated by `sessionType: 'local' | 'remote-terminal' | 'remote-claude' | 'agent'`

**SessionGroup:**
- Purpose: Named container for multiple sessions with optional associated terminals (commands)
- Examples: `src/renderer/src/store/session-types.ts` (`SessionGroup` interface)
- Pattern: Referenced by ID in `displayOrder`; session sidebar renders from `displayOrder` flattening groups

**PinnedGroup:**
- Purpose: Saved workspace blueprint that can launch a group of sessions/terminals
- Examples: `src/renderer/src/store/session-types.ts` (`PinnedGroup` / `PinnedGroupSession`), persisted via `pinned-store.ts`
- Pattern: `.clave` files on disk are the serialization format; `workspace-store.ts` discovers them

**Domain Manager (main process):**
- Purpose: Encapsulate a single concern, exposing a class instance singleton
- Examples: `ptyManager` (`src/main/pty-manager.ts`), `sshManager` (`src/main/ssh-manager.ts`), `gitManager` (`src/main/git-manager.ts`)
- Pattern: `class Foo { ... }` then `export const fooManager = new Foo()`

## Entry Points

**Main Process:**
- Location: `src/main/index.ts`
- Triggers: Electron `app.whenReady()` — creates BrowserWindow, registers IPC handlers, inits managers
- Responsibilities: Window creation, login-shell PATH preload, location auto-connect

**Renderer:**
- Location: `src/renderer/src/main.tsx` → `src/renderer/src/App.tsx` → `AppShell`
- Triggers: Loaded by BrowserWindow via `index.html`
- Responsibilities: Mount React tree, provide `TooltipProvider`

**Preload:**
- Location: `src/preload/index.ts`
- Triggers: Injected by Electron before renderer loads
- Responsibilities: Expose `window.electronAPI` via `contextBridge.exposeInMainWorld`

## Architectural Constraints

- **Threading:** Single-threaded event loop in main process; node-pty spawns child processes externally. No worker threads.
- **Global state:** Module-level singletons in main process — `ptyManager`, `sshManager`, `gitManager`, `openclawClient`, `locationManager`, `boardManager`, `journalManager`, `preferencesManager`, `usageManager`, `inventoryManager`. All exported from their respective modules. Access only via IPC handlers.
- **Circular imports:** None detected; domain managers do not import from each other. `session-status-manager.ts` is imported by `pty-manager.ts` (one-way dependency).
- **PATH resolution:** Packaged app has minimal PATH. Login shell env must be resolved via `execFileSync('/bin/zsh', ['-lic', 'env -0'])`. Never use `execSync` (goes through `/bin/sh`). Implementation: `src/main/pty-manager.ts` `getLoginShellEnv()`.
- **IPC channel naming:** PTY data channels are `pty:data:{sessionId}`, status channels are `cc-status:update:{sessionId}`, SSH shell data is `ssh:shell-data:{shellId}`. All session-specific channels are dynamically named with the session UUID.

## Anti-Patterns

### Direct `execSync` for PATH resolution

**What happens:** Using `child_process.execSync('echo $PATH')` in the main process to get the user's PATH.
**Why it's wrong:** `execSync` spawns `/bin/sh`, which does not source `.zprofile` or `.zshrc`. In the packaged app this results in a minimal PATH missing `claude`, `npm`, and other user-installed tools.
**Do this instead:** Use `execFileSync('/bin/zsh', ['-lic', 'env -0'])` as done in `src/main/pty-manager.ts` `getLoginShellEnv()`.

### Calling `window.electronAPI` outside the renderer

**What happens:** Accessing `window.electronAPI` from main process or preload code.
**Why it's wrong:** `window.electronAPI` is only defined in the renderer's `window` context after contextBridge injection. It doesn't exist in the main process or Node.js environments.
**Do this instead:** Call domain managers directly in main; use IPC handlers to bridge to renderer.

### Adding IPC channels without preload declaration

**What happens:** Adding `ipcMain.handle('foo:bar')` in a handler file without a matching entry in `src/preload/index.ts`.
**Why it's wrong:** The renderer cannot call the channel because contextBridge only exposes what's declared in preload. TypeScript won't catch the gap since `window.electronAPI` has a concrete type.
**Do this instead:** Always add both the `ipcMain.handle` in `src/main/ipc-handlers/` AND the corresponding typed wrapper in `src/preload/index.ts`.

## Error Handling

**Strategy:** Try/catch at IPC handler boundary; errors propagate as rejected promises to renderer. No global error bus.

**Patterns:**
- Domain managers throw on failure; IPC handlers let the exception propagate to `ipcMain.handle` (Electron serializes it as a renderer-side rejection).
- Renderer hooks use `try/catch` around `window.electronAPI.*` calls with `console.error`.
- `TerminalErrorBoundary` (`src/renderer/src/components/terminal/TerminalErrorBoundary.tsx`) catches xterm render errors.
- FitAddon.fit() is wrapped in try/catch in `use-terminal.ts` to guard against zero-size during animations.

## Cross-Cutting Concerns

**Logging:** `console.log` / `console.error` with bracketed prefixes in main process (e.g., `[claude-session]`, `[session-status]`, `[git]`). No structured logging framework.
**Validation:** None beyond TypeScript types. Input validation is ad hoc at IPC handler boundaries.
**Authentication:** SSH credentials encrypted at rest via Electron `safeStorage` API in `src/main/location-manager.ts`. OpenClaw tokens stored as plain strings in `locations.json`.

---

*Architecture analysis: 2026-05-02*
