# Clave

Mac desktop app for managing multiple Claude Code terminal sessions. Electron + React + TypeScript.

Clave's companion agent plugin (`clave`, exposing `/clave:create-workspace` for generating `.clave` workspace files) lives in its own repo at [`codika-io/clave-plugin`](https://github.com/codika-io/clave-plugin). Install with `npx plugins add codika-io/clave-plugin`. The Electron app reads installed plugins from `~/.claude/plugins/` at runtime and does not depend on the plugin repo being local.

## Commands

- `npm run dev` — start dev (Electron window + hot reload)
- `npm run build` — typecheck + build
- `npm run build:mac` — build + package macOS universal dmg + zip (signed + notarized)
- `npm run typecheck` — typecheck only
- `npm run lint` — eslint
- `npm run release -- --patch|--minor|--major` — non-interactive release (see `.claude/rules/release.md`)

## Architecture

Three-process Electron app:

- **Main** (`src/main/`): Electron window, node-pty, IPC handlers, domain managers. PTY spawns `/bin/zsh -l -c claude` per session. IPC handlers are split into modular files under `ipc-handlers/`.
- **Preload** (`src/preload/`): Typed `window.electronAPI` via contextBridge. All main↔renderer communication goes through IPC.
- **Renderer** (`src/renderer/src/`): React + Zustand + xterm.js + Tailwind v4 + Framer Motion.

## Conventions

- **Icons**: Use Heroicons (`@heroicons/react/24/outline`) for all UI icons. No hand-rolled SVGs for standard icons. Custom SVGs only for file-type icons in `components/files/file-icons.tsx`.
- **Themes**: Three themes (dark, light, coffee). CSS vars on `:root` / `[data-theme="light"]` / `[data-theme="coffee"]` in `main.css`. xterm has separate theme objects updated via `terminal.options.theme`.
- **Stores**: Zustand stores in `src/renderer/src/store/`. `session-store.ts` is the main one (sessions, groups, layout, theme).
- **Design system**: `main.css` defines semantic CSS classes (`sidebar-item`, `btn-primary`, `btn-secondary`, `btn-dialog`, `btn-icon`, `input-field`, `input-compact`, `badge`, etc.) that are the single source of truth for spacing, radius, shadows, and interactive states. All UI components must use these tokens instead of repeating inline Tailwind patterns. Never duplicate styling logic across components. When adding new UI, check `main.css` for an existing class first; if none fits, extend the design system with a new semantic class rather than inlining styles. The goal is visual coherence through a unified system where components inherit from the same parameters.

## Signing and notarization

Builds require Apple code signing. Credentials in `.env` (not committed):
- `CSC_LINK` — base64-encoded .p12 certificate
- `CSC_KEY_PASSWORD` — certificate password
- `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` — for notarization

## Gotchas

- **PATH resolution in packaged app (CRITICAL)**: Packaged Electron apps have a minimal PATH (`/usr/bin:/bin:/usr/sbin:/sbin`). The user's full PATH must be resolved by spawning a login shell. **NEVER use `execSync`** — it goes through `/bin/sh` which expands `$PATH` before zsh starts. Always use `execFileSync('/bin/zsh', ['-lic', 'echo __PATH__$PATH'])` so zsh sources `.zprofile`/`.zshrc` first. This is the root cause of `command not found: claude` in packaged builds.
- **electron-updater targets**: Both `zip` and `dmg` targets are required in `electron-builder.yml` — zip for silent background updates, dmg for fresh installs.
- **Repo must be public** for electron-updater to check GitHub Releases without an auth token.
- **node-pty spawn-helper** needs +x permissions — handled by `postinstall` script.
- **No WebGL**: WebGL addon for xterm was removed (context loss issues) — canvas renderer only.
- **macOS traffic lights**: `trafficLightPosition: { x: 16, y: 16 }` with `hiddenInset` titlebar. Toolbar adds `pl-20` when sidebar is closed to avoid overlap.
- **Terminal fit**: ResizeObserver guards against zero-size during animations; `FitAddon.fit()` wrapped in try/catch.

## Rules

- When using the Playwright MCP server to take screenshots, always delete the screenshot files after you are done using them.
- After implementing UI or renderer changes, always verify them with the **Playwright Electron MCP** (not the regular Playwright MCP). This launches the real Electron app with full `window.electronAPI` support.
- **NEVER use `pkill`, `killall`, or broad process-matching commands** to kill test Electron instances — these will also kill the user's installed Clave app.

### Playwright Electron MCP — Verification workflow

Config: `.playwright-electron.config.json` (gitignored). Launches the built Electron app directly with an isolated `--user-data-dir` to avoid conflicts with the running installed Clave app. The engineering plugin's `.mcp.json` passes `--config .playwright-electron.config.json` so this file is actually loaded by the MCP server.

1. Build: `npx electron-vite build` (compiles to `out/`)
2. Load tools: `ToolSearch` for `+playwright-electron`
3. Launch: `electron_first_window`
4. Inspect: `browser_snapshot`, `browser_click`, `browser_console_messages`
5. Cleanup: `browser_close`, then delete any screenshot files

The regular `playwright` MCP opens `localhost:5173` in Chrome where `window.electronAPI` is undefined — useless for testing Electron features.

<!-- GSD:project-start source:PROJECT.md -->
## Project

**Clave Security Audit**

A thorough security audit of Clave, an open-source Mac desktop app (Electron + React + TypeScript) for managing multiple Claude Code terminal sessions. The goal is to determine whether this app is safe to run — checking for malware patterns, data exfiltration, hidden network activity, privilege abuse, and supply chain risks.

**Core Value:** Produce a clear, evidence-based verdict on whether Clave is safe to install and run, with specific findings for every concern area.

### Constraints

- **Scope**: Source code audit only — no runtime/dynamic analysis
- **Platform**: macOS-targeted Electron app
- **Access**: Full source code available in this directory
<!-- GSD:project-end -->

<!-- GSD:stack-start source:codebase/STACK.md -->
## Technology Stack

## Languages
- TypeScript 5.9.3 - All source code across main, preload, renderer, and packages
- CSS - Styling via Tailwind v4 utility classes plus semantic CSS classes in `src/renderer/src/assets/main.css`
- Bash - Build/release scripts in `scripts/`
## Runtime
- Node.js v25.x (installed runtime on development machine; Electron ships its own Chromium/Node internally)
- Electron 39.5.2 (ships Chromium for renderer, Node.js for main process)
- npm 11.x
- Lockfile: `package-lock.json` present (lockfileVersion: 3)
## Frameworks
- Electron 39.5.2 - Cross-platform desktop app host; three-process architecture (main, preload, renderer)
- React 19.2.4 - Renderer UI framework (`src/renderer/src/`)
- Zustand 5.0.11 - Client-side state management (`src/renderer/src/store/`)
- Tailwind CSS 4.1.18 - Utility-first CSS; v4 plugin API used (no `tailwind.config.*` file — configured via `@tailwindcss/vite` plugin)
- Radix UI primitives (collapsible, context-menu, dialog, dropdown-menu, popover, scroll-area, separator, tooltip) — used as base for `src/renderer/src/components/ui/` wrappers
- shadcn/ui — component generator configured in `components.json` (style: `new-york`, icon library: `heroicons`)
- Heroicons 2.2.0 (`@heroicons/react/24/outline`) — standard icon set
- Framer Motion 12.34.0 — animations across dialogs, panels, sidebars
- xterm.js 6.0.0 (`@xterm/xterm`) — terminal emulator in renderer
- `@xterm/addon-fit` 0.11.0 — ResizeObserver-driven terminal fitting
- node-pty 1.1.0 — native PTY spawning in main process; spawns `/bin/zsh -l -c claude` (or `gemini`) per session
- electron-vite 5.0.0 — Electron-aware Vite wrapper; config at `electron.vite.config.ts`
- Vite 7.3.1 — underlying bundler for renderer
- `@vitejs/plugin-react` 5.1.1 — React fast refresh + JSX transform
- `@tailwindcss/vite` 4.1.18 — Tailwind v4 Vite integration
- electron-builder 26.0.12 — macOS/Windows/Linux packaging; config at `electron-builder.yml`
- TypeScript compiler (tsc) — two tsconfig files: `tsconfig.node.json` (main/preload) and `tsconfig.web.json` (renderer)
- Not detected — no test runner, no test files found
## Key Dependencies
- `node-pty` 1.1.0 — native addon; requires `postinstall` to chmod spawn-helper on macOS; must be `asarUnpack`-aware
- `electron-updater` 6.7.3 — auto-update via GitHub Releases; requires both `dmg` and `zip` targets in `electron-builder.yml`
- `zustand` 5.0.11 — all renderer state lives here; 14 store files in `src/renderer/src/store/`
- `@xterm/xterm` 6.0.0 — terminal rendering; WebGL addon explicitly removed, canvas renderer only
- `simple-git` 3.31.1 — Git operations from main process (`src/main/git-manager.ts`)
- `ssh2` 1.17.0 — SSH tunnel management for remote locations (`src/main/ssh-manager.ts`)
- `ws` 8.19.0 — WebSocket client for OpenClaw remote agent protocol (`src/main/openclaw-client.ts`); also used in `packages/clave-channel/` server
- `fast-glob` 3.3.3 — file system scanning for inventory and history features
- `shiki` 3.22.0 — syntax highlighting in file preview (`src/renderer/src/hooks/use-syntax-highlight.ts`); lazy-loaded via dynamic `import()`
- `react-markdown` 10.1.0 + `remark-gfm` 4.0.1 — Markdown rendering (`src/renderer/src/components/files/MarkdownRenderer.tsx`)
- `framer-motion` 12.34.0 — UI animations
- `class-variance-authority` 0.7.1 + `clsx` 2.1.1 + `tailwind-merge` 3.5.0 — className composition utilities
- `@fontsource/geist-sans` 5.2.5 — Geist Sans font, self-hosted in renderer
## Configuration
- No `.env` file committed; signing credentials injected at build time only
- Build-time env vars (not at runtime):
- Runtime env vars (read from user's login shell environment):
- `electron.vite.config.ts` — vite build config; path alias `@renderer` → `src/renderer/src`
- `electron-builder.yml` — packaging config; `appId: com.clave.app`; publish provider: GitHub (`codika-io/clave`)
- `tsconfig.node.json` — main + preload + shared TypeScript config
- `tsconfig.web.json` — renderer TypeScript config; `jsx: react-jsx`; `paths: @renderer/*`
- `localStorage` — theme, app icon, git view mode, pinned groups, user profile, feature flags (ai assistant, ai summaries, work tracker)
- Electron `app.getPath('userData')` — JSON files for preferences, locations, templates, board data, journal, session status; encrypted credentials via `electron.safeStorage`
## Platform Requirements
- macOS (primary); Windows and Linux supported with platform-specific shell handling
- Node.js 25.x + npm 11.x
- Xcode command-line tools (for node-pty native build)
- macOS: universal (x64 + arm64) DMG + ZIP; requires Apple Developer signing + notarization
- Windows: NSIS installer (x64)
- Linux: AppImage + snap + deb
- Auto-updates served from GitHub Releases (`codika-io/clave` repo must be public)
<!-- GSD:stack-end -->

<!-- GSD:conventions-start source:CONVENTIONS.md -->
## Conventions

## Naming Patterns
- React components: PascalCase `.tsx` — `SessionItem.tsx`, `AppShell.tsx`, `ConfirmDialog.tsx`
- Hooks: kebab-case with `use-` prefix `.ts` — `use-terminal.ts`, `use-git-status.ts`
- Stores: kebab-case with `-store` suffix `.ts` — `session-store.ts`, `agent-store.ts`
- Main process managers: kebab-case with `-manager` suffix `.ts` — `git-manager.ts`, `pty-manager.ts`
- IPC handlers: kebab-case with `-handlers` suffix `.ts` — `pty-handlers.ts`, `git-handlers.ts`
- Shared types files: kebab-case with `-types` suffix `.ts` — `session-types.ts`, `remote-types.ts`
- Constants: `constants.ts`
- Utility helpers: `utils.ts`, `shell.ts`, `navigation.ts`
- camelCase for all functions — `createWindow`, `registerGitHandlers`, `getLoginShellEnv`
- React components: PascalCase named exports — `export function SessionItem(...)`, `export function AppShell()`
- Hook functions: camelCase with `use` prefix — `useTerminal`, `useGitStatus`
- Zustand store factories: exported as `useXxxStore` — `useSessionStore`, `useAgentStore`
- Manager singletons: exported as camelCase instance — `const gitManager = new GitManager()`
- IPC handler registrations: `registerXxxHandlers()` pattern
- camelCase for local variables and object properties
- SCREAMING_SNAKE_CASE for module-level constants — `DEFAULT_TERMINAL_COLS`, `MAX_FILES`, `POLL_INTERVAL`
- `_event` prefix for unused IPC event parameters
- Interfaces use `interface` keyword with PascalCase — `interface SessionItemProps`, `interface GitStatusResult`
- Component props interfaces named `ComponentNameProps` — `SessionItemProps`, `ConfirmDialogProps`
- Type unions/aliases use `type` keyword — `type Theme = 'dark' | 'light' | 'coffee'`
- Generic state interfaces are not exported but live in the same file as the store — `interface AgentState`
- Exported interfaces prefixed with domain — `GitFileStatus`, `GitStatusResult`, `PtySpawnOptions`
## Code Style
- `singleQuote: true` — single quotes everywhere
- `semi: false` — no semicolons
- `printWidth: 100` — 100 character line limit
- `trailingComma: none` — no trailing commas
- `indent_style: space`, `indent_size: 2` — 2-space indentation
- `end_of_line: lf`
- `insert_final_newline: true`
- `@electron-toolkit/eslint-config-ts` — TypeScript recommended rules
- `eslint-plugin-react` + `eslint-plugin-react-hooks` + `eslint-plugin-react-refresh`
- Prettier integration via `@electron-toolkit/eslint-config-prettier`
- Ignores: `**/node_modules`, `**/dist`, `**/out`
## Import Organization
- `@renderer/*` → `src/renderer/src/*` (defined in `tsconfig.web.json`)
- In practice, components more commonly use relative paths (`../../store/`, `../../../shared/`)
- Main process and preload use relative imports only
## Error Handling
- `try/catch` wrapping `await window.electronAPI.*` calls in event handlers
- Errors logged to `console.error` with descriptive label: `console.error('Failed to create session:', err)`
- Silent swallows used for cleanup/teardown operations: `killSession(id).catch(() => {})`, `catch { /* ok */ }`
- Discriminated error state in hooks: `const [error, setError] = useState<string | null>(null)` with `err instanceof Error ? err.message : 'fallback string'`
- Handlers registered via `ipcMain.handle` — Electron propagates thrown errors back to the renderer as rejected promises
- No top-level try/catch in handler registration; managers handle their own errors internally
- Managers log with tagged console prefixes: `console.warn('[git] ...')`, `console.error('[session-status] ...')`
- `TerminalErrorBoundary` class component at `src/renderer/src/components/terminal/TerminalErrorBoundary.tsx` wraps terminal panels
- Logs to `console.error` in `componentDidCatch`, renders fallback UI on error
- `catch { /* ok */ }` — deliberate swallow at `src/renderer/src/components/settings/LocationsTab.tsx`
- `catch { /* OpenClaw not available — SSH still works */ }` — explains the intent
## Logging
- Tagged log messages using bracket prefix: `console.log('[title-gen] ...')`, `console.warn('[git] ...')`, `console.error('[session-status] ...')`
- `console.log` for informational flow, `console.warn` for recoverable failures, `console.error` for unexpected errors
- `console.error('Failed to X:', err)` for catch blocks in event handlers
- Inline `.catch(console.error)` for promise chains where the error is already obvious from context
## Comments
- Non-obvious behaviors, platform-specific workarounds, and performance guards require inline `//` comments
- Multi-line `/* */` block comments for section dividers in CSS (e.g., `/* ── Sidebar items ── */`)
- JSDoc `/** */` used selectively on exported functions, helper utilities, and React component prop interfaces when the purpose isn't obvious from the name
## Function Design
## Module Design
- Named exports preferred for all components, hooks, stores, utilities
- Default export only for `App.tsx` (entry point) and `ColorPicker.tsx` (shadcn pattern)
- Manager singletons exported as named `const`: `export const gitManager = new GitManager()`
## Design System Usage
- `sidebar-item` — sidebar navigation tabs
- `btn-primary`, `btn-secondary`, `btn-dialog`, `btn-icon`, `btn-icon-xs`, `btn-icon-sm`, `btn-icon-md` — buttons
- `input-field`, `input-compact` — form inputs
- `badge` — small labels/chips
- `floating-card` — floating panel containers
## Zustand Store Pattern
<!-- GSD:conventions-end -->

<!-- GSD:architecture-start source:ARCHITECTURE.md -->
## Architecture

## System Overview
```text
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
- All main↔renderer communication goes through the typed `window.electronAPI` surface defined in `src/preload/index.ts`. Direct `ipcRenderer` usage outside preload is forbidden by the contextBridge sandbox.
- Main process domain logic is organized as singletons (`ptyManager`, `sshManager`, `gitManager`, etc.) consumed by thin IPC handler modules in `src/main/ipc-handlers/`.
- Renderer state is entirely in Zustand stores (`src/renderer/src/store/`). Components read store slices via selectors; hooks encapsulate IPC calls and side effects.
- PTY sessions each get a unique UUID; data flows from node-pty → `win.webContents.send('pty:data:{id}')` → xterm.js in renderer via `useTerminal` hook.
## Layers
- Purpose: Business logic, file I/O, process management, external connections
- Location: `src/main/`
- Contains: Class singletons exported as module-level constants, init functions
- Depends on: Node.js built-ins, electron APIs, npm packages (node-pty, ssh2, ws, simple-git)
- Used by: IPC handlers only
- Purpose: Translate `ipcMain.handle`/`ipcMain.on` calls into domain manager calls
- Location: `src/main/ipc-handlers/`
- Contains: One file per domain (`pty-handlers.ts`, `git-handlers.ts`, etc.)
- Depends on: Domain managers in `src/main/`
- Used by: Registered once at startup in `src/main/ipc-handlers/index.ts`
- Purpose: Define the typed contract between renderer and main; expose via contextBridge
- Location: `src/preload/index.ts`
- Contains: `electronAPI` object with all `ipcRenderer.invoke` / `ipcRenderer.send` wrappers
- Depends on: Electron contextBridge, ipcRenderer
- Used by: Renderer `window.electronAPI.*` calls
- Purpose: All client-side state; persisted subset to localStorage
- Location: `src/renderer/src/store/`
- Contains: `session-store.ts` (primary), `pinned-store.ts`, `workspace-store.ts`, `board-store.ts`, `agent-store.ts`, `history-store.ts`, `inventory-store.ts`, `location-store.ts`, `template-store.ts`, `updater-store.ts`, `user-store.ts`, `work-tracker-store.ts`, `assistant-store.ts`
- Depends on: Zustand, `window.electronAPI` (inside actions)
- Used by: React components via selectors
- Purpose: Encapsulate IPC side effects, xterm lifecycle, git polling
- Location: `src/renderer/src/hooks/`
- Contains: `use-terminal.ts`, `use-git-status.ts`, `use-file-tree.ts`, `use-agent-chat.ts`, etc.
- Depends on: Zustand stores, `window.electronAPI`
- Used by: Components
- Purpose: UI rendering
- Location: `src/renderer/src/components/`
- Contains: Feature directories (`layout/`, `terminal/`, `git/`, `files/`, `session/`, `agents/`, `settings/`, `board/`, `usage/`, `history/`, `assistant/`, `work-tracker/`, `inspector/`, `help/`, `ui/`)
- Depends on: Zustand stores, hooks, `lib/utils.ts`, design tokens from `main.css`
- Purpose: Type definitions shared between main and renderer (avoids IPC type drift)
- Location: `src/shared/`
- Contains: `remote-types.ts` (Location, Agent, SSH types), `inventory-types.ts`, `journal-types.ts`
## Data Flow
### PTY Session Lifecycle
### Claude Status Updates (statusLine hook)
### Remote Agent Connection
### File Preview / Diff Flow
- All session/UI state in `useSessionStore` (Zustand, in-memory, `src/renderer/src/store/session-store.ts`)
- Theme and app icon persisted to `localStorage` keys (`clave-theme`, `clave-app-icon`)
- Pinned workspace groups persisted to `localStorage` (`clave-pinned-groups`)
- Backend state (locations, board, journal, preferences) persisted to Electron `userData` directory as JSON files
## Key Abstractions
- Purpose: Represents any terminal pane — local PTY, remote SSH shell, remote Claude, or OpenClaw agent
- Examples: `src/renderer/src/store/session-types.ts` (`Session` interface)
- Pattern: Discriminated by `sessionType: 'local' | 'remote-terminal' | 'remote-claude' | 'agent'`
- Purpose: Named container for multiple sessions with optional associated terminals (commands)
- Examples: `src/renderer/src/store/session-types.ts` (`SessionGroup` interface)
- Pattern: Referenced by ID in `displayOrder`; session sidebar renders from `displayOrder` flattening groups
- Purpose: Saved workspace blueprint that can launch a group of sessions/terminals
- Examples: `src/renderer/src/store/session-types.ts` (`PinnedGroup` / `PinnedGroupSession`), persisted via `pinned-store.ts`
- Pattern: `.clave` files on disk are the serialization format; `workspace-store.ts` discovers them
- Purpose: Encapsulate a single concern, exposing a class instance singleton
- Examples: `ptyManager` (`src/main/pty-manager.ts`), `sshManager` (`src/main/ssh-manager.ts`), `gitManager` (`src/main/git-manager.ts`)
- Pattern: `class Foo { ... }` then `export const fooManager = new Foo()`
## Entry Points
- Location: `src/main/index.ts`
- Triggers: Electron `app.whenReady()` — creates BrowserWindow, registers IPC handlers, inits managers
- Responsibilities: Window creation, login-shell PATH preload, location auto-connect
- Location: `src/renderer/src/main.tsx` → `src/renderer/src/App.tsx` → `AppShell`
- Triggers: Loaded by BrowserWindow via `index.html`
- Responsibilities: Mount React tree, provide `TooltipProvider`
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
### Calling `window.electronAPI` outside the renderer
### Adding IPC channels without preload declaration
## Error Handling
- Domain managers throw on failure; IPC handlers let the exception propagate to `ipcMain.handle` (Electron serializes it as a renderer-side rejection).
- Renderer hooks use `try/catch` around `window.electronAPI.*` calls with `console.error`.
- `TerminalErrorBoundary` (`src/renderer/src/components/terminal/TerminalErrorBoundary.tsx`) catches xterm render errors.
- FitAddon.fit() is wrapped in try/catch in `use-terminal.ts` to guard against zero-size during animations.
## Cross-Cutting Concerns
<!-- GSD:architecture-end -->

<!-- GSD:skills-start source:skills/ -->
## Project Skills

No project skills found. Add skills to any of: `.claude/skills/`, `.agents/skills/`, `.cursor/skills/`, `.github/skills/`, or `.codex/skills/` with a `SKILL.md` index file.
<!-- GSD:skills-end -->

<!-- GSD:workflow-start source:GSD defaults -->
## GSD Workflow Enforcement

Before using Edit, Write, or other file-changing tools, start work through a GSD command so planning artifacts and execution context stay in sync.

Use these entry points:
- `/gsd-quick` for small fixes, doc updates, and ad-hoc tasks
- `/gsd-debug` for investigation and bug fixing
- `/gsd-execute-phase` for planned phase work

Do not make direct repo edits outside a GSD workflow unless the user explicitly asks to bypass it.
<!-- GSD:workflow-end -->

<!-- GSD:profile-start -->
## Developer Profile

> Profile not yet configured. Run `/gsd-profile-user` to generate your developer profile.
> This section is managed by `generate-claude-profile` -- do not edit manually.
<!-- GSD:profile-end -->
