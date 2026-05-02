# Testing Patterns

**Analysis Date:** 2026-05-02

## Test Framework

**Runner:** None — no test framework is installed or configured.

A search of the entire repository found zero `*.test.*` or `*.spec.*` files. There is no `jest.config.*`, `vitest.config.*`, or any test runner in `package.json` dependencies or devDependencies.

**Assertion Library:** None

**Run Commands:** No test scripts are defined in `package.json`.

## Test File Organization

**Location:** No test files exist in the codebase.

**Naming:** No convention established.

## Test Structure

No tests exist. There is no established suite organization, setup/teardown, or assertion pattern to document.

## Mocking

No mocking framework or pattern is established.

## Fixtures and Factories

No test fixtures or factory helpers exist.

## Coverage

**Requirements:** None enforced — no coverage tooling configured.

## Test Types

**Unit Tests:** Not present.

**Integration Tests:** Not present.

**E2E Tests:** Playwright Electron MCP is used for **manual verification** of UI changes (not automated tests). Configuration is in `.playwright-electron.config.json` (gitignored). This is a developer workflow tool, not a CI test suite.

The Playwright verification workflow from `CLAUDE.md`:
```bash
npx electron-vite build   # compile to out/
# Then use Playwright Electron MCP tools:
# electron_first_window → browser_snapshot → browser_click → browser_close
```

## Verification Approach (Current State)

In place of automated tests, the project relies on:

1. **TypeScript compilation** — `npm run typecheck` runs `tsc --noEmit` against both `tsconfig.node.json` and `tsconfig.web.json`. This is the primary automated correctness check.

2. **ESLint** — `npm run lint` runs `eslint --cache .` with TypeScript + React hooks rules.

3. **Manual Playwright Electron MCP** — UI and renderer changes are verified by launching the compiled Electron app via the Playwright Electron MCP and using `browser_snapshot` / `browser_click` for visual inspection.

4. **Build gate** — `npm run build` runs `typecheck && electron-vite build`, ensuring nothing compiles broken.

## Testing Gaps

The entire codebase — including all main process managers (`git-manager.ts`, `pty-manager.ts`, `preferences-manager.ts`), IPC handlers, renderer hooks, Zustand stores, and utility functions — has zero automated test coverage.

High-value areas with no tests:
- `src/main/git-manager.ts` — complex git operations, path parsing, JSON log parsing
- `src/main/pty-manager.ts` — PTY spawn logic, login shell environment resolution
- `src/renderer/src/store/session-store.ts` — `getDisplayOrder`, `moveItems`, `fileTabDedupKey`
- `src/renderer/src/lib/utils.ts` — `shortenPath`, `safePort`, `fileUrl`
- `src/renderer/src/lib/history-utils.ts`, `diff-utils.ts`, `tree-utils.ts` — pure utility functions

---

*Testing analysis: 2026-05-02*
