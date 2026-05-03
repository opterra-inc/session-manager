# Finding NET-02: Credential Storage Audit -- safeStorage Scope Limited to SSH Passwords, OpenClaw Token Plaintext

## 1. Executive Summary

Clave uses Electron's `safeStorage` API (backed by macOS Keychain) to encrypt SSH passwords ONLY. All other sensitive data -- including the OpenClaw authentication token, SSH `privateKeyPath` filesystem references, connection metadata (host, port, username), and UI preferences -- is stored as plaintext in user-readable JSON files within the Electron `userData` directory or in the renderer's `localStorage`. The most significant gap is the OpenClaw token in `locations.json`, which is an authentication credential stored without encryption alongside encrypted SSH passwords in a separate file, creating a false sense of comprehensive credential protection. Combined with the `clave:read-file` exfiltration channel documented in Phase 2 (RCE-04), any renderer compromise can extract plaintext tokens directly. Severity: **HIGH (1.5x multiplier)** for the plaintext OpenClaw token; LOW for other storage mechanisms.

---

## 2. Complete Credential Inventory

| # | Storage Location | Data Stored | Encryption | Sensitivity | Access Control |
|---|-----------------|-------------|------------|-------------|---------------|
| 1 | `locations-credentials.json` (userData) | SSH passwords only | `electron.safeStorage` -> macOS Keychain (base64-encoded encrypted blobs) | HIGH | OS user-level file permissions; encryption tied to OS login keychain |
| 2 | `locations.json` (userData) | Location[] array: host, port, username, authMethod, **privateKeyPath**, **openclawToken**, openclawPort, openclawVersion, autoConnect, name, type | **NONE -- plaintext JSON** | HIGH (openclawToken), MEDIUM (privateKeyPath, host/user), LOW (other fields) | OS user-level file permissions only |
| 3 | `localStorage` (renderer) | clave-theme, clave-app-icon, clave-git-view-mode, clave-pinned-groups, clave-user-profile, feature flags, update-dismissed-version | **NONE -- plaintext** | LOW-MEDIUM | Accessible to any code running in renderer context (XSS) |
| 4 | `clave-preferences.json` (userData) | App icon preference | **NONE -- plaintext JSON** | LOW | OS user-level file permissions |
| 5 | `board.json` (userData) | Task board data (cards, columns) | **NONE -- plaintext JSON** | LOW-MEDIUM (may contain project names/notes) | OS user-level file permissions |
| 6 | `journal/` directory (userData) | Daily journal entries, archives | **NONE -- plaintext JSON** | LOW-MEDIUM (user-authored text) | OS user-level file permissions |

---

## 3. Detailed Storage Analysis

### 3a. safeStorage -- Encrypted SSH Passwords (locations-credentials.json)

**File:** `locations-credentials.json` in `app.getPath('userData')`

**Encryption flow:**

```typescript
// src/main/location-manager.ts:49-53 -- Encryption at write time
if (password) {
  const credentials = this.loadCredentials()
  const encrypted = safeStorage.encryptString(password)           // LINE 51 -- Encrypt via OS keychain
  credentials[newLocation.id] = { password: encrypted.toString('base64') }  // LINE 52 -- Store as base64
  this.saveCredentials(credentials)                               // LINE 53 -- Write to disk
}
```

**Decryption flow:**

```typescript
// src/main/location-manager.ts:106-113 -- Decryption at read time
if (cred?.password) {
  try {
    const decrypted = safeStorage.decryptString(Buffer.from(cred.password, 'base64'))  // LINE 108
    config.password = decrypted                                    // LINE 109 -- Plaintext in memory
  } catch {
    // Password decryption failed, return config without password   // LINE 111
  }
}
```

**What IS encrypted:** Only the SSH password string. The encrypted blob is stored as a base64 string in `locations-credentials.json`.

**What is NOT encrypted:** Everything else -- see `locations.json` below.

**File format:**
```json
{
  "location-uuid-1": { "password": "base64-encoded-encrypted-blob" },
  "location-uuid-2": { "password": "base64-encoded-encrypted-blob" }
}
```

**Credential lifecycle:**
- **Created:** `addLocation()` at `location-manager.ts:39-57` -- password encrypted immediately before disk write
- **Read:** `getCredentials()` at `location-manager.ts:89-116` -- decrypted on-demand, plaintext held in memory only for SSH connection duration
- **Deleted:** `removeLocation()` at `location-manager.ts:75-87` -- `delete credentials[id]` removes the encrypted blob

### 3b. locations.json -- Plaintext Location Data Including OpenClaw Token

**File:** `locations.json` in `app.getPath('userData')`

**File path construction:**
```typescript
// src/main/location-manager.ts:25
this.locationsPath = path.join(app.getPath('userData'), 'locations.json')
```

**Data structure** (from `src/shared/remote-types.ts:3-20`):

```typescript
export interface Location {
  id: string
  name: string
  type: 'local' | 'remote'
  host?: string              // SSH hostname -- PLAINTEXT
  port?: number              // SSH port -- PLAINTEXT
  username?: string          // SSH username -- PLAINTEXT
  authMethod?: 'key' | 'password' | 'agent'
  privateKeyPath?: string    // Filesystem path to SSH private key -- PLAINTEXT
  autoConnect?: boolean
  status: LocationStatus
  lastConnectedAt?: number
  openclawVersion?: string
  openclawPort?: number
  openclawToken?: string     // OpenClaw auth token -- PLAINTEXT (CRITICAL GAP)
}
```

**Critical finding: `openclawToken` stored as plaintext**

The `openclawToken` field is an authentication credential that grants `operator.admin` access to the OpenClaw gateway (documented in NET-01). It is stored as a plain string in the same JSON file that holds non-sensitive metadata like `name` and `type`.

**Write path:**
```
RENDERER: locationUpdate(id, { openclawToken, openclawPort })

IPC HANDLER (location-handlers.ts:14):
  locationManager.updateLocation(id, updates)

LOCATION MANAGER (location-manager.ts:59-72):
  updateLocation(id: string, updates: Partial<Location>): Location {
    locations[index] = { ...locations[index], ...updates, id }   // LINE 70 -- token merged into Location
    this.saveLocations(locations)                                 // LINE 71 -- written to disk
  }

  private saveLocations(locations: Location[]): void {
    fs.writeFileSync(this.locationsPath, JSON.stringify(locations, null, 2), 'utf-8')  // LINE 130
    // ^-- Plaintext JSON with pretty-printing, trivially human-readable
  }
```

The token flows from `location-handlers.ts:47` (extracted from remote server via SSH) through the renderer (IPC response), back to `location-handlers.ts:14` (update call), and into `locations.json` as plaintext. At no point is encryption applied.

**Contrast with SSH passwords:** SSH passwords go through `safeStorage.encryptString()` and are stored in a SEPARATE file (`locations-credentials.json`). The OpenClaw token, despite being equally sensitive (it grants admin access to a remote gateway), receives no such protection.

**File on disk (example):**
```json
[
  {
    "id": "abc-123",
    "name": "Production Server",
    "type": "remote",
    "host": "10.0.1.50",
    "port": 22,
    "username": "deploy",
    "authMethod": "key",
    "privateKeyPath": "/Users/alice/.ssh/id_ed25519",
    "openclawToken": "oc_live_abc123def456...",
    "openclawPort": 18789,
    "status": "disconnected"
  }
]
```

Any process running under the user's OS account can read this file and obtain the OpenClaw token, SSH connection details, and the path to the user's SSH private key.

### 3c. localStorage -- Renderer-Side Storage

**Accessible to:** Any JavaScript code running in the renderer context. If XSS is achieved (multiple vectors documented in Phases 1-2), all `localStorage` data is immediately readable.

| Key | Data | Sensitivity | XSS Impact |
|-----|------|-------------|------------|
| `clave-theme` | `'dark'` / `'light'` / `'coffee'` | LOW | Theme preference leakage -- negligible |
| `clave-app-icon` | `'dark'` / `'light'` / `'claude'` | LOW | UI preference -- negligible |
| `clave-git-view-mode` | Git panel display mode | LOW | UI state -- negligible |
| `clave-pinned-groups` | Workspace definitions (project names, paths, session configs) | MEDIUM | Reveals project structure, file paths, and workspace organization |
| `clave-user-profile` | User display name and/or email | MEDIUM | PII exposure -- email address, display name |
| `clave-ai-assistant-enabled` | Feature flag boolean | LOW | Feature state -- negligible |
| `clave-ai-summaries-enabled` | Feature flag boolean | LOW | Feature state -- negligible |
| `clave-work-tracker-enabled` | Feature flag boolean | LOW | Feature state -- negligible |
| `update-dismissed-version` | Version string | LOW | Update state -- negligible |

**Assessment:** Most `localStorage` data is low-sensitivity UI preferences. The `clave-pinned-groups` and `clave-user-profile` keys are the most sensitive, containing project structure information and user PII respectively. However, given that XSS in this application already grants access to T1 IPC channels (arbitrary file read/write, process spawn, SSH exec), the additional exposure from `localStorage` is marginal.

### 3d. Other userData JSON Files

| File | Data | Sensitivity | Security Concern |
|------|------|-------------|-----------------|
| `clave-preferences.json` | App icon, display preferences | LOW | No credentials or sensitive data |
| `board.json` | Task board cards with titles and descriptions | LOW-MEDIUM | May contain project-specific notes but no credentials |
| `journal/*.json` | Daily journal entries and archives | LOW-MEDIUM | User-authored text; no credentials unless user writes them in journal entries |

None of these files contain authentication credentials, tokens, or keys. The security concern is limited to information disclosure of user-authored content.

---

## 4. safeStorage Platform Analysis

### macOS (Primary Platform)

**Backend:** macOS Keychain (hardware-backed when Secure Enclave available on Apple Silicon).

**Availability check:**
```typescript
// Not explicitly called in location-manager.ts before use
// safeStorage.encryptString() is called directly at line 51
```

**Critical observation:** `location-manager.ts` does NOT call `safeStorage.isEncryptionAvailable()` before attempting encryption. The Electron documentation states:

> "On Linux, returns true if the app has emitted the ready event and the secret key is available. On MacOS, returns true if Keychain is available. On Windows, returns true once the app has emitted the ready event."

If `safeStorage` is unavailable (no Keychain access, locked keychain, etc.):
- `safeStorage.encryptString()` will throw an error
- The `addLocation()` method has no try/catch around the encryption call at lines 49-53
- This would cause the entire `location:add` IPC handler to reject
- **The password would NOT be stored at all** (neither encrypted nor plaintext) -- this is fail-closed behavior
- However, the user would see a generic error with no explanation about keychain unavailability

**Decryption failure handling:**
```typescript
// src/main/location-manager.ts:110-112
} catch {
  // Password decryption failed, return config without password
}
```

If decryption fails (e.g., different user logged in, keychain reset), the config is returned WITHOUT the password. This is safe -- the connection would fail due to missing authentication rather than exposing credentials.

### Linux Fallback (Documented Limitation)

Clave is macOS-primary but the Electron app supports Linux packaging (AppImage, snap, deb as listed in `electron-builder.yml`). On Linux:

- `safeStorage` uses `libsecret` / `gnome-keyring` if available
- If no keyring daemon is running (e.g., headless server, minimal desktop), `libsecret` may store secrets in a plaintext fallback file
- The `safeStorage.isEncryptionAvailable()` check is not performed, so the code would attempt encryption regardless
- If encryption fails, the password is not stored (fail-closed), but the user receives no guidance about installing a keyring daemon

**Risk on Linux:** If `libsecret` silently falls back to plaintext storage, SSH passwords that were intended to be encrypted could end up as plaintext on disk. This is a platform-specific risk that Clave does not mitigate or document.

### Windows (Secondary Platform)

On Windows, `safeStorage` uses DPAPI (Data Protection API), which ties encryption to the Windows user profile. This is generally reliable and does not have the Linux fallback concern.

---

## 5. SSH Key File Handling

### privateKeyPath Storage

The `privateKeyPath` field is stored as a filesystem path string in `locations.json`:

```typescript
// src/shared/remote-types.ts:13
privateKeyPath?: string    // e.g., "/Users/alice/.ssh/id_ed25519"
```

**What is stored:** The path to the key file, NOT the key material itself.

**What is NOT stored:** The actual private key content. The key is read at connection time only.

### Key Material Reading

```typescript
// src/main/ssh-manager.ts:58-59
case 'key':
  if (config.privateKeyPath) {
    connectOptions.privateKey = readFileSync(config.privateKeyPath)  // LINE 59
  }
```

**Observations:**
1. `readFileSync()` reads the entire private key file into memory as a Buffer
2. The key material is passed to the `ssh2` `Client.connect()` options
3. The `ssh2` library holds the key in memory for the duration of the connection
4. After `connect()` returns, the `connectOptions` object goes out of scope but the `ssh2` client retains an internal reference to the key material
5. When `disconnect()` is called, the client is ended and eventually garbage collected -- but JavaScript does not provide deterministic memory clearing

### File Permission Checking

**Does Clave check permissions on the SSH key file?** NO.

The `readFileSync()` at `ssh-manager.ts:59` reads the file with no prior permission check. Standard SSH clients (e.g., OpenSSH) refuse to use a private key if the file permissions are too permissive (e.g., world-readable). Clave performs no such check.

| Check | OpenSSH | Clave |
|-------|---------|-------|
| File exists | YES (error if not) | YES (readFileSync throws) |
| File permissions (0600/0400) | YES (refuses if too open) | NO |
| File ownership | YES (refuses if wrong owner) | NO |
| Symlink resolution | YES (resolves before check) | NO |

**Risk:** If the user's SSH key file has overly permissive permissions (e.g., `0644`), Clave will silently use it without warning. This is not a vulnerability introduced by Clave -- the key file's permissions are the user's responsibility -- but it represents a missed defense-in-depth opportunity.

### Cross-Reference: privateKeyPath Latent Vulnerability

Phase 2 finding RCE-02 documented `privateKeyPath` as a LATENT vulnerability: the `getCredentials()` method at `location-manager.ts:89-116` constructs an `SSHConnectionConfig` that does NOT include the `privateKeyPath` field:

```typescript
// src/main/location-manager.ts:99-105
const config: SSHConnectionConfig = {
  host: location.host ?? '',
  port: location.port ?? 22,
  username: location.username ?? '',
  authMethod: location.authMethod ?? 'key'
  // NOTE: privateKeyPath is NOT copied from location to config
}
```

However, `ssh-manager.ts:58-59` reads `config.privateKeyPath`, which is `undefined` since `getCredentials()` omits it. This means the `readFileSync(config.privateKeyPath)` at line 59 is currently DEAD CODE for connections initiated through the normal `getCredentials()` flow.

**The path field is still stored in `locations.json`** and could become live if `getCredentials()` is updated to include it. The stored path is user-controlled input (provided via the renderer's AddLocationDialog).

---

## 6. Token Lifecycle Analysis

### OpenClaw Token -- Full Lifecycle

| Stage | Location | Encryption | Duration |
|-------|----------|-----------|----------|
| **Creation** | Remote server (`~/.openclaw/openclaw.json`) | N/A (remote file) | Persistent on remote |
| **Extraction** | SSH exec: `cat ~/.openclaw/openclaw.json` | SSH transport (encrypted) | Momentary |
| **Transit to renderer** | IPC response from `location:test-connection` | None (in-process IPC) | Momentary |
| **Transit back to main** | IPC call to `location:update` | None (in-process IPC) | Momentary |
| **Storage** | `locations.json` in userData | **NONE -- plaintext** | **Persistent until location removed** |
| **In-memory** | `Location` object in `locationManager.getLocations()` | None (JavaScript object) | App lifetime |
| **Usage** | `openclawClient.connect(id, wsUrl, token)` | **ws:// plaintext** (see NET-01) | Each connection attempt |
| **Reconnection** | Same token resent via `scheduleReconnect()` | **ws:// plaintext** (see NET-01) | Every 1-30 seconds during reconnect |
| **Deletion** | `locationManager.removeLocation(id)` | N/A | Removed from `locations.json` |

### Deletion Verification

When a location is removed:

```typescript
// src/main/location-manager.ts:75-87
removeLocation(id: string): void {
  if (id === 'local') {
    throw new Error('Cannot remove the local location')
  }
  const locations = this.getLocations().filter((l) => l.id !== 'local')
  const filtered = locations.filter((l) => l.id !== id)   // LINE 81 -- Location (with token) removed
  this.saveLocations(filtered)                              // LINE 82 -- New file written without the token

  const credentials = this.loadCredentials()
  delete credentials[id]                                    // LINE 85 -- Encrypted password also removed
  this.saveCredentials(credentials)                         // LINE 86 -- Credentials file rewritten
}
```

**Token deletion is effective:** When `saveLocations()` rewrites `locations.json`, the entire file is overwritten with the filtered array that no longer contains the removed location's token. The old file content (including the plaintext token) is overwritten on disk.

**Caveat:** `fs.writeFileSync()` does not perform secure deletion (zeroing, multiple overwrites). The old file content may remain recoverable from disk sectors until overwritten by subsequent disk activity. This is a minor concern -- if an attacker has disk-level access, they likely have other attack paths.

### Exposure Window

The plaintext token in `locations.json` persists from the moment the user completes `location:test-connection` (which triggers `location:update` with the token) until the user explicitly removes the location. There is no token expiry, rotation, or automatic cleanup.

---

## 7. Cross-Reference with Phase 2 Findings

### clave:read-file Can Read locations.json

Phase 2 finding RCE-04 documented `clave:read-file` as an unrestricted file read channel. The credential files are readable:

**Chain: XSS -> locations.json -> OpenClaw token theft**

```
1. Attacker achieves XSS in renderer
2. XSS calls: window.electronAPI.readClaveFile(
     app.getPath('userData') + '/locations.json'
   )
   NOTE: userData path obtainable via window.electronAPI.getUserDataPath()
         (channel: 'app:get-user-data-path', T3 channel, returns the exact path)
3. clave:read-file returns the contents of locations.json
   CAVEAT: clave:read-file calls JSON.parse() after readFileSync, so the file
   must be valid JSON -- locations.json IS valid JSON
4. Attacker extracts openclawToken field from the parsed Location objects
5. Attacker now has:
   - OpenClaw auth token (operator.admin scope)
   - Gateway host and port (from host + openclawPort fields)
   - SSH host, port, and username (from host, port, username fields)
   - Path to SSH private key (from privateKeyPath field)
```

### clave:read-image Can Exfiltrate Credential Files as Base64

`clave:read-image` reads any file as binary and returns base64. This works on both `locations.json` (plaintext JSON) and `locations-credentials.json` (encrypted blobs):

```
1. XSS calls: window.electronAPI.readImageFile(
     '/Users/victim/Library/Application Support/com.clave.app/locations.json'
   )
2. Returns base64-encoded file content
3. Attacker decodes base64 -> full plaintext locations.json with tokens
```

For `locations-credentials.json`, the attacker gets base64-encoded encrypted blobs. These cannot be decrypted without the OS keychain -- but having the encrypted data is still a concern if keychain access is later compromised.

### Combined Exfiltration Scenario

```
XSS in renderer
  |
  |-- (1) Read locations.json via clave:read-file
  |       -> Extract openclawToken (plaintext)
  |       -> Extract host + port (SSH and OpenClaw connection details)
  |       -> Extract privateKeyPath (filesystem path to SSH key)
  |
  |-- (2) Read SSH private key via clave:read-image
  |       readImageFile(location.privateKeyPath)
  |       -> Extract private key as base64 (if privateKeyPath is populated)
  |       NOTE: Currently latent -- getCredentials() omits privateKeyPath,
  |             but the path IS stored in locations.json
  |
  |-- (3) Connect to OpenClaw gateway with stolen token
  |       -> Full admin access to remote agents and sessions
  |
  |-- (4) SSH into remote server with stolen credentials
  |       -> Username from locations.json
  |       -> Private key from clave:read-image of privateKeyPath
  |       -> Host and port from locations.json
  |
  v
  Complete remote machine compromise from a single XSS in the renderer
```

---

## 8. Severity Rating

### Per-Component Rating

| Component | Base Severity | Multiplier | Final | Rationale |
|-----------|--------------|-----------|-------|-----------|
| Plaintext OpenClaw token in locations.json | HIGH | 1.5x | **HIGH (1.5x)** | Authentication credential (operator.admin scope) stored without encryption; readable by any local process or via clave:read-file XSS chain |
| safeStorage SSH passwords | LOW | 1.5x | LOW (1.5x) | Appropriately encrypted via OS keychain; fail-closed on decryption failure |
| privateKeyPath stored in locations.json | MEDIUM | 1.5x | MEDIUM (1.5x) | Not the key material itself, but reveals key file location; combined with clave:read-image creates exfiltration path |
| localStorage (user profile) | LOW | 1.5x | LOW (1.5x) | PII exposure (name/email) via XSS, but XSS already grants far greater access |
| localStorage (preferences) | INFORMATIONAL | N/A | INFORMATIONAL | UI preferences; no security impact |
| Other userData JSON files | LOW | N/A | LOW | No credentials; user-authored content only |

### Overall Credential Storage Rating

**Overall: HIGH (1.5x)** -- driven by the plaintext OpenClaw token in `locations.json`. The safeStorage implementation for SSH passwords is appropriate, but the inconsistent treatment (encrypting passwords while leaving tokens plaintext) creates a gap that is immediately exploitable via the Phase 2 file read channels.

### CVSS v3.1 Estimate (Plaintext Token Storage)

**Vector:** `AV:L/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:N`

| Metric | Value | Justification |
|--------|-------|---------------|
| Attack Vector (AV) | Local (L) | File access requires local OS account OR renderer XSS (via IPC) |
| Attack Complexity (AC) | Low (L) | File is plaintext JSON; no obstacles to reading |
| Privileges Required (PR) | Low (L) | Any process with user-level access can read; XSS requires initial injection |
| User Interaction (UI) | None (N) | No user action needed to read stored credentials |
| Scope (S) | Changed (C) | Compromise extends from local file to remote OpenClaw gateway |
| Confidentiality (C) | High (H) | Auth token with admin scope exposed |
| Integrity (I) | High (H) | Stolen token enables gateway manipulation |
| Availability (A) | None (N) | No direct availability impact |

**Estimated CVSS Score: 8.4 (High)**

---

## 9. Remediation Guidance

### Priority 1: Encrypt OpenClaw Token via safeStorage

Apply the same `safeStorage.encryptString()` / `decryptString()` pattern already used for SSH passwords:

```typescript
// In location-manager.ts -- proposed addLocation/updateLocation change
if (updates.openclawToken) {
  const credentials = this.loadCredentials()
  const encrypted = safeStorage.encryptString(updates.openclawToken)
  credentials[id].openclawToken = encrypted.toString('base64')
  this.saveCredentials(credentials)
  delete updates.openclawToken  // Don't store plaintext in locations.json
}
```

This would move the OpenClaw token from `locations.json` (plaintext) to `locations-credentials.json` (encrypted), achieving parity with SSH password storage.

### Priority 2: Add safeStorage Availability Check

```typescript
if (!safeStorage.isEncryptionAvailable()) {
  console.warn('[location-manager] safeStorage encryption not available')
  // Either: refuse to store the credential
  // Or: warn the user that credentials will be stored less securely
}
```

### Priority 3: Check SSH Key File Permissions

Before reading the private key at `ssh-manager.ts:59`, verify file permissions:

```typescript
import { statSync } from 'fs'

if (config.privateKeyPath) {
  const stat = statSync(config.privateKeyPath)
  const mode = stat.mode & 0o777
  if (mode & 0o077) {  // Group or other has any access
    console.warn(`[ssh] Private key ${config.privateKeyPath} has permissions ${mode.toString(8)} -- should be 0600`)
  }
  connectOptions.privateKey = readFileSync(config.privateKeyPath)
}
```

### Priority 4: Review location:list Data Exposure

The `location:list` IPC handler at `location-handlers.ts:8` returns the full `Location[]` array to the renderer:

```typescript
ipcMain.handle('location:list', () => locationManager.getLocations())
```

This returns `openclawToken` to the renderer for every location. Consider stripping sensitive fields before returning:

```typescript
ipcMain.handle('location:list', () => {
  return locationManager.getLocations().map(({ openclawToken, ...loc }) => loc)
})
```

The token should only be read from storage when `agent:connect` is called, not exposed to the renderer on every list request.

### Priority 5: Document Linux safeStorage Limitations

Add documentation or a runtime check warning Linux users that `safeStorage` may fall back to plaintext if no keyring daemon is available.

---

## References

### Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `src/main/location-manager.ts` | 1-147 (all) | safeStorage encryption, locations.json persistence, credential loading |
| `src/main/ssh-manager.ts` | 56-59 | privateKeyPath reading with readFileSync, no permission check |
| `src/main/ipc-handlers/location-handlers.ts` | 1-69 (all) | Credential flow from renderer to storage, token extraction via SSH |
| `src/shared/remote-types.ts` | 1-20 | Location interface with all stored fields |
| `src/renderer/src/store/location-store.ts` | 1-47 (all) | Renderer-side location state management |
| `src/preload/index.ts` | location:* wrappers | IPC bridge for location operations |

### Phase Cross-References

| Document | Relevant Finding |
|----------|-----------------|
| Phase 1: 01-SANDBOX-ANALYSIS.md | 1.5x severity multiplier framework; XSS -> all IPC channels |
| Phase 1: 01-IPC-INVENTORY.md | location:list (T2), location:add (T2), location:update (T2) channel documentation |
| Phase 2: 02-FINDING-RCE-02-ssh-injection.md | privateKeyPath as latent vulnerability (getCredentials omits field) |
| Phase 2: 02-FINDING-RCE-04-file-handlers.md | clave:read-file / clave:read-image unrestricted file access enabling credential theft |
| Phase 3: 03-FINDING-NET-01-openclaw-websocket.md | Plaintext token used over ws:// transport, amplifying at-rest exposure |

---

*Finding: NET-02*
*Phase: 03-data-exposure-network*
*Audited: 2026-05-03*
