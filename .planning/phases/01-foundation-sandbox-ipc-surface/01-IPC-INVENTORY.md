# IPC Channel Inventory -- Clave Security Audit Phase 1

## Methodology

- **Authoritative source:** `src/preload/index.ts` -- the contextBridge exposition
- **Cross-reference:** Each handler file in `src/main/ipc-handlers/` for implementation details
- **Tier criteria:** Based on the privileged operation the handler performs (not the channel name)
- **Total channels enumerated:** 104 renderer-to-main channels (100 invoke + 4 send) + 1 local webUtils call
- **Main-to-renderer push patterns:** 21 listener registrations (some dynamic per session/shell/agent ID)
- **Audit date:** 2026-05-03

## Channel Summary

| Category | Count | Risk Level |
|----------|-------|------------|
| T1 -- CRITICAL (process spawn / remote exec / arbitrary FS) | TBD | Immediate RCE if renderer compromised |
| T2 -- HIGH (data read / config / sensitive access) | TBD | Data exposure, config tampering |
| T3 -- LOW (UI state / read-only) | TBD | Minor info disclosure |
| Main-to-Renderer push (not renderer-invocable) | 21 patterns | Not directly exploitable |
| **Total renderer-to-main** | **104** | |

## Complete Channel List (Pre-Tiering)

| # | Renderer API Name | IPC Channel | Method | Args from Renderer |
|---|-------------------|-------------|--------|-------------------|
| 1 | `spawnSession` | `pty:spawn` | invoke | `cwd: string, options?: { dangerousMode?, claudeMode?, geminiMode?, resumeSessionId?, initialCommand?, autoExecute? }` |
| 2 | `writeSession` | `pty:write` | send | `id: string, data: string` |
| 3 | `resizeSession` | `pty:resize` | send | `id: string, cols: number, rows: number` |
| 4 | `killSession` | `pty:kill` | invoke | `id: string` |
| 5 | `listSessions` | `pty:list` | invoke | (none) |
| 6 | `saveDiscussion` | `session:save-discussion` | invoke | `cwd: string, claudeSessionId: string, sessionName: string, extras?: { sessionType?, locationId? }` |
| 7 | `savePlan` | `session:save-plan` | invoke | `cwd: string, claudeSessionId: string, sessionName: string, extras?: { sessionType?, locationId? }` |
| 8 | `historyListProjects` | `claude-history:list-projects` | invoke | (none) |
| 9 | `historyLoadSessions` | `claude-history:load-sessions` | invoke | `projectId: string` |
| 10 | `historyLoadMessages` | `claude-history:load-messages` | invoke | `sourcePath: string` |
| 11 | `historySearch` | `claude-history:search` | invoke | `query: string, roleFilter: 'all' \| 'user' \| 'assistant'` |
| 12 | `openExternal` | `shell:openExternal` | invoke | `url: string` |
| 13 | `checkPort` | `net:check-port` | invoke | `port: number` |
| 14 | `openPath` | `shell:openPath` | invoke | `filePath: string` |
| 15 | `openFolderDialog` | `dialog:openFolder` | invoke | (none) |
| 16 | `setAppIcon` | `app:set-icon` | invoke | `icon: string` |
| 17 | `getUsername` | `app:get-username` | invoke | (none) |
| 18 | `saveAvatar` | `app:save-avatar` | invoke | `sourcePath: string` |
| 19 | `getAppVersion` | `app:get-version` | invoke | (none) |
| 20 | `installUpdate` | `updater:install` | invoke | (none) |
| 21 | `startDownload` | `updater:start-download` | invoke | (none) |
| 22 | `cancelDownload` | `updater:cancel-download` | invoke | (none) |
| 23 | `listFiles` | `fs:list-files` | invoke | `cwd: string` |
| 24 | `readDir` | `fs:read-dir` | invoke | `rootCwd: string, dirPath: string` |
| 25 | `readFile` | `fs:read-file` | invoke | `rootCwd: string, filePath: string` |
| 26 | `statFile` | `fs:stat` | invoke | `rootCwd: string, filePath: string` |
| 27 | `writeFile` | `fs:write-file` | invoke | `rootCwd: string, filePath: string, content: string` |
| 28 | `createFile` | `fs:create-file` | invoke | `rootCwd: string, filePath: string` |
| 29 | `createDirectory` | `fs:create-directory` | invoke | `rootCwd: string, dirPath: string` |
| 30 | `showItemInFolder` | `shell:showItemInFolder` | invoke | `fullPath: string` |
| 31 | `watchDir` | `fs:watch` | invoke | `cwd: string` |
| 32 | `unwatchDir` | `fs:unwatch` | invoke | (none) |
| 33 | `boardLoad` | `board:load` | invoke | (none) |
| 34 | `boardSave` | `board:save` | invoke | `data: unknown` |
| 35 | `journalLoad` | `journal:load` | invoke | (none) |
| 36 | `journalSave` | `journal:save` | invoke | `data: unknown` |
| 37 | `journalArchive` | `journal:archive` | invoke | `data: unknown` |
| 38 | `journalSummarize` | `journal:summarize` | invoke | `claudeSessionId: string, cwd: string` |
| 39 | `journalListArchives` | `journal:list-archives` | invoke | (none) |
| 40 | `journalLoadArchive` | `journal:load-archive` | invoke | `date: string` |
| 41 | `templatesLoad` | `templates:load` | invoke | (none) |
| 42 | `templatesSave` | `templates:save` | invoke | `data: unknown` |
| 43 | `templatesValidate` | `templates:validate` | invoke | `template: unknown` |
| 44 | `getUsageStats` | `usage:get-stats` | invoke | (none) |
| 45 | `gitCheckIgnored` | `git:check-ignored` | invoke | `cwd: string, paths: string[]` |
| 46 | `getGitStatus` | `git:status` | invoke | `cwd: string` |
| 47 | `gitFetch` | `git:fetch` | invoke | `cwd: string` |
| 48 | `discoverGitRepos` | `git:discover-repos` | invoke | `cwd: string` |
| 49 | `gitStage` | `git:stage` | invoke | `cwd: string, files: string[]` |
| 50 | `gitUnstage` | `git:unstage` | invoke | `cwd: string, files: string[]` |
| 51 | `gitCommit` | `git:commit` | invoke | `cwd: string, message: string` |
| 52 | `gitPush` | `git:push` | invoke | `cwd: string` |
| 53 | `gitPull` | `git:pull` | invoke | `cwd: string, strategy?: 'auto' \| 'merge' \| 'rebase' \| 'ff-only'` |
| 54 | `gitDiscard` | `git:discard` | invoke | `cwd: string, files: Array<{ path, status, staged }>` |
| 55 | `gitDiff` | `git:diff` | invoke | `cwd: string, filePath: string, staged: boolean, isUntracked: boolean` |
| 56 | `gitLog` | `git:log` | invoke | `cwd: string, maxCount?: number` |
| 57 | `gitOutgoingCommits` | `git:outgoing-commits` | invoke | `cwd: string` |
| 58 | `gitIncomingCommits` | `git:incoming-commits` | invoke | `cwd: string` |
| 59 | `gitCommitFiles` | `git:commit-files` | invoke | `cwd: string, hash: string` |
| 60 | `gitCommitDiff` | `git:commit-diff` | invoke | `cwd: string, hash: string, filePath: string` |
| 61 | `gitGenerateCommitMessage` | `git:generate-commit-message` | invoke | `cwd: string` |
| 62 | `gitMagicSync` | `git:magic-sync` | invoke | `repoPaths: string[]` |
| 63 | `gitMagicPull` | `git:magic-pull` | invoke | `repoPaths: string[]` |
| 64 | `gitJourney` | `git:journey` | invoke | `cwd: string, maxCount?: number` |
| 65 | `gitSummarizePush` | `git:summarize-push` | invoke | `cwd: string, commitMessages: string[], diffStats: string` |
| 66 | `showNotification` | `notification:show` | invoke | `options: { title: string, body: string, sessionId: string }` |
| 67 | `locationList` | `location:list` | invoke | (none) |
| 68 | `locationAdd` | `location:add` | invoke | `loc: unknown, password?: string` |
| 69 | `locationUpdate` | `location:update` | invoke | `id: string, updates: unknown` |
| 70 | `locationRemove` | `location:remove` | invoke | `id: string` |
| 71 | `locationTestConnection` | `location:test-connection` | invoke | `id: string` |
| 72 | `locationInstallPlugin` | `location:install-plugin` | invoke | `id: string` |
| 73 | `sshConnect` | `ssh:connect` | invoke | `locationId: string` |
| 74 | `sshDisconnect` | `ssh:disconnect` | invoke | `locationId: string` |
| 75 | `sshOpenShell` | `ssh:open-shell` | invoke | `locationId: string, cwd?: string` |
| 76 | `sshShellWrite` | `ssh:shell-write` | send | `shellId: string, data: string` |
| 77 | `sshShellResize` | `ssh:shell-resize` | send | `shellId: string, cols: number, rows: number` |
| 78 | `sshExec` | `ssh:exec` | invoke | `locationId: string, command: string` |
| 79 | `sshShellClose` | `ssh:shell-close` | invoke | `shellId: string` |
| 80 | `sftpReadDir` | `sftp:read-dir` | invoke | `locationId: string, dirPath: string` |
| 81 | `sftpReadFile` | `sftp:read-file` | invoke | `locationId: string, filePath: string` |
| 82 | `sftpStat` | `sftp:stat` | invoke | `locationId: string, filePath: string` |
| 83 | `agentList` | `agent:list` | invoke | `locationId: string` |
| 84 | `agentConnect` | `agent:connect` | invoke | `locationId: string` |
| 85 | `agentDisconnect` | `agent:disconnect` | invoke | `locationId: string` |
| 86 | `agentSessions` | `agent:sessions` | invoke | `locationId: string` |
| 87 | `agentChatHistory` | `agent:chat-history` | invoke | `locationId: string, sessionKey: string` |
| 88 | `agentSend` | `agent:send` | invoke | `agentId: string, locationId: string, content: string` |
| 89 | `readClaveFile` | `clave:read-file` | invoke | `absolutePath: string, rootDir?: string` |
| 90 | `writeClaveFile` | `clave:write-file` | invoke | `absolutePath: string, data: unknown, rootDir?: string` |
| 91 | `watchClaveFile` | `clave:watch-file` | invoke | `absolutePath: string` |
| 92 | `unwatchClaveFile` | `clave:unwatch-file` | invoke | `absolutePath: string` |
| 93 | `saveFileDialog` | `dialog:saveFile` | invoke | `defaultName: string, filters: { name: string, extensions: string[] }[]` |
| 94 | `getDownloadsPath` | `app:get-downloads-path` | invoke | (none) |
| 95 | `getUserDataPath` | `app:get-user-data-path` | invoke | (none) |
| 96 | `claveFileExists` | `clave:file-exists` | invoke | `absolutePath: string` |
| 97 | `discoverClaveFiles` | `clave:discover-files` | invoke | `folderPath: string` |
| 98 | `discoverClaveFilesRecursive` | `clave:discover-files-recursive` | invoke | `rootDir: string, config?: { patterns?, exclude?, maxDepth?, workspaceId? }` |
| 99 | `readAutoDiscoverConfig` | `clave:read-auto-discover` | invoke | `filePath: string` |
| 100 | `readImageAsDataUrl` | `clave:read-image` | invoke | `absolutePath: string` |
| 101 | `preferencesGet` | `preferences:get` | invoke | `key: string` |
| 102 | `preferencesSet` | `preferences:set` | invoke | `key: string, value: unknown` |
| 103 | `getInventory` | `inventory:get` | invoke | `cwd: string, model?: string` |
| 104 | `invalidateInventory` | `inventory:invalidate` | invoke | (none) |

**Note:** `getPathForFile` (preload line 109) uses `webUtils.getPathForFile(file)` directly -- not an IPC call. It converts a renderer `File` object to an absolute filesystem path locally in the preload context.

## Main-to-Renderer Push Channels (Pre-Tiering)

These channels are registered via `createIpcListener` and receive data pushed from the main process. They are NOT renderer-invocable -- the renderer subscribes to them.

| # | Renderer API Name | Channel Pattern | Data Pushed |
|---|-------------------|-----------------|-------------|
| P1 | `onSessionData` | `pty:data:${id}` | PTY stdout data (string) |
| P2 | `onSessionExit` | `pty:exit:${id}` | PTY exit code (number) |
| P3 | `onSessionAutoTitle` | `session:auto-title:${sessionId}` | Auto-generated session title (string) |
| P4 | `onPlanDetected` | `session:plan-detected:${sessionId}` | Detected plan file path (string) |
| P5 | `onSessionStatus` | `cc-status:update:${sessionId}` | Claude Code status object (unknown) |
| P6 | `onClearDetected` | `session:clear-detected:${sessionId}` | Clear signal (no args) |
| P7 | `onUpdateAvailable` | `updater:update-available` | Version string |
| P8 | `onUpdateDownloaded` | `updater:update-downloaded` | Version string |
| P9 | `onDownloadProgress` | `updater:download-progress` | Progress object { percent, bytesPerSecond, transferred, total } |
| P10 | `onDownloadError` | `updater:download-error` | Error message string |
| P11 | `onFsChanged` | `fs:changed` | cwd string, changedDirs string[] |
| P12 | `onMagicSyncProgress` | `git:magic-sync-progress` | repoPath string, step string |
| P13 | `onMagicPullProgress` | `git:magic-pull-progress` | repoPath string, step string |
| P14 | `onNotificationClicked` | `notification:clicked` | sessionId string |
| P15 | `onSshShellData` | `ssh:shell-data:${shellId}` | SSH shell stdout data (string) |
| P16 | `onSshShellExit` | `ssh:shell-exit:${shellId}` | SSH shell exit code (number) |
| P17 | `onSshConnectionClosed` | `ssh:connection-closed` | locationId string |
| P18 | `onAgentMessage` | `agent:on-message:${agentId}` | Agent message (unknown) |
| P19 | `onAgentsUpdated` | `agent:agents-updated` | locationId string, agents unknown[] |
| P20 | `onClaveFileChanged` | `clave:file-changed` | filePath string |
| P21 | (implicit via `ipcRenderer.send` in `session:save-discussion/save-plan`) | -- | (response via invoke) |

**Correction on P21:** All 21 push patterns are via `createIpcListener`. The implicit listeners from invoke are handled by Electron's internal response mechanism, not via custom channels. Total distinct push channel patterns: **20** (P21 is not a real push pattern -- `session:save-discussion` and `session:save-plan` are invoke channels).
