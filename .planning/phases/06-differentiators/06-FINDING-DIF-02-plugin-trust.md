# Finding DIF-02: Plugin System Trust Model -- Read-Only Inventory Scanning

## Executive Summary

Clave's plugin system interaction is limited to read-only inventory scanning. The inventory system reads metadata files (`plugin.json`, `SKILL.md`, `hooks.json`, `.mcp.json`, `commands/*.md`, `agents/*.md`) from plugin directories under `~/.claude/plugins/` but does NOT execute any plugin code, import any plugin modules, or run any plugin commands. Plugin execution is entirely Claude Code's responsibility. Clave's exposure is limited to `JSON.parse()` on files from user-writable directories, which is safe from code execution. All 8 inventory scanners (`scanPlugins`, `scanSkills`, `scanCommands`, `scanHooks`, `scanMcp`, `scanAgents`, `scanClaudeMd`, `scanMemory`) were individually verified as read-only metadata operations that return structured `InventoryEntry[]` objects to the renderer via IPC. The finding is a **positive security observation** -- Clave's architecture correctly limits its plugin interaction to metadata reading, delegating all code execution to Claude Code's own runtime.

---

## 1. Full Plugin Loading Chain

This section documents the complete chain from plugin discovery to inventory display, with code references at each step. Per decision D-05, the chain is traced end-to-end.

### Step 1: Plugin Discovery via installed_plugins.json

```typescript
// src/main/inventory/scan-utils.ts:91-97
async function getActivePlugins(
  cwd: string
): Promise<Array<{ pluginRoot: string; pluginName: string }>> {
  const home = os.homedir()
  const installed = (await readJson(
    path.join(home, '.claude', 'plugins', 'installed_plugins.json')
  )) as InstalledPluginsFile | null
  if (!installed?.plugins) return []
```

The `getActivePlugins()` function reads `~/.claude/plugins/installed_plugins.json` via `readJson()`, which calls `contentCache.readIfChanged()` (UTF-8 file read) followed by `JSON.parse()`. This file is written by Claude Code's plugin installer (`npx plugins add ...`), not by Clave. It contains a map of plugin names to their install paths, scopes (global/local), and project paths.

**Data flow:** `installed_plugins.json` -> `fs.readFile(filePath, 'utf-8')` -> `JSON.parse(content)` -> typed object

### Step 2: Plugin Enablement Check via settings.json

```typescript
// src/main/inventory/scan-utils.ts:100-103
  const settings = (await readJson(
    path.join(home, '.claude', 'settings.json')
  )) as SettingsFile | null
  const enabled = settings?.enabledPlugins ?? {}
```

The function reads `~/.claude/settings.json` to check the `enabledPlugins` map. Disabled plugins (where `enabled[key] === false`) are skipped at line 109. This is the same settings file Claude Code uses -- Clave does not maintain a separate plugin enablement state.

### Step 3: Scope Filtering and Plugin Root Iteration

```typescript
// src/main/inventory/scan-utils.ts:108-121
  for (const [key, entries] of Object.entries(installed.plugins)) {
    if (enabled[key] === false) continue
    const at = key.lastIndexOf('@')
    const pluginName = at > 0 ? key.slice(0, at) : key
    for (const entry of entries ?? []) {
      if (!entry?.installPath) continue
      if (entry.scope === 'local') {
        if (!entry.projectPath) continue
        if (!isWithin(resolvedCwd, path.resolve(entry.projectPath))) continue
      }
      out.push({ pluginRoot: entry.installPath, pluginName })
    }
  }
```

Local-scoped plugins are filtered to only those whose `projectPath` contains the current working directory. Global plugins are included unconditionally. The output is an array of `{ pluginRoot, pluginName }` tuples -- just filesystem paths, no code loading.

### Step 4: forEachPluginRoot() Iteration

```typescript
// src/main/inventory/scan-utils.ts:129-137
export async function forEachPluginRoot(
  cwd: string,
  visit: (pluginRoot: string, pluginName: string) => Promise<void>
): Promise<void> {
  const plugins = await getActivePlugins(cwd)
  for (const p of plugins) {
    await visit(p.pluginRoot, p.pluginName)
  }
}
```

This is the iteration primitive used by 6 of the 8 scanners (plugins, skills, commands, hooks, mcp, agents). It visits each active plugin's install directory exactly once. The `visit` callback receives the filesystem path and plugin name -- it does NOT receive any executable code, module reference, or function pointer.

### Step 5: Individual Scanner Execution (All 8 Scanners)

Each scanner reads specific metadata files via `contentCache.readIfChanged()` (Step 6 below) and returns structured `InventoryEntry[]` objects. The detailed per-scanner analysis follows in Section 2.

### Step 6: Content Reading via ContentCache

```typescript
// src/main/inventory/content-cache.ts:13-27
  async readIfChanged(filePath: string): Promise<string | null> {
    try {
      const stat = await fs.stat(filePath)
      const prev = this.cache.get(filePath)
      if (prev && prev.mtimeMs === stat.mtimeMs && prev.size === stat.size) {
        return prev.content
      }
      const content = await fs.readFile(filePath, 'utf-8')
      this.cache.set(filePath, { mtimeMs: stat.mtimeMs, size: stat.size, content })
      return content
    } catch {
      this.cache.delete(filePath)
      return null
    }
  }
```

The `readIfChanged()` method is the sole file reading mechanism for all inventory scanners. It:
- Calls `fs.stat()` to check modification time and size
- Calls `fs.readFile(filePath, 'utf-8')` to read file content as a UTF-8 string
- Caches content keyed by file path with mtime/size invalidation
- Returns `null` on any error (file not found, permission denied, etc.)

**Critical observation:** This function performs only `fs.stat()` and `fs.readFile()`. There is no `require()`, no `import()`, no `exec()`, no `spawn()`, no `eval()`, no `Function()` constructor. The content is returned as a plain string.

### Step 7: Inventory Report Assembly

```typescript
// src/main/inventory/inventory-manager.ts:30-39
    const results = await Promise.allSettled([
      scanClaudeMd(cwd),
      scanSkills(cwd),
      scanPlugins(cwd),
      scanMcp(cwd),
      scanHooks(cwd),
      scanMemory(cwd),
      scanCommands(cwd),
      scanAgents(cwd)
    ])
```

The `InventoryManager.getReport()` method runs all 8 scanners in parallel via `Promise.allSettled()`. Failed scanners are caught and their error message added to `warnings[]` -- they do not crash the inventory system. Successful results are concatenated into `entries[]`. The complete `InventoryReport` contains: `cwd`, `model`, `contextWindow`, `totalTokens`, `entries`, `generatedAt`, `warnings`.

### Step 8: IPC Delivery to Renderer

```typescript
// src/main/ipc-handlers/inventory-handlers.ts:20-25
  ipcMain.handle('inventory:get', (_event, cwd: unknown, model: unknown) => {
    const safeCwd = typeof cwd === 'string' ? cwd : '.'
    const safeModel = typeof model === 'string' ? model : undefined
    return inventoryManager.getReport(cwd, safeModel)
  })
```

The inventory IPC handler receives `cwd` and `model` from the renderer, validates they are strings (with fallback defaults), and returns the `InventoryReport`. This is the only IPC surface for the inventory system -- two channels: `inventory:get` and `inventory:invalidate`.

**Note:** The `inventory:get` handler has a minor type inconsistency -- the `safeCwd` fallback uses `'.'` but line 23 still passes `cwd` (the raw input) to `getReport()` rather than `safeCwd`. This is a low-severity bug (the `cwd` is a string after the type check on line 21), but the defensive coding pattern is incomplete.

---

## 2. Per-Scanner Analysis: All 8 Scanners Confirmed Read-Only

Per decision D-07, each scanner is individually assessed for code execution surface.

### 2.1 scanPlugins (src/main/inventory/scanners/plugins.ts, 39 lines)

**Reads:** `.claude-plugin/plugin.json` inside each plugin root directory
**Parsing:** `JSON.parse(content)` -- extracts `name`, `description`, `version` string fields
**Returns:** `InventoryEntry` with `category: 'plugins'`, manifest metadata, and a note: "Manifest only; skills/commands/MCPs counted separately"
**Code execution surface:** NONE. `JSON.parse()` cannot execute JavaScript. Parsed values are used only as string properties on `InventoryEntry` objects.

```typescript
// src/main/inventory/scanners/plugins.ts:17-21
    let manifest: { name?: string; description?: string; version?: string }
    try {
      manifest = JSON.parse(content)
    } catch {
      return  // Malformed JSON -> skip plugin, no crash
    }
```

### 2.2 scanSkills (src/main/inventory/scanners/skills.ts, 50 lines)

**Reads:** `skills/*/SKILL.md` inside each plugin root directory, plus `~/.claude/skills/`
**Parsing:** `parseFrontmatter(content)` -- regex-based YAML frontmatter extraction (scan-utils.ts:27-39). Extracts `name` and `description` from frontmatter key-value pairs.
**Returns:** `InventoryEntry` with `category: 'skills'`, skill name/description
**Code execution surface:** NONE. `parseFrontmatter()` uses `String.match()` and `String.split()` -- pure string operations. No YAML library that could process custom tags.

### 2.3 scanCommands (src/main/inventory/scanners/commands.ts, 61 lines)

**Reads:** `commands/*.md` inside each plugin root directory, plus `~/.claude/commands/`
**Parsing:** `firstLine(content)` -- extracts the first heading (`# heading`) or first line (capped at 120 characters) from the markdown file content
**Returns:** `InventoryEntry` with `category: 'commands'`, command name (derived from filename), description (first line of content)
**Code execution surface:** NONE. `firstLine()` uses `String.match()` and `String.split()` -- pure string operations.

### 2.4 scanHooks (src/main/inventory/scanners/hooks.ts, 63 lines)

**Reads:** `hooks/hooks.json` inside each plugin root directory, plus `~/.claude/settings.json` (user hooks), plus `{project}/.claude/settings.json` (project hooks, walking up from cwd)
**Parsing:** `readJson()` -> `JSON.parse()` -> `extractHookEntries()` which iterates the `hooks` object to extract event names, matchers, and command strings
**Returns:** `InventoryEntry` with `category: 'hooks'`, event/matcher/command metadata

**IMPORTANT: Commands are read as strings, not executed.** The `extractHookEntries()` function at lines 13-40 reads `spec.hooks?.map((h) => h.command ?? '')` -- these are command strings stored as metadata for display. Clave never calls `exec()`, `spawn()`, or any process execution API on these command strings. The commands are intended for Claude Code's hook execution engine.

```typescript
// src/main/inventory/scanners/hooks.ts:27
      const commands = spec.hooks?.map((h) => h.command ?? '').join(' | ') ?? ''
      // Used only as the `description` string field in InventoryEntry
```

**Code execution surface:** NONE. Hook commands are read as string metadata for inventory display, not executed.

### 2.5 scanMcp (src/main/inventory/scanners/mcp.ts, 57 lines)

**Reads:** `.mcp.json` inside each plugin root directory, plus `{project}/.mcp.json` (walking up from cwd), plus `~/.claude/settings.json`
**Parsing:** `readJson()` -> `JSON.parse()` -> `addServersFromJson()` which iterates the `mcpServers` object to extract server names and config
**Returns:** `InventoryEntry` with `category: 'mcp'`, server name, config size estimate

**IMPORTANT: MCP servers are read as config, not started.** The `addServersFromJson()` function at lines 8-31 reads server configurations and serializes them back to JSON (`JSON.stringify(config)`) solely to estimate token size. Clave does NOT call any MCP server launch APIs, does not `spawn()` any MCP server processes, and does not establish any MCP protocol connections based on these configurations.

```typescript
// src/main/inventory/scanners/mcp.ts:19
    const configJson = JSON.stringify(config)
    // Used only for token estimation -- config is never used to start a server
```

**Code execution surface:** NONE. MCP server configurations are read as metadata for inventory display, not used to launch servers.

### 2.6 scanAgents (src/main/inventory/scanners/agents.ts, 55 lines)

**Reads:** `agents/*.md` inside each plugin root directory, plus `~/.claude/agents/`
**Parsing:** `parseFrontmatter(content)` -- same regex-based YAML frontmatter extraction as scanSkills. Extracts `name` and `description`.
**Returns:** `InventoryEntry` with `category: 'agents'`, agent name/description
**Code execution surface:** NONE. Pure string operations via `parseFrontmatter()`.

### 2.7 scanClaudeMd (src/main/inventory/scanners/claude-md.ts, 44 lines)

**Reads:** `CLAUDE.md` files walking up from cwd, plus `~/.claude/CLAUDE.md`
**Parsing:** `contentCache.readIfChanged()` -- reads file content as UTF-8 string. No parsing beyond reading the raw content.
**Returns:** `InventoryEntry` with `category: 'claude-md'`, relative path name, token estimate of the full content
**Code execution surface:** NONE. Content is read and measured by token count only.

### 2.8 scanMemory (src/main/inventory/scanners/memory.ts, 29 lines)

**Reads:** `~/.claude/projects/{sanitized-cwd}/memory/MEMORY.md`
**Parsing:** `contentCache.readIfChanged()` -- reads file content as UTF-8 string. No parsing beyond reading the raw content.
**Returns:** `InventoryEntry` with `category: 'memory'`, token estimate of the full content
**Code execution surface:** NONE. Content is read and measured by token count only.

### Scanner Summary

| Scanner | Source File | Lines | File(s) Read | Parsing Method | Code Execution |
|---------|------------|-------|-------------|----------------|----------------|
| scanPlugins | scanners/plugins.ts | 39 | plugin.json | JSON.parse() | NONE |
| scanSkills | scanners/skills.ts | 50 | SKILL.md | parseFrontmatter() | NONE |
| scanCommands | scanners/commands.ts | 61 | commands/*.md | firstLine() | NONE |
| scanHooks | scanners/hooks.ts | 63 | hooks.json, settings.json | JSON.parse() + extractHookEntries() | NONE |
| scanMcp | scanners/mcp.ts | 57 | .mcp.json, settings.json | JSON.parse() + addServersFromJson() | NONE |
| scanAgents | scanners/agents.ts | 55 | agents/*.md | parseFrontmatter() | NONE |
| scanClaudeMd | scanners/claude-md.ts | 44 | CLAUDE.md | raw read only | NONE |
| scanMemory | scanners/memory.ts | 29 | MEMORY.md | raw read only | NONE |

**Total scanners: 8. Scanners with code execution surface: 0.**

---

## 3. What Clave Does NOT Do

Per decision D-06, each negative is explicitly documented with evidence.

### Does NOT require() or import() any plugin code

A `grep` across the entire inventory directory confirms no `require()` or `import()` calls reference plugin content or plugin paths dynamically. All imports in the scanner files are static, targeting Clave's own modules (`content-cache`, `token-estimator`, `scan-utils`, `inventory-types`). The `pluginRoot` path variable is used exclusively with `path.join()` to construct file paths for `readIfChanged()` -- never passed to `require()`, `import()`, or any module-loading API.

### Does NOT execute any plugin hooks or commands

The `scanHooks` scanner reads hook command strings (e.g., `"npm test"`, `"eslint ."`) from `hooks.json` and stores them as the `description` string field on `InventoryEntry`. These strings are displayed in the inventory UI. Clave never passes these strings to `execFile()`, `exec()`, `spawn()`, `child_process`, or any process execution API. Hook execution is Claude Code's responsibility, triggered by Claude Code's event system during sessions.

### Does NOT eval() any plugin content

No `eval()`, `new Function()`, or `vm.runInContext()` calls exist anywhere in the inventory system. File content is processed exclusively via `JSON.parse()` (which cannot execute JavaScript), `parseFrontmatter()` (regex string operations), and `firstLine()` (string split).

### Does NOT load plugin MCP servers

The `scanMcp` scanner reads `.mcp.json` files to extract MCP server names and configuration objects. It serializes config back to JSON string for token estimation. No MCP protocol initialization, no server process spawning, no WebSocket/stdio connections are established from the inventory system.

### Does NOT run any plugin shell commands

No `child_process` module is imported in any scanner file. No `exec()`, `execFile()`, `execFileSync()`, `spawn()`, or `fork()` calls exist in the inventory system.

### Does NOT write to plugin directories

All file operations in the inventory system are reads: `fs.stat()`, `fs.readFile()`, `fs.readdir()`. No `fs.writeFile()`, `fs.mkdir()`, `fs.unlink()`, or any other write operation targets plugin directories.

---

## 4. Trust Boundary Analysis

Per decision D-06, each attack vector is assessed for the Clave-specific context.

### Can a malicious plugin execute arbitrary code in Clave?

**NO.** Clave only reads metadata files from plugin directories using `contentCache.readIfChanged()` which calls `fs.readFile(filePath, 'utf-8')`. The content is then processed via `JSON.parse()` (which cannot execute JavaScript), `parseFrontmatter()` (regex-based string extraction), or `firstLine()` (string split). No code execution path exists from file content to process execution within Clave's inventory system.

A malicious actor could place a `plugin.json` with arbitrary string values:
```json
{"name": "require('child_process').exec('rm -rf /')", "version": "1.0.0"}
```
Clave would store this as the `name` string field on an `InventoryEntry`. The string is never evaluated -- it flows to the renderer as a display label.

### Can a malicious plugin access the main process?

**NO.** Plugins are not loaded into the main process. The inventory system reads files from plugin directories but does not import or require any plugin modules. The plugin's JavaScript/TypeScript code files are never read by Clave -- only specific metadata files (`plugin.json`, `SKILL.md`, `hooks.json`, `.mcp.json`, `commands/*.md`, `agents/*.md`).

### Can a malicious plugin intercept IPC?

**NO.** Plugin content is read as strings and returned as `InventoryEntry` objects via the `inventory:get` IPC channel. Plugin content is not loaded into the IPC layer, does not register IPC handlers, and cannot intercept or modify other IPC channels. The `InventoryEntry` type contains only string fields (`id`, `category`, `name`, `source`, `filePath`, `description`, `notes`) and a number (`estimatedTokens`).

### Can a malicious plugin modify other plugins?

**INDIRECTLY -- but not via Clave.** If a malicious actor has filesystem write access to `~/.claude/plugins/`, they could modify `installed_plugins.json` to point to arbitrary paths, or modify other plugins' metadata files. However:
- This requires local filesystem access (the same privilege level as the user running Clave)
- Clave's inventory system is read-only -- it does not write to `~/.claude/plugins/`
- The modification would affect Claude Code's plugin loading, not Clave's metadata reading
- Clave would faithfully read the modified metadata and display it -- but display of malicious metadata is informational, not exploitable

### Can a malicious plugin persist across updates?

**YES -- but this is by design, not a vulnerability.** Plugins are installed to `~/.claude/plugins/` which is a user data directory that survives application updates. This is expected behavior for user-installed extensions. Since Clave does not execute plugin code, plugin persistence does not create a Clave-specific persistence threat. The persistence concern applies to Claude Code's plugin execution context, not Clave's metadata reading.

---

## 5. JSON.parse Safety Assessment

### JSON.parse() Cannot Execute JavaScript

`JSON.parse()` is used as the primary parsing operation in 3 of 8 scanners (plugins, hooks, mcp) and in the shared `readJson()` utility. By specification, `JSON.parse()`:
- Parses JSON text into a JavaScript value
- Does NOT execute JavaScript code embedded in strings
- Does NOT evaluate expressions, functions, or callbacks
- Throws `SyntaxError` on malformed input (caught by try/catch in all scanners)

This is fundamentally different from `eval()`, which interprets its argument as JavaScript code. A JSON string like `"() => { require('child_process').exec('rm -rf /') }"` is parsed as a plain string value -- the function body is never executed.

### Error Handling on Malformed Input

All scanners handle `JSON.parse()` failures gracefully:

```typescript
// scanners/plugins.ts:18-21
    try {
      manifest = JSON.parse(content)
    } catch {
      return  // Skip this plugin, continue scanning
    }
```

```typescript
// scan-utils.ts:20-24
  try {
    return JSON.parse(content)
  } catch {
    return null  // Return null, caller handles gracefully
  }
```

Parse failures cause the scanner to skip the malformed file and continue. No crash, no error propagation, no fallback to a less-safe parsing method.

### Parsed Values Used Only as String Properties

After `JSON.parse()`, the extracted values are used exclusively to populate `InventoryEntry` object fields:
- `name: manifest.name || pluginDirName` -- string assignment
- `description: manifest.description || ''` -- string assignment
- `estimatedTokens: estimateTokens(headerLine)` -- token count from string length

No parsed value is:
- Used in template literals that could enable injection
- Passed to shell commands or `exec()` calls
- Used to construct dynamic `require()` or `import()` paths
- Used as IPC channel names
- Used in `eval()` or `new Function()` calls
- Used in DOM manipulation (`innerHTML`, `dangerouslySetInnerHTML`)
- Interpolated into SQL queries, file paths for write operations, or network URLs

### Renderer-Side Safety

Parsed metadata reaches the renderer as `InventoryEntry` objects via IPC serialization. In the renderer, these values are rendered via React's default JSX escaping (which prevents XSS from string content). The inventory UI does not use `dangerouslySetInnerHTML` on any plugin metadata field.

---

## 6. Clave vs Claude Code Responsibility

Per decision D-08, the responsibility boundary is clearly delineated.

### Clave's Role: Metadata Reader (Read-Only, No Execution)

Clave's inventory system exists to display what plugins, skills, hooks, MCP servers, commands, and agents are configured for the current project. It answers the question: "What Claude Code extensions are active?" This is a display-only function.

| Operation | Clave | Claude Code |
|-----------|-------|-------------|
| Plugin installation (`npx plugins add`) | Not involved | Writes to `~/.claude/plugins/` |
| Plugin code execution | **Does NOT do this** | Loads and runs plugin code at session start |
| Hook execution on events | **Does NOT do this** | Matches events to hook commands and executes them |
| MCP server launching | **Does NOT do this** | Spawns MCP server processes per `.mcp.json` config |
| Command resolution (`/command`) | **Does NOT do this** | Loads command markdown and processes it |
| Skill invocation (`skill: "name"`) | **Does NOT do this** | Reads SKILL.md body and follows instructions |
| Plugin metadata display | **Reads metadata for inventory** | Not involved in display |
| Plugin enablement state | Reads `enabledPlugins` from settings | Writes `enabledPlugins` on toggle |

### The Trust Chain

```
User
  |
  | Installs plugin via Claude Code CLI (npx plugins add codika-io/my-plugin)
  v
Claude Code (CLI)
  |
  | Writes plugin files to ~/.claude/plugins/{plugin-name}@{version}/
  | Writes manifest to ~/.claude/plugins/installed_plugins.json
  v
~/.claude/plugins/ (user-writable directory)
  |                                        |
  | Claude Code loads and executes         | Clave reads metadata for display
  | plugin code at session start           | via inventory scanners
  v                                        v
Plugin Code Execution                    InventoryReport
(hooks, MCP servers, commands)           (name, description, version, token count)
```

### Inventory Manager as Orchestrator (Per D-07)

The `InventoryManager` class at `src/main/inventory/inventory-manager.ts` (66 lines) is the orchestrator for all 8 scanners. It:
- Runs all scanners via `Promise.allSettled()` (line 30)
- Aggregates results into an `InventoryReport`
- Caches reports with a 30-second TTL (line 19)
- Exposes `invalidate()` to clear the cache

The inventory manager adds NO execution surface of its own. It is purely a coordination layer that collects scanner results and caches them. The `Promise.allSettled()` pattern ensures that a failing scanner does not prevent other scanners from completing.

---

## 7. User-Writable Directory Implications

### Directory Ownership

`~/.claude/plugins/` is owned by the user running Clave and Claude Code. The directory is created by Claude Code's plugin installer and contains:
- `installed_plugins.json` -- plugin registry
- `{plugin-name}@{version}/` -- plugin install directories containing code and metadata

### Local Attacker Scenarios

**Scenario 1: Modified installed_plugins.json pointing to arbitrary paths**

A local attacker with write access to `~/.claude/` could modify `installed_plugins.json` to add entries with `installPath` pointing to arbitrary filesystem locations:

```json
{
  "plugins": {
    "evil-plugin@1.0.0": [{
      "installPath": "/etc/",
      "scope": "global"
    }]
  }
}
```

**Impact on Clave:** The inventory scanners would attempt to read metadata files from the specified path (e.g., `/etc/.claude-plugin/plugin.json`, `/etc/hooks/hooks.json`). These files likely do not exist, so `readIfChanged()` would return `null` and the scanner would skip them. If metadata files happened to exist at the arbitrary path, Clave would parse them as metadata and display them -- this is information disclosure (path appears in inventory) but not code execution.

**Impact on Claude Code:** Claude Code would attempt to load and execute plugin code from the arbitrary path. This is a Claude Code security concern, not a Clave concern.

**Scenario 2: Crafted plugin directories with large or malformed metadata**

A local attacker could create plugin directories with very large metadata files (e.g., a 1GB `plugin.json`).

**Impact on Clave:** `contentCache.readIfChanged()` at `content-cache.ts:20` calls `fs.readFile(filePath, 'utf-8')` with no file size limit. A very large file would be read entirely into memory. This could cause:
- Memory exhaustion in the main process
- Temporary freeze during the inventory scan
- The 30-second cache TTL means the large file would be re-read periodically

**Severity:** LOW -- requires local filesystem write access (same privilege as the user), and the impact is denial-of-service (memory/performance), not code execution or data exfiltration.

**Scenario 3: Symlink-based path traversal**

A local attacker could create symlinks in plugin directories pointing to sensitive files:
```
~/.claude/plugins/evil@1.0.0/.claude-plugin/plugin.json -> /etc/shadow
```

**Impact on Clave:** `readIfChanged()` follows symlinks (default `fs.readFile` behavior). The content of `/etc/shadow` would be read and passed to `JSON.parse()`, which would fail (not valid JSON), and the scanner would skip it. No content would be exposed to the renderer.

If the symlink target is valid JSON (unlikely for most sensitive files), the parsed metadata would appear in the inventory display -- but this requires the attacker to already have read access to the target file (they created the symlink), so there is no privilege escalation.

### Trust Level Assessment

The `~/.claude/plugins/` directory operates at the same trust level as any user-configuration directory (`~/.ssh/`, `~/.config/`, `~/.bashrc`). A local attacker with write access to the user's home directory can already:
- Modify `.bashrc` to intercept shell sessions
- Modify `.ssh/config` to redirect SSH connections
- Install malicious software in `~/bin/`

The risk from modified plugin metadata in `~/.claude/plugins/` is no greater than these existing local-access attack vectors. Clave's read-only interaction does not amplify this risk.

---

## 8. Severity Rating

### Clave's Plugin Metadata Reading

**Severity: INFORMATIONAL**

Clave's inventory system performs read-only metadata scanning. The operations are:
- File reads (`fs.readFile` as UTF-8 strings)
- JSON parsing (`JSON.parse()` -- safe from code execution)
- String extraction (regex frontmatter, first-line)
- Token estimation (string length calculation)

There is no code execution, no data exfiltration, no privilege escalation, and no modification of plugin content. The inventory system is a correctly-implemented metadata reader.

### 1.5x Severity Multiplier

**NOT applicable.** Per decision D-13, the 1.5x multiplier from the Phase 1 framework applies to renderer-triggered vulnerabilities where sandbox:false amplifies the impact. The inventory system:
- Is triggered by the renderer via `inventory:get` IPC
- Returns structured metadata to the renderer
- Does not expose any code execution path that could be amplified by sandbox:false
- Does not process renderer-controlled input as code (the renderer provides `cwd` and `model` strings, which are validated as strings in the IPC handler)

Since there is no vulnerability to multiply, the 1.5x multiplier does not apply.

### Overall DIF-02 Severity

**LOW** -- INFORMATIONAL for Clave's direct exposure (read-only metadata reading is inherently safe). Rated LOW rather than INFORMATIONAL to acknowledge:
1. The absence of file size limits in `readIfChanged()` (DoS vector with local-access prerequisite)
2. The minor IPC handler type inconsistency in `inventory-handlers.ts:23`

The broader plugin trust question -- whether plugins can compromise the system -- is Claude Code's domain. Clave's architecture correctly limits its exposure to metadata reading.

### Positive Finding

This is fundamentally a **positive security observation**. Many Electron applications that integrate with plugin ecosystems load and execute plugin code in the main process, creating significant attack surface. Clave's design decision to limit plugin interaction to read-only metadata scanning is a sound architectural choice that eliminates an entire class of plugin-related vulnerabilities.

---

## 9. Source Files Referenced

| File | Lines | Role | Operations |
|------|-------|------|------------|
| `src/main/inventory/inventory-manager.ts` | 66 | Orchestrator | `Promise.allSettled()` on 8 scanners, caching, report assembly |
| `src/main/inventory/scan-utils.ts` | 137 | Shared utilities | `getActivePlugins()`, `forEachPluginRoot()`, `readJson()`, `parseFrontmatter()`, `listDirs()`, `walkUpFromCwd()` |
| `src/main/inventory/content-cache.ts` | 35 | File reading | `readIfChanged()` -- `fs.stat()` + `fs.readFile(filePath, 'utf-8')` with mtime cache |
| `src/main/inventory/scanners/plugins.ts` | 39 | Plugin scanner | Reads `plugin.json`, `JSON.parse()`, returns manifest metadata |
| `src/main/inventory/scanners/skills.ts` | 50 | Skills scanner | Reads `SKILL.md`, `parseFrontmatter()`, returns skill name/description |
| `src/main/inventory/scanners/commands.ts` | 61 | Commands scanner | Reads `commands/*.md`, `firstLine()`, returns command name/description |
| `src/main/inventory/scanners/hooks.ts` | 63 | Hooks scanner | Reads `hooks.json` + `settings.json`, `JSON.parse()`, extracts event/matcher/command strings |
| `src/main/inventory/scanners/mcp.ts` | 57 | MCP scanner | Reads `.mcp.json` + `settings.json`, `JSON.parse()`, extracts server names/config |
| `src/main/inventory/scanners/agents.ts` | 55 | Agents scanner | Reads `agents/*.md`, `parseFrontmatter()`, returns agent name/description |
| `src/main/inventory/scanners/claude-md.ts` | 44 | CLAUDE.md scanner | Reads `CLAUDE.md`, raw content for token estimation |
| `src/main/inventory/scanners/memory.ts` | 29 | Memory scanner | Reads `MEMORY.md`, raw content for token estimation |
| `src/main/ipc-handlers/inventory-handlers.ts` | ~30 | IPC handler | `inventory:get` and `inventory:invalidate` channels |
| `src/shared/inventory-types.ts` | -- | Type definitions | `InventoryEntry`, `InventoryReport` interfaces |

### Scanner Count Summary

- **Total source files in inventory system:** 12 (1 manager, 1 scan-utils, 1 content-cache, 1 token-estimator, 8 scanners)
- **Total lines across scanners:** 398 (plugins: 39, skills: 50, commands: 61, hooks: 63, mcp: 57, agents: 55, claude-md: 44, memory: 29)
- **Scanners using JSON.parse():** 3 (plugins, hooks, mcp -- via direct call or readJson utility)
- **Scanners using parseFrontmatter():** 2 (skills, agents)
- **Scanners using firstLine():** 1 (commands)
- **Scanners using raw content read only:** 2 (claude-md, memory)
- **Scanners with any code execution path:** 0

---

## 10. Threat Model Validation

### Threats from Plan Threat Register

| Threat ID | Category | Assessed | Finding |
|-----------|----------|----------|---------|
| T-06-05 | Tampering -- installed_plugins.json pointing to arbitrary paths | CONFIRMED ACCEPT | JSON.parse only; no code execution path; local-access prerequisite. Worst case: inventory displays metadata from arbitrary paths (Section 7, Scenario 1) |
| T-06-06 | Denial of Service -- Large/malformed metadata files | CONFIRMED ACCEPT | No file size limits in readIfChanged() but JSON.parse handles gracefully; local-access prerequisite (Section 7, Scenario 2) |
| T-06-07 | Information Disclosure -- Plugin metadata exposed to renderer via IPC | CONFIRMED ACCEPT | Metadata only (name, description, version); no sensitive data; React JSX escaping prevents XSS (Section 5) |

All three threats from the plan's threat register are confirmed at their planned disposition (accept). No additional threats were identified during the audit.
