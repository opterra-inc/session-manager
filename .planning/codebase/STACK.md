# Technology Stack

**Analysis Date:** 2026-05-02

## Languages

**Primary:**
- TypeScript 5.9.3 - All source code across main, preload, renderer, and packages
- CSS - Styling via Tailwind v4 utility classes plus semantic CSS classes in `src/renderer/src/assets/main.css`

**Secondary:**
- Bash - Build/release scripts in `scripts/`

## Runtime

**Environment:**
- Node.js v25.x (installed runtime on development machine; Electron ships its own Chromium/Node internally)
- Electron 39.5.2 (ships Chromium for renderer, Node.js for main process)

**Package Manager:**
- npm 11.x
- Lockfile: `package-lock.json` present (lockfileVersion: 3)

## Frameworks

**Core:**
- Electron 39.5.2 - Cross-platform desktop app host; three-process architecture (main, preload, renderer)
- React 19.2.4 - Renderer UI framework (`src/renderer/src/`)
- Zustand 5.0.11 - Client-side state management (`src/renderer/src/store/`)
- Tailwind CSS 4.1.18 - Utility-first CSS; v4 plugin API used (no `tailwind.config.*` file — configured via `@tailwindcss/vite` plugin)

**UI Component Libraries:**
- Radix UI primitives (collapsible, context-menu, dialog, dropdown-menu, popover, scroll-area, separator, tooltip) — used as base for `src/renderer/src/components/ui/` wrappers
- shadcn/ui — component generator configured in `components.json` (style: `new-york`, icon library: `heroicons`)
- Heroicons 2.2.0 (`@heroicons/react/24/outline`) — standard icon set
- Framer Motion 12.34.0 — animations across dialogs, panels, sidebars

**Terminal:**
- xterm.js 6.0.0 (`@xterm/xterm`) — terminal emulator in renderer
- `@xterm/addon-fit` 0.11.0 — ResizeObserver-driven terminal fitting
- node-pty 1.1.0 — native PTY spawning in main process; spawns `/bin/zsh -l -c claude` (or `gemini`) per session

**Build/Dev:**
- electron-vite 5.0.0 — Electron-aware Vite wrapper; config at `electron.vite.config.ts`
- Vite 7.3.1 — underlying bundler for renderer
- `@vitejs/plugin-react` 5.1.1 — React fast refresh + JSX transform
- `@tailwindcss/vite` 4.1.18 — Tailwind v4 Vite integration
- electron-builder 26.0.12 — macOS/Windows/Linux packaging; config at `electron-builder.yml`
- TypeScript compiler (tsc) — two tsconfig files: `tsconfig.node.json` (main/preload) and `tsconfig.web.json` (renderer)

**Testing:**
- Not detected — no test runner, no test files found

## Key Dependencies

**Critical:**
- `node-pty` 1.1.0 — native addon; requires `postinstall` to chmod spawn-helper on macOS; must be `asarUnpack`-aware
- `electron-updater` 6.7.3 — auto-update via GitHub Releases; requires both `dmg` and `zip` targets in `electron-builder.yml`
- `zustand` 5.0.11 — all renderer state lives here; 14 store files in `src/renderer/src/store/`
- `@xterm/xterm` 6.0.0 — terminal rendering; WebGL addon explicitly removed, canvas renderer only

**Infrastructure:**
- `simple-git` 3.31.1 — Git operations from main process (`src/main/git-manager.ts`)
- `ssh2` 1.17.0 — SSH tunnel management for remote locations (`src/main/ssh-manager.ts`)
- `ws` 8.19.0 — WebSocket client for OpenClaw remote agent protocol (`src/main/openclaw-client.ts`); also used in `packages/clave-channel/` server
- `fast-glob` 3.3.3 — file system scanning for inventory and history features
- `shiki` 3.22.0 — syntax highlighting in file preview (`src/renderer/src/hooks/use-syntax-highlight.ts`); lazy-loaded via dynamic `import()`
- `react-markdown` 10.1.0 + `remark-gfm` 4.0.1 — Markdown rendering (`src/renderer/src/components/files/MarkdownRenderer.tsx`)
- `framer-motion` 12.34.0 — UI animations
- `class-variance-authority` 0.7.1 + `clsx` 2.1.1 + `tailwind-merge` 3.5.0 — className composition utilities

**Font:**
- `@fontsource/geist-sans` 5.2.5 — Geist Sans font, self-hosted in renderer

## Configuration

**Environment:**
- No `.env` file committed; signing credentials injected at build time only
- Build-time env vars (not at runtime):
  - `CSC_LINK` — base64-encoded .p12 certificate for macOS signing
  - `CSC_KEY_PASSWORD` — certificate password
  - `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` — for notarization
- Runtime env vars (read from user's login shell environment):
  - `SHELL` — user's shell path; falls back to `/bin/zsh`
  - `SSH_AUTH_SOCK` — SSH agent socket for `agent` auth method
  - `ELECTRON_RENDERER_URL` — dev server URL injected by electron-vite in dev mode

**Build:**
- `electron.vite.config.ts` — vite build config; path alias `@renderer` → `src/renderer/src`
- `electron-builder.yml` — packaging config; `appId: com.clave.app`; publish provider: GitHub (`codika-io/clave`)
- `tsconfig.node.json` — main + preload + shared TypeScript config
- `tsconfig.web.json` — renderer TypeScript config; `jsx: react-jsx`; `paths: @renderer/*`

**Renderer Persistence:**
- `localStorage` — theme, app icon, git view mode, pinned groups, user profile, feature flags (ai assistant, ai summaries, work tracker)
- Electron `app.getPath('userData')` — JSON files for preferences, locations, templates, board data, journal, session status; encrypted credentials via `electron.safeStorage`

## Platform Requirements

**Development:**
- macOS (primary); Windows and Linux supported with platform-specific shell handling
- Node.js 25.x + npm 11.x
- Xcode command-line tools (for node-pty native build)

**Production:**
- macOS: universal (x64 + arm64) DMG + ZIP; requires Apple Developer signing + notarization
- Windows: NSIS installer (x64)
- Linux: AppImage + snap + deb
- Auto-updates served from GitHub Releases (`codika-io/clave` repo must be public)

---

*Stack analysis: 2026-05-02*
