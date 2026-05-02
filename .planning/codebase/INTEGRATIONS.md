# External Integrations

**Analysis Date:** 2026-05-02

## APIs & External Services

**Claude Code CLI:**
- Purpose: Clave's primary function — spawning and managing Claude Code terminal sessions
- Integration: PTY spawn via `node-pty`; shell command `/bin/zsh -l -c "claude --session-id <uuid> [--dangerously-skip-permissions] [--settings <path>]"`
- Resume: `claude --resume <session-id>`
- Programmatic use: `claude -p --model claude-haiku-4-5-latest --max-turns 1 --no-session-persistence --allowedTools ""` — invoked from `src/main/session-summarizer.ts` and `src/main/title-generator.ts` for AI-generated session titles and summaries
- No SDK import; all interaction is through CLI subprocess or JSONL file watching at `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl`

**Gemini CLI:**
- Purpose: Alternative AI session mode alongside Claude Code
- Integration: PTY spawn via shell command `gemini` (expects `gemini` binary on PATH)
- Mode flag: `geminiMode` in session options; mutually exclusive with `claudeMode`
- No SDK import; subprocess only

**OpenClaw Gateway (self-hosted remote agent protocol):**
- Purpose: Connect to remote machines running OpenClaw agent gateway; enables managing Claude Code agents on remote servers
- Integration: WebSocket client (`ws` 8.19.0) in `src/main/openclaw-client.ts`
- Protocol: Custom RPC over WebSocket; protocol version 3; auth via token (`x-api-key` or URL param)
- Connection: `ws://<host>:<openclawPort>` per remote location; auto-reconnect with exponential backoff
- Key RPC methods: `connect`, `health`, `agent`, `sessions.list`, `chat.history`
- Events received: `connect.challenge`, `tick` (keepalive), `agent` (streaming), `health` (agent list refresh)

**GitHub Releases (auto-update):**
- Purpose: Background app updates without user intervention
- Integration: `electron-updater` 6.7.3 in `src/main/auto-updater.ts`
- Provider: GitHub; repo `codika-io/clave` (must be public — no auth token configured)
- Behavior: Checks every 30 minutes after 5-second initial delay; `autoDownload: false` (user-triggered download); `autoInstallOnAppQuit: true`
- Required targets: both `dmg` (fresh installs) and `zip` (silent updates) in `electron-builder.yml`

## Data Storage

**Databases:**
- None — no embedded database, no external DB service

**File Storage — Main process (`app.getPath('userData')`):**
- `preferences.json` — app icon selection (`src/main/preferences-manager.ts`)
- `clave-preferences.json` — extended preferences (`src/main/ipc-handlers/clave-file-handlers.ts`)
- `locations.json` — SSH remote location configs (`src/main/location-manager.ts`)
- `locations-credentials.json` — encrypted SSH passwords via `electron.safeStorage` (`src/main/location-manager.ts`)
- `launch-templates.json` — saved launch templates (`src/main/template-manager.ts`)
- `board.json` — task board state (`src/main/board-manager.ts`)
- `assistant-journal.json` — AI assistant journal entries (`src/main/journal-manager.ts`)
- `journal-archive/` — archived journal entries
- `cc-status/` — Claude Code session status files (`src/main/session-status-manager.ts`)
- `avatars/` — user avatar images
- `icon-debug.log` — app icon debug log

**File Storage — Claude Code JSONL files (read-only by Clave):**
- `~/.claude/projects/<encoded-cwd>/<session-id>.jsonl` — Claude Code conversation history
- `~/.claude/settings.json` and project-level CLAUDE.md — scanned by inventory system

**File Storage — .clave workspace files:**
- `.clave` files — workspace definitions read/written by `src/main/ipc-handlers/clave-file-handlers.ts`
- File-watched with `fs.watch` for live reload

**Renderer Persistence:**
- `localStorage` — theme preference (`clave-theme`), app icon (`clave-app-icon`), git view mode (`clave-git-view-mode`), pinned groups (`clave-pinned-groups`), user profile (`clave-user-profile`), feature flags (`clave-ai-assistant-enabled`, `clave-ai-summaries-enabled`, `clave-work-tracker-enabled`), update dismiss state (`update-dismissed-version`)

**Caching:**
- In-memory inventory content cache (`src/main/inventory/content-cache.ts`) — caches file reads with change detection to avoid re-scanning unchanged files

## Authentication & Identity

**SSH Authentication (remote locations):**
- Three auth methods supported: `key` (private key file path), `password` (encrypted via `electron.safeStorage`), `agent` (SSH agent socket via `SSH_AUTH_SOCK`)
- Implementation: `src/main/ssh-manager.ts` using `ssh2` 1.17.0
- Credentials stored encrypted: `safeStorage.encryptString()` / `safeStorage.decryptString()` in `src/main/location-manager.ts`

**OpenClaw Token Auth:**
- Optional bearer token stored in location config (`loc.openclawToken`)
- Sent during WebSocket handshake `connect` RPC as `auth: { token }`, or via `x-api-key` header / `key` URL param in the channel server side

**Apple Code Signing (build-time only):**
- `CSC_LINK` — base64-encoded .p12 certificate
- `CSC_KEY_PASSWORD` — certificate passphrase
- `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`, `APPLE_TEAM_ID` — notarization
- No runtime authentication with Apple services

## Monitoring & Observability

**Error Tracking:**
- Not detected — no Sentry, Datadog, or similar service integrated

**Logs:**
- `console.log`/`console.error` with `[module]` prefix convention (e.g., `[updater]`, `[notification]`)
- `icon-debug.log` written to userData for app icon troubleshooting only
- No structured logging library

**Usage Tracking:**
- Local only — reads Claude Code JSONL files to compute token usage, cost estimates, and activity data (`src/main/usage-manager.ts`)
- No telemetry sent to any external service

## CI/CD & Deployment

**Hosting:**
- macOS + Windows + Linux builds distributed via GitHub Releases (`codika-io/clave`)

**CI Pipeline:**
- Not detected in repo — no `.github/workflows/` CI configuration found (`.github/` contains only `ISSUE_TEMPLATE/`)
- Build scripts: `scripts/release.sh`, `scripts/build-mac-local-test.sh`, `scripts/build-win.sh`

**Release Command:**
- `npm run release -- --patch|--minor|--major` → `bash scripts/release.sh`

## Environment Configuration

**Required env vars (build-time, signing only):**
- `CSC_LINK` — base64-encoded .p12 for macOS code signing
- `CSC_KEY_PASSWORD` — .p12 passphrase
- `APPLE_ID` — Apple ID for notarization
- `APPLE_APP_SPECIFIC_PASSWORD` — app-specific password for notarization
- `APPLE_TEAM_ID` — Apple Developer team ID

**Runtime env vars (from user's login shell):**
- `SHELL` — user shell path (resolved via `execFile(shell, ['-lic', 'env -0'])`)
- `SSH_AUTH_SOCK` — SSH agent socket (used when `authMethod: 'agent'`)
- `PATH` — resolved from login shell; critical for finding `claude` and `gemini` binaries in packaged app

**Secrets location:**
- Build-time secrets: `.env` file (not committed, not present in repo)
- Runtime SSH passwords: `locations-credentials.json` in Electron `userData` dir, encrypted via `electron.safeStorage`

## Webhooks & Callbacks

**Incoming:**
- `clave://` URL scheme — registered as custom protocol; handled in `src/main/index.ts` `will-navigate` and `setWindowOpenHandler` (navigation prevented, not processed further)

**Outgoing:**
- None — no HTTP webhooks sent to external services

## Companion Package

**`@codika-io/clave-channel` (`packages/clave-channel/`):**
- Purpose: Standalone npm package providing a WebSocket server that acts as an OpenClaw-compatible channel for embedding in custom agents
- Integration: `ws` WebSocket server; implements `ClaveChannelServer` class with API key auth and `onChat`/`getAgents` callbacks
- Distribution: Published as npm package with `clave-channel` CLI binary; not a runtime dependency of the Electron app itself

---

*Integration audit: 2026-05-02*
