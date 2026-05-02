# Coding Conventions

**Analysis Date:** 2026-05-02

## Naming Patterns

**Files:**
- React components: PascalCase `.tsx` — `SessionItem.tsx`, `AppShell.tsx`, `ConfirmDialog.tsx`
- Hooks: kebab-case with `use-` prefix `.ts` — `use-terminal.ts`, `use-git-status.ts`
- Stores: kebab-case with `-store` suffix `.ts` — `session-store.ts`, `agent-store.ts`
- Main process managers: kebab-case with `-manager` suffix `.ts` — `git-manager.ts`, `pty-manager.ts`
- IPC handlers: kebab-case with `-handlers` suffix `.ts` — `pty-handlers.ts`, `git-handlers.ts`
- Shared types files: kebab-case with `-types` suffix `.ts` — `session-types.ts`, `remote-types.ts`
- Constants: `constants.ts`
- Utility helpers: `utils.ts`, `shell.ts`, `navigation.ts`

**Functions:**
- camelCase for all functions — `createWindow`, `registerGitHandlers`, `getLoginShellEnv`
- React components: PascalCase named exports — `export function SessionItem(...)`, `export function AppShell()`
- Hook functions: camelCase with `use` prefix — `useTerminal`, `useGitStatus`
- Zustand store factories: exported as `useXxxStore` — `useSessionStore`, `useAgentStore`
- Manager singletons: exported as camelCase instance — `const gitManager = new GitManager()`
- IPC handler registrations: `registerXxxHandlers()` pattern

**Variables:**
- camelCase for local variables and object properties
- SCREAMING_SNAKE_CASE for module-level constants — `DEFAULT_TERMINAL_COLS`, `MAX_FILES`, `POLL_INTERVAL`
- `_event` prefix for unused IPC event parameters

**Types / Interfaces:**
- Interfaces use `interface` keyword with PascalCase — `interface SessionItemProps`, `interface GitStatusResult`
- Component props interfaces named `ComponentNameProps` — `SessionItemProps`, `ConfirmDialogProps`
- Type unions/aliases use `type` keyword — `type Theme = 'dark' | 'light' | 'coffee'`
- Generic state interfaces are not exported but live in the same file as the store — `interface AgentState`
- Exported interfaces prefixed with domain — `GitFileStatus`, `GitStatusResult`, `PtySpawnOptions`

## Code Style

**Formatting tool:** Prettier

**Key settings** (`.prettierrc.yaml`):
- `singleQuote: true` — single quotes everywhere
- `semi: false` — no semicolons
- `printWidth: 100` — 100 character line limit
- `trailingComma: none` — no trailing commas

**Editor** (`.editorconfig`):
- `indent_style: space`, `indent_size: 2` — 2-space indentation
- `end_of_line: lf`
- `insert_final_newline: true`

**Linting tool:** ESLint (Flat config, `eslint.config.mjs`)
- `@electron-toolkit/eslint-config-ts` — TypeScript recommended rules
- `eslint-plugin-react` + `eslint-plugin-react-hooks` + `eslint-plugin-react-refresh`
- Prettier integration via `@electron-toolkit/eslint-config-prettier`
- Ignores: `**/node_modules`, `**/dist`, `**/out`

## Import Organization

**Order (no enforced rule, but consistent in practice):**
1. React / framework imports — `import { useEffect, useCallback } from 'react'`
2. Third-party npm packages — `import { motion } from 'framer-motion'`
3. Internal stores / hooks / lib — `import { useSessionStore } from '../../store/session-store'`
4. Local component imports — `import { Sidebar } from './Sidebar'`
5. Type-only imports — `import type { GitStatusResult } from '../../../preload/index.d'`

**Path Aliases:**
- `@renderer/*` → `src/renderer/src/*` (defined in `tsconfig.web.json`)
- In practice, components more commonly use relative paths (`../../store/`, `../../../shared/`)
- Main process and preload use relative imports only

**Namespace imports:** Used for Radix UI primitives — `import * as DialogPrimitive from '@radix-ui/react-dialog'`, `import * as TooltipPrimitive from '@radix-ui/react-tooltip'`

**Inline type imports:** Type-only imports use `import type` or inline `type` keyword — `import type { Agent } from '...'`, `import { create, type Theme } from '...'`

## Error Handling

**Async operations in the renderer:**
- `try/catch` wrapping `await window.electronAPI.*` calls in event handlers
- Errors logged to `console.error` with descriptive label: `console.error('Failed to create session:', err)`
- Silent swallows used for cleanup/teardown operations: `killSession(id).catch(() => {})`, `catch { /* ok */ }`
- Discriminated error state in hooks: `const [error, setError] = useState<string | null>(null)` with `err instanceof Error ? err.message : 'fallback string'`

**Main process IPC handlers:**
- Handlers registered via `ipcMain.handle` — Electron propagates thrown errors back to the renderer as rejected promises
- No top-level try/catch in handler registration; managers handle their own errors internally
- Managers log with tagged console prefixes: `console.warn('[git] ...')`, `console.error('[session-status] ...')`

**Error Boundaries:**
- `TerminalErrorBoundary` class component at `src/renderer/src/components/terminal/TerminalErrorBoundary.tsx` wraps terminal panels
- Logs to `console.error` in `componentDidCatch`, renders fallback UI on error

**Empty catch blocks:** Used with inline comments when error is intentionally ignored:
- `catch { /* ok */ }` — deliberate swallow at `src/renderer/src/components/settings/LocationsTab.tsx`
- `catch { /* OpenClaw not available — SSH still works */ }` — explains the intent

## Logging

**Framework:** Native `console` only — no logging library

**Main process patterns:**
- Tagged log messages using bracket prefix: `console.log('[title-gen] ...')`, `console.warn('[git] ...')`, `console.error('[session-status] ...')`
- `console.log` for informational flow, `console.warn` for recoverable failures, `console.error` for unexpected errors

**Renderer patterns:**
- `console.error('Failed to X:', err)` for catch blocks in event handlers
- Inline `.catch(console.error)` for promise chains where the error is already obvious from context

## Comments

**When to Comment:**
- Non-obvious behaviors, platform-specific workarounds, and performance guards require inline `//` comments
- Multi-line `/* */` block comments for section dividers in CSS (e.g., `/* ── Sidebar items ── */`)
- JSDoc `/** */` used selectively on exported functions, helper utilities, and React component prop interfaces when the purpose isn't obvious from the name

**JSDoc usage** (selective, not universal):
```typescript
/** Creates a typed IPC event listener with cleanup function. */
function createIpcListener<T extends unknown[]>(...)

/** Greedy two-row packing: sorted by start, each entry takes row 0 if free, else row 1. */
```

**ESLint disable comments:** Used sparingly with inline explanation:
```typescript
// eslint-disable-next-line no-control-regex
const ANSI_RE = /[].../ 
```

## Function Design

**Size:** Functions are generally focused and short (10–50 lines); complex logic extracted to helpers or hooks

**Parameters:** Destructured inline for React components and hooks — `function SessionItem({ session, isSelected, onClick }: SessionItemProps)`. Object params for options bags — `spawn(cwd: string, options?: PtySpawnOptions)`

**Return Values:** Hooks return plain values or objects — `{ status, loading, error }`. IPC handlers return plain serializable values. Cleanup functions returned from `useEffect` as closures.

**Async:** `async/await` throughout — no raw `.then()` chains except in fire-and-forget cleanup contexts

## Module Design

**Exports:**
- Named exports preferred for all components, hooks, stores, utilities
- Default export only for `App.tsx` (entry point) and `ColorPicker.tsx` (shadcn pattern)
- Manager singletons exported as named `const`: `export const gitManager = new GitManager()`

**Barrel Files:** Minimal use — only `src/main/ipc-handlers/index.ts` aggregates all `registerXxxHandlers()` calls. No barrel files in renderer components or stores.

## Design System Usage

**CSS tokens over inline Tailwind:** All interactive UI elements must use semantic CSS classes from `src/renderer/src/assets/main.css`:
- `sidebar-item` — sidebar navigation tabs
- `btn-primary`, `btn-secondary`, `btn-dialog`, `btn-icon`, `btn-icon-xs`, `btn-icon-sm`, `btn-icon-md` — buttons
- `input-field`, `input-compact` — form inputs
- `badge` — small labels/chips
- `floating-card` — floating panel containers

**CSS variable tokens for colors:** Use `bg-surface-0`, `bg-surface-100`, `text-text-primary`, `text-text-secondary`, `text-text-tertiary`, `border-border`, `border-border-subtle` — these are mapped to CSS vars in `main.css` and respond automatically to theme changes.

**`cn()` helper** at `src/renderer/src/lib/utils.ts` for conditional class composition:
```typescript
import { cn } from '../../lib/utils'
// Usage:
className={cn('base-class', condition && 'conditional-class', otherVar && 'other')}
```

## Zustand Store Pattern

**Individual selectors, not object spread:**
```typescript
// Correct — granular subscriptions prevent unnecessary re-renders
const sidebarOpen = useSessionStore((s) => s.sidebarOpen)
const toggleSidebar = useSessionStore((s) => s.toggleSidebar)

// Wrong — subscribes to full store
const { sidebarOpen, toggleSidebar } = useSessionStore()
```

**State + actions in one interface:** Both state fields and action methods are declared in the single `interface XxxState` and passed to `create<XxxState>()`.

---

*Convention analysis: 2026-05-02*
