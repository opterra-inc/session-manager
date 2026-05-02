# Codebase Structure

**Analysis Date:** 2026-05-02

## Directory Layout

```
clave-main/
├── src/
│   ├── main/                        # Electron main process
│   │   ├── index.ts                 # App entry: window creation, startup
│   │   ├── ipc-handlers/            # IPC handler modules (one per domain)
│   │   │   ├── index.ts             # Registers all handlers
│   │   │   ├── pty-handlers.ts
│   │   │   ├── git-handlers.ts
│   │   │   ├── fs-handlers.ts
│   │   │   ├── ssh-handlers.ts
│   │   │   ├── agent-handlers.ts
│   │   │   ├── clave-file-handlers.ts
│   │   │   ├── board-handlers.ts
│   │   │   ├── journal-handlers.ts
│   │   │   ├── claude-history-handlers.ts
│   │   │   ├── inventory-handlers.ts
│   │   │   ├── location-handlers.ts
│   │   │   ├── session-export-handlers.ts
│   │   │   ├── shell-handlers.ts
│   │   │   ├── template-handlers.ts
│   │   │   ├── updater-handlers.ts
│   │   │   └── usage-handlers.ts
│   │   ├── inventory/               # Claude config scanner subsystem
│   │   │   ├── inventory-manager.ts # Orchestrates all scanners + cache
│   │   │   ├── content-cache.ts     # TTL content cache for scanner results
│   │   │   ├── token-estimator.ts   # Rough token count estimator
│   │   │   ├── scan-utils.ts        # Shared scanner utilities
│   │   │   └── scanners/            # One file per config type scanned
│   │   │       ├── claude-md.ts
│   │   │       ├── skills.ts
│   │   │       ├── plugins.ts
│   │   │       ├── mcp.ts
│   │   │       ├── hooks.ts
│   │   │       ├── memory.ts
│   │   │       ├── commands.ts
│   │   │       └── agents.ts
│   │   ├── pty-manager.ts           # node-pty lifecycle + login shell env
│   │   ├── ssh-manager.ts           # SSH connections + SFTP
│   │   ├── git-manager.ts           # All git operations (simple-git)
│   │   ├── location-manager.ts      # Persist locations + encrypted creds
│   │   ├── openclaw-client.ts       # WebSocket client for remote agents
│   │   ├── session-status-manager.ts# Watch CC statusLine hook files
│   │   ├── board-manager.ts         # Task queue persistence
│   │   ├── journal-manager.ts       # Daily journal persistence
│   │   ├── usage-manager.ts         # Claude usage JSONL parser
│   │   ├── preferences-manager.ts   # App preferences (appIcon)
│   │   ├── file-manager.ts          # Local FS operations
│   │   ├── template-manager.ts      # Session templates
│   │   ├── claude-history.ts        # Read ~/.claude/projects history
│   │   ├── notification-manager.ts  # macOS notifications
│   │   ├── title-generator.ts       # Auto-generate session titles from output
│   │   ├── session-summarizer.ts    # Summarize session for journal
│   │   ├── auto-updater.ts          # electron-updater
│   │   ├── window-utils.ts          # getMainWindow() helper
│   │   └── constants.ts             # Shared constants (ignored dirs, limits)
│   ├── preload/
│   │   ├── index.ts                 # contextBridge: window.electronAPI definition
│   │   └── index.d.ts               # Type declarations (ClaudeSessionStatus, etc.)
│   ├── renderer/
│   │   └── src/
│   │       ├── main.tsx             # React entry: ReactDOM.createRoot
│   │       ├── App.tsx              # Root component: TooltipProvider + AppShell
│   │       ├── env.d.ts             # Vite env type declarations
│   │       ├── store/               # Zustand stores
│   │       │   ├── session-store.ts     # Primary: sessions, groups, layout, theme
│   │       │   ├── session-types.ts     # All session/group/tab type definitions
│   │       │   ├── pinned-store.ts      # Pinned workspace groups (localStorage)
│   │       │   ├── workspace-store.ts   # .clave workspace file management
│   │       │   ├── agent-store.ts       # OpenClaw agent state
│   │       │   ├── assistant-store.ts   # AI assistant/journal store
│   │       │   ├── board-store.ts       # Task board store
│   │       │   ├── history-store.ts     # Claude history browser store
│   │       │   ├── inventory-store.ts   # Claude config inventory store
│   │       │   ├── location-store.ts    # Location list store
│   │       │   ├── pinned-store.ts      # Pinned groups store
│   │       │   ├── template-store.ts    # Session template store
│   │       │   ├── updater-store.ts     # App update state
│   │       │   ├── user-store.ts        # User profile (username, avatar)
│   │       │   └── work-tracker-store.ts# Usage/work tracking store
│   │       ├── hooks/               # Custom React hooks
│   │       │   ├── use-terminal.ts      # xterm.js mount + IPC data listeners
│   │       │   ├── use-git-status.ts    # Poll git status for focused session
│   │       │   ├── use-git-journey.ts   # Git journey (commit history with diff)
│   │       │   ├── use-file-tree.ts     # Local file tree with fs:watch
│   │       │   ├── use-remote-file-tree.ts # SFTP remote file tree
│   │       │   ├── use-remote-terminal.ts  # SSH shell terminal hook
│   │       │   ├── use-agent-chat.ts    # OpenClaw agent chat message hook
│   │       │   ├── use-board-persistence.ts # Board ↔ IPC sync
│   │       │   ├── use-journal-persistence.ts # Journal ↔ IPC sync
│   │       │   ├── use-journal-session-sync.ts # Sync journal with session events
│   │       │   ├── use-launch-template.ts # Launch sessions from template
│   │       │   ├── use-diff.ts          # Fetch and parse git diffs
│   │       │   ├── use-file-search.ts   # File palette search
│   │       │   ├── use-inline-edit.ts   # Inline file edit via IPC
│   │       │   ├── use-multi-repo-status.ts # Git status across multiple repos
│   │       │   ├── use-sidebar-dnd.ts   # Sidebar drag-and-drop (dnd-kit)
│   │       │   ├── use-syntax-highlight.ts # Code syntax highlighting
│   │       │   └── use-toolbar-terminal.ts # Toolbar quick-action terminal
│   │       ├── components/
│   │       │   ├── layout/              # App shell and structural layout
│   │       │   │   ├── AppShell.tsx         # Root layout: sidebar+toolbar+grid
│   │       │   │   ├── Sidebar.tsx          # Left sidebar (session list)
│   │       │   │   ├── SidebarFooter.tsx
│   │       │   │   ├── SidebarItem.tsx
│   │       │   │   ├── SidebarSections.tsx
│   │       │   │   ├── SidebarToggles.tsx
│   │       │   │   ├── TerminalGrid.tsx     # Multi-terminal grid layout
│   │       │   │   ├── NewSessionDropdown.tsx
│   │       │   │   ├── TitleBar.tsx
│   │       │   │   └── ToolbarTerminalPopover.tsx
│   │       │   ├── terminal/            # Terminal display
│   │       │   │   ├── TerminalPanel.tsx    # Local PTY xterm panel
│   │       │   │   ├── RemoteTerminalPanel.tsx # SSH shell xterm panel
│   │       │   │   ├── TerminalHeader.tsx
│   │       │   │   └── TerminalErrorBoundary.tsx
│   │       │   ├── session/             # Session list items in sidebar
│   │       │   │   ├── SessionItem.tsx
│   │       │   │   ├── SessionGroupItem.tsx
│   │       │   │   ├── SessionPills.tsx
│   │       │   │   ├── FileTabItem.tsx
│   │       │   │   ├── SidebarTabItem.tsx
│   │       │   │   ├── PinnedGroupsGrid.tsx
│   │       │   │   └── NewSessionButton.tsx
│   │       │   ├── git/                 # Git panel (right sidebar)
│   │       │   │   ├── SidePanel.tsx        # Container (files/git/help tabs)
│   │       │   │   ├── GitStatusPanel.tsx   # Staged/unstaged changes list
│   │       │   │   ├── GitDiffPreview.tsx   # Diff viewer overlay
│   │       │   │   ├── GitJourneyPanel.tsx  # Commit history explorer
│   │       │   │   ├── GitLogView.tsx
│   │       │   │   ├── GitCommitBar.tsx
│   │       │   │   ├── GitFileRows.tsx
│   │       │   │   ├── GitPanelControls.tsx
│   │       │   │   └── DiffLinesView.tsx
│   │       │   ├── files/               # File palette, tree, viewer
│   │       │   │   ├── FilePalette.tsx
│   │       │   │   ├── FileTree.tsx
│   │       │   │   ├── FilePreview.tsx
│   │       │   │   ├── FileViewer.tsx
│   │       │   │   ├── DiffViewer.tsx
│   │       │   │   └── file-icons.tsx       # Custom SVG file-type icons
│   │       │   ├── agents/              # OpenClaw agent chat
│   │       │   │   └── AgentChatPanel.tsx
│   │       │   ├── assistant/           # AI journal/assistant panel
│   │       │   │   ├── AssistantPanel.tsx
│   │       │   │   ├── DayStatCards.tsx
│   │       │   │   ├── DayTimeline.tsx
│   │       │   │   ├── EntryCard.tsx
│   │       │   │   └── WeekStrip.tsx
│   │       │   ├── board/               # Task queue
│   │       │   │   └── TaskQueue.tsx
│   │       │   ├── history/             # Claude history browser
│   │       │   │   └── HistoryPanel.tsx
│   │       │   ├── settings/            # Settings panel
│   │       │   │   └── SettingsPanel.tsx
│   │       │   ├── usage/               # Token/cost usage panel
│   │       │   │   └── UsagePanel.tsx
│   │       │   ├── work-tracker/        # Work tracking + weekly chart
│   │       │   │   ├── WorkTracker.tsx
│   │       │   │   └── WeeklyChart.tsx
│   │       │   ├── inspector/           # Inventory / Claude config inspector
│   │       │   │   ├── InspectorPopover.tsx
│   │       │   │   ├── InventoryButton.tsx
│   │       │   │   └── InventoryRow.tsx
│   │       │   ├── help/                # Help content
│   │       │   └── ui/                  # Reusable UI primitives
│   │       │       ├── dialog.tsx           # Radix dialog wrapper
│   │       │       ├── tooltip.tsx          # Radix tooltip wrapper
│   │       │       ├── popover.tsx          # Radix popover wrapper
│   │       │       ├── dropdown-menu.tsx    # Radix dropdown wrapper
│   │       │       ├── collapsible.tsx
│   │       │       ├── scroll-area.tsx
│   │       │       ├── separator.tsx
│   │       │       ├── context-menu.tsx
│   │       │       ├── ContextMenu.tsx
│   │       │       ├── ColorPicker.tsx
│   │       │       ├── ConfirmDialog.tsx
│   │       │       ├── EmptyState.tsx
│   │       │       ├── ThemeToggle.tsx
│   │       │       ├── UpdateOverlay.tsx
│   │       │       ├── UserIconDisplay.tsx
│   │       │       ├── CategorySection.tsx
│   │       │       ├── ExportClaveDialog.tsx
│   │       │       ├── GroupCommandDialog.tsx
│   │       │       └── RemoteDirectoryPicker.tsx
│   │       ├── lib/                 # Renderer utilities
│   │       │   ├── utils.ts             # cn(), fileUrl(), shortenPath(), safePort()
│   │       │   ├── navigation.ts        # Router/view navigation helpers
│   │       │   ├── shell.ts             # Shell escape utilities
│   │       │   ├── terminal-theme.ts    # xterm theme objects per app theme
│   │       │   ├── diff-utils.ts        # Diff parsing utilities
│   │       │   ├── git-file-tree.ts     # Git status → file tree adapter
│   │       │   ├── history-utils.ts     # Claude history parsing helpers
│   │       │   ├── journal-utils.ts     # Journal entry helpers
│   │       │   └── tree-utils.ts        # Generic tree data utilities
│   │       └── assets/              # Static assets (images, fonts)
│   └── shared/                      # Types shared between main and renderer
│       ├── inventory-types.ts       # InventoryReport, InventoryEntry
│       ├── journal-types.ts         # JournalEntry, JournalDay
│       └── remote-types.ts          # Location, Agent, SSH, ChatMessage
├── packages/
│   └── clave-channel/               # npm package: OpenClaw WebSocket server
│       ├── src/
│       │   ├── index.ts             # Package exports
│       │   ├── server.ts            # ClaveChannelServer class
│       │   ├── protocol.ts          # Message types (AgentInfo, ChatMessagePayload)
│       │   └── install.ts           # Install helper
│       └── bin/                     # CLI entry
├── resources/                       # App icons (bundled via electron-builder)
├── assets/                          # Build-time static assets
├── build/                           # macOS AppIcon.icon bundle
├── scripts/                         # Build/release scripts
├── .clave/
│   └── workspaces/
│       └── default.clave            # Default workspace definition
├── .planning/
│   └── codebase/                    # GSD codebase map documents
├── electron.vite.config.ts          # Vite config for main/preload/renderer
├── electron-builder.yml             # macOS packaging config
├── tsconfig.json                    # Root TS config
├── tsconfig.node.json               # Node/main process TS config
├── tsconfig.web.json                # Renderer TS config
├── package.json                     # Scripts, deps, workspace root
└── components.json                  # shadcn/ui component config
```

## Directory Purposes

**`src/main/`:**
- Purpose: Electron main process — all Node.js code, OS integration, file I/O
- Contains: Domain manager classes (singletons), IPC handler registrations, lifecycle hooks
- Key files: `index.ts` (entry), `pty-manager.ts`, `git-manager.ts`, `ssh-manager.ts`

**`src/main/ipc-handlers/`:**
- Purpose: Thin IPC routing layer — one file per domain area
- Contains: `registerXxxHandlers()` functions called once at startup
- Key files: `index.ts` (aggregates all), `pty-handlers.ts`, `git-handlers.ts`

**`src/main/inventory/`:**
- Purpose: Scan a project's Claude config (skills, plugins, MCP, hooks, memory, commands) and report token estimates
- Contains: `InventoryManager` orchestrator, per-category scanner modules, TTL cache
- Key files: `inventory-manager.ts`, `scanners/`

**`src/preload/`:**
- Purpose: Define and expose the complete `window.electronAPI` surface
- Contains: Single `index.ts` with all IPC wrapper functions, `index.d.ts` for supplemental types
- Key files: `index.ts` (single source of truth for main↔renderer API contract)

**`src/renderer/src/store/`:**
- Purpose: All renderer-side state management via Zustand
- Contains: One store per domain; `session-store.ts` is the primary store
- Key files: `session-store.ts`, `session-types.ts` (type definitions), `pinned-store.ts`

**`src/renderer/src/hooks/`:**
- Purpose: Custom hooks that encapsulate IPC calls, xterm lifecycle, and polling
- Contains: Named `use-*.ts`; each hook owns one concern
- Key files: `use-terminal.ts`, `use-git-status.ts`, `use-file-tree.ts`

**`src/renderer/src/components/layout/`:**
- Purpose: App shell structure — sidebars, toolbar, terminal grid
- Contains: Top-level layout components consumed by `App.tsx`
- Key files: `AppShell.tsx` (root), `Sidebar.tsx`, `TerminalGrid.tsx`

**`src/renderer/src/components/ui/`:**
- Purpose: Design system primitives — Radix wrappers and custom widgets
- Contains: Thin wrappers around Radix UI + custom composites
- Key files: `dialog.tsx`, `tooltip.tsx`, `popover.tsx`, `dropdown-menu.tsx`

**`src/renderer/src/lib/`:**
- Purpose: Pure utility functions (no React, no IPC)
- Contains: `utils.ts`, `shell.ts`, `terminal-theme.ts`, diff/tree helpers
- Key files: `utils.ts` (exports `cn`, `shortenPath`, `safePort`), `terminal-theme.ts`

**`src/shared/`:**
- Purpose: Type definitions that must be consistent between main and renderer
- Contains: Interfaces for locations, agents, inventory, journal
- Key files: `remote-types.ts` (Location, Agent, SSH), `inventory-types.ts`

**`packages/clave-channel/`:**
- Purpose: Standalone npm package for hosting an OpenClaw-compatible WebSocket server on remote machines
- Contains: `ClaveChannelServer` class, protocol types, install helper
- Generated: No — hand-written
- Published: Yes (independent npm package)

## Naming Conventions

**Files:**
- React components: `PascalCase.tsx` (e.g., `TerminalPanel.tsx`, `AppShell.tsx`)
- Hooks: `use-kebab-case.ts` (e.g., `use-terminal.ts`, `use-git-status.ts`)
- Stores: `kebab-case-store.ts` (e.g., `session-store.ts`, `pinned-store.ts`)
- Main domain managers: `kebab-case-manager.ts` (e.g., `pty-manager.ts`, `git-manager.ts`)
- IPC handlers: `kebab-case-handlers.ts` (e.g., `pty-handlers.ts`, `git-handlers.ts`)
- Utilities/lib: `kebab-case.ts` (e.g., `utils.ts`, `terminal-theme.ts`)
- Shared types: `kebab-case-types.ts` (e.g., `remote-types.ts`, `inventory-types.ts`)

**Directories:**
- Feature areas in components: `kebab-case/` matching the domain (e.g., `git/`, `files/`, `work-tracker/`)
- Store files are flat in `store/` — no subdirectories

**IPC Channel Names:**
- Pattern: `domain:action` (e.g., `pty:spawn`, `git:status`, `ssh:connect`, `clave:read-file`)
- Push channels use `domain:event:id` (e.g., `pty:data:{sessionId}`, `cc-status:update:{sessionId}`)

## Where to Add New Code

**New IPC feature (main ↔ renderer):**
1. Add domain manager or extend existing one: `src/main/{domain}-manager.ts`
2. Add `ipcMain.handle` in a handler file: `src/main/ipc-handlers/{domain}-handlers.ts`
3. Register handler in: `src/main/ipc-handlers/index.ts`
4. Add typed wrapper in: `src/preload/index.ts` (inside `electronAPI` object)
5. Call from renderer via: `window.electronAPI.yourMethod()`

**New React component:**
- Feature component: `src/renderer/src/components/{feature-area}/ComponentName.tsx`
- Design primitive: `src/renderer/src/components/ui/ComponentName.tsx`
- Use existing semantic CSS classes from `main.css` first; extend only if needed

**New Zustand store:**
- File: `src/renderer/src/store/{domain}-store.ts`
- Types: Add to `src/renderer/src/store/session-types.ts` if session-related, else inline

**New custom hook:**
- File: `src/renderer/src/hooks/use-{concern}.ts`
- Scope: One concern per hook; encapsulate IPC calls and side effects

**New inventory scanner (Claude config type):**
- File: `src/main/inventory/scanners/{type}.ts` — export `async function scan{Type}(cwd: string): Promise<InventoryEntry[]>`
- Register in: `src/main/inventory/inventory-manager.ts` `Promise.allSettled([...])` array

**New shared type:**
- Add to `src/shared/remote-types.ts` (for remote/location/agent types) or create `src/shared/{domain}-types.ts`
- Import in both main and renderer as needed

**New view panel (top-level navigation):**
1. Add value to `ActiveView` union in `src/renderer/src/store/session-types.ts`
2. Add component in `src/renderer/src/components/{feature}/`
3. Add hidden/shown `<div>` in `AppShell.tsx` main content area
4. Add navigation entry in sidebar/settings

## Special Directories

**`.clave/workspaces/`:**
- Purpose: Default workspace definition files consumed by the app at runtime
- Generated: No — committed workspace definitions
- Committed: Yes

**`.planning/codebase/`:**
- Purpose: GSD codebase map documents for agent planning
- Generated: Yes — by `/gsd-map-codebase`
- Committed: Yes (if project uses GSD)

**`resources/`:**
- Purpose: App icons bundled by electron-builder; also contains `clave-statusline-hook.sh` (unpackaged via `asarUnpack`)
- Generated: No
- Committed: Yes

**`build/`:**
- Purpose: macOS AppIcon.icon bundle for electron-builder
- Generated: No
- Committed: Yes

**`out/` (not committed):**
- Purpose: electron-vite build output consumed by electron-builder
- Generated: Yes — by `npx electron-vite build`
- Committed: No

---

*Structure analysis: 2026-05-02*
