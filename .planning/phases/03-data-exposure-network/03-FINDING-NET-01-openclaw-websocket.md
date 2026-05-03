# Finding NET-01: OpenClaw WebSocket Transport Audit -- Plaintext ws:// with Cleartext Token and Zero Message Validation

## 1. Executive Summary

Clave's OpenClaw WebSocket client (`src/main/openclaw-client.ts`) connects to remote OpenClaw gateways exclusively over plaintext `ws://` transport -- no `wss://` (TLS) option exists anywhere in the codebase. During the connection handshake, the OpenClaw authentication token is transmitted in a JSON body (`{ auth: { token } }`) over this unencrypted channel, exposing the credential to any network observer. Received messages from the gateway undergo zero schema validation -- the client performs only `JSON.parse()` with no type checking, field whitelisting, or bounds validation before processing messages and forwarding data to the renderer. The exponential backoff reconnection loop (1s to 30s max) resends the same token on every reconnect attempt, amplifying the interception window. Combined with the `sandbox: false` configuration from Phase 1, this finding is rated **HIGH (1.5x multiplier)**.

---

## 2. WebSocket Connection Chain Trace

### 2a. Connection Initiation

The connection chain begins in the renderer when the user connects to a remote location's agent system:

```
RENDERER
  useLocationStore / agent panel UI
    -> window.electronAPI.agentConnect(locationId)

PRELOAD (src/preload/index.ts)
  agentConnect: (locationId: string) =>
    ipcRenderer.invoke('agent:connect', locationId)

IPC HANDLER (src/main/ipc-handlers/agent-handlers.ts:26-31)
  ipcMain.handle('agent:connect', async (_event, locationId: string) => {
    const loc = locationManager.getLocations().find((l) => l.id === locationId)
    if (!loc?.host || !loc.openclawPort) throw new Error('Location not configured for agents')
    const wsUrl = `ws://${loc.host}:${loc.openclawPort}`   // LINE 29 -- ALWAYS ws://, NEVER wss://
    await openclawClient.connect(locationId, wsUrl, loc.openclawToken)
  })
```

**Critical observation:** The WebSocket URL is constructed at `agent-handlers.ts:29` as a hardcoded `ws://` scheme. There is no configuration option, environment variable, or code path that would produce a `wss://` URL. The scheme is a string literal template.

The `loc.openclawToken` is read directly from the `Location` object, which stores it as plaintext in `locations.json` (cross-reference: NET-02).

### 2b. WebSocket Creation

```typescript
// src/main/openclaw-client.ts:48
const ws = new WebSocket(wsUrl)
```

The `WebSocket` constructor from the `ws` package (v8.19.0) receives the `ws://` URL with no TLS configuration. The `ws` library does support `wss://` connections with TLS options, but Clave never passes a `wss://` URL or any TLS configuration object.

**No TLS option exists in the `connect()` method signature:**
```typescript
// src/main/openclaw-client.ts:43
async connect(locationId: string, wsUrl: string, token?: string): Promise<void>
```

The `wsUrl` parameter is a plain string with no validation or scheme enforcement. The caller (`agent-handlers.ts:29`) always provides `ws://`.

### 2c. Authentication Handshake

After the WebSocket connection opens, the client waits for a `connect.challenge` event from the gateway:

```typescript
// src/main/openclaw-client.ts:230-249
if (event === 'connect.challenge') {
  const payload = parsed.payload as { nonce?: string }
  const nonce = payload?.nonce
  if (!nonce) return

  this.request(locationId, 'connect', {
    minProtocol: 3,
    maxProtocol: 3,
    client: {
      id: 'gateway-client',
      displayName: 'Clave',
      version: '1.14.0',        // LINE 242 -- hardcoded, see Section 6
      platform: process.platform,
      mode: 'backend'
    },
    caps: [],
    auth: entry.token ? { token: entry.token } : undefined,  // LINE 247 -- TOKEN IN PLAINTEXT JSON
    role: 'operator',
    scopes: ['operator.admin']
  })
```

**Token transmission mechanism:** The auth token is placed inside the `auth` field of a JSON object, which is serialized via `JSON.stringify()` and sent through the `request()` method:

```typescript
// src/main/openclaw-client.ts:196-200
const frame = { type: 'req', id, method, params }
return new Promise((resolve, reject) => {
  entry.pending.set(id, { resolve, reject, expectFinal: opts?.expectFinal })
  entry.ws.send(JSON.stringify(frame))   // Token sent as cleartext JSON over ws://
```

The token is NOT in HTTP headers, URL parameters, or a binary protocol -- it is embedded in a JSON message body sent over the plaintext WebSocket. While this avoids URL-logged exposure (no `?token=` in query strings), the transport layer provides zero confidentiality.

**Requested scopes:** The client requests `['operator.admin']` scope, which is the highest privilege level. A captured token with admin scope grants full control over the OpenClaw gateway.

### 2d. Message Handling

The `handleMessage()` method at `openclaw-client.ts:213-347` processes all received WebSocket messages:

```typescript
// src/main/openclaw-client.ts:219-224
let parsed: Record<string, unknown>
try {
  parsed = JSON.parse(data.toString())
} catch {
  return
}
```

After JSON parsing, the method routes based on `parsed.type`:

1. **Event frames** (`type === 'event'`): Routed by `parsed.event` string. Processes `connect.challenge`, `tick`, `agent`, and `health` events.
2. **Response frames** (`type === 'res'`): Matched by `parsed.id` against pending requests.

**No schema validation occurs at any point.** The message structure is accessed via type assertions (`parsed.payload as { ... }`), not runtime validation.

---

## 3. Received Data Validation Assessment

### JSON Parse Only -- No Schema Validation

The ONLY validation on received messages is `JSON.parse()`. If the data is valid JSON, it is processed. The following validation gaps exist:

| Validation Check | Present? | Detail |
|-----------------|----------|--------|
| JSON parse | YES | `JSON.parse(data.toString())` at line 221 |
| Message type whitelist | NO | `parsed.type` checked against `'event'` and `'res'` via `if` chains, but unknown types silently ignored (no reject/log) |
| Event name whitelist | NO | `parsed.event` checked against known strings (`connect.challenge`, `tick`, `agent`, `health`), unknown events silently fall through |
| Payload field validation | NO | All payloads accessed via `as` type assertions -- no runtime type checking |
| Payload bounds checking | NO | No size limits, string length limits, or array length limits on received data |
| Payload content sanitization | NO | String content from payloads forwarded to callbacks without sanitization |

### Data Flow to Renderer

Received agent messages reach the renderer through callback chains:

```
openclaw-client.ts handleMessage()
  -> parsed.payload (unvalidated) cast to typed shape
  -> ChatMessage object constructed with unvalidated fields
  -> messageCallbacks fired
  -> agent-handlers.ts onMessage callback
  -> win.webContents.send(`agent:on-message:${message.agentId}`, message)
  -> Renderer receives unvalidated message data
```

At `openclaw-client.ts:285-301`, agent streaming events construct `ChatMessage` objects from unvalidated payload fields:

```typescript
const p = parsed.payload as {
  stream?: string
  data?: { text?: string; delta?: string; phase?: string }
  sessionKey?: string
  runId?: string
}
if (p?.stream === 'assistant' && p.data?.text) {
  const parts = p.sessionKey?.split(':')
  const agentId = parts?.[1]                    // Unvalidated string extraction
  if (agentId) {
    const message: ChatMessage = {
      id: p.runId || randomUUID(),              // Unvalidated runId
      agentId,                                   // Unvalidated agentId
      role: 'assistant',
      content: p.data.text,                      // Unvalidated content
      timestamp: Date.now(),
      status: 'streaming'
    }
```

The `content` field -- arbitrary text from the gateway -- is forwarded to the renderer without any sanitization. If the renderer renders this content as HTML (e.g., via markdown rendering), this creates an XSS vector.

Similarly, health events at `openclaw-client.ts:308-320` construct `Agent[]` arrays from unvalidated payload data and push them to the renderer via `agentCallbacks`.

---

## 4. Reconnection Behavior -- Token Exposure Amplification

The reconnection logic at `openclaw-client.ts:371-386`:

```typescript
private scheduleReconnect(locationId: string, entry: ConnectionEntry): void {
  const delay = Math.min(
    RECONNECT_BASE_MS * Math.pow(2, entry.reconnectAttempts),  // 1s, 2s, 4s, 8s, 16s, 30s...
    RECONNECT_MAX_MS                                            // capped at 30s
  )
  entry.reconnectAttempts++

  entry.reconnectTimer = setTimeout(async () => {
    entry.reconnectTimer = null
    try {
      await this.connect(locationId, entry.wsUrl, entry.token)  // SAME token resent
    } catch {
      // connect failed — the close handler will schedule another reconnect
    }
  }, delay)
}
```

**Amplification characteristics:**

| Property | Value | Security Impact |
|----------|-------|-----------------|
| Initial delay | 1 second | Near-immediate retry exposes token again |
| Backoff | Exponential (2^n) | 1s, 2s, 4s, 8s, 16s, then caps at 30s |
| Maximum delay | 30 seconds | Steady-state: token resent every 30 seconds |
| Token rotation | None | Same token reused indefinitely across all reconnections |
| URL change | None | Same `wsUrl` (ws://) reused -- no fallback to wss:// |
| Attempt limit | None | Infinite reconnection attempts until intentional disconnect |

An attacker passively monitoring the network has repeated interception opportunities. In a long-running session with an unstable connection, the token may be transmitted dozens or hundreds of times over the plaintext channel.

The `ConnectionEntry` preserves the token at `openclaw-client.ts:52-53`:
```typescript
const entry: ConnectionEntry = {
  ws,
  wsUrl,     // Saved for reconnection -- always ws://
  token,     // Saved for reconnection -- never rotated
```

---

## 5. Token Provenance -- From Remote Server to Plaintext Storage

The OpenClaw token lifecycle begins with an SSH-based extraction from the remote server:

```
RENDERER: User clicks "Test Connection"
  -> window.electronAPI.locationTestConnection(id)

PRELOAD: ipcRenderer.invoke('location:test-connection', id)

IPC HANDLER (src/main/ipc-handlers/location-handlers.ts:24-51):
  1. locationManager.getCredentials(id)           -- Load SSH creds from safeStorage
  2. sshManager.connect(id, config)               -- Establish SSH connection
  3. sshManager.exec(id, 'cat ~/.openclaw/openclaw.json 2>/dev/null || echo "{}"')
     ^-- Token extracted from remote server via SSH (encrypted transport)
  4. const cfg = JSON.parse(cfgResult.stdout)
     openclawToken = cfg.gateway?.auth?.token      -- Token parsed from remote config
  5. return { success: true, openclawVersion, openclawPort, openclawToken }
     ^-- Token returned to renderer in IPC response

RENDERER: Stores token via locationUpdate:
  -> window.electronAPI.locationUpdate(id, { openclawToken, openclawPort })

IPC HANDLER: locationManager.updateLocation(id, updates)
  -> Writes to locations.json AS PLAINTEXT (see NET-02)
```

**Irony noted:** The token is initially extracted over SSH (encrypted transport), then stored as plaintext in `locations.json`, and finally transmitted over `ws://` (plaintext transport). The SSH security is undone by subsequent handling.

---

## 6. Version String Mismatch

At `openclaw-client.ts:242`, the client identifies itself with a hardcoded version:

```typescript
client: {
  id: 'gateway-client',
  displayName: 'Clave',
  version: '1.14.0',            // Hardcoded -- actual app version is different
  platform: process.platform,
  mode: 'backend'
}
```

**Security implications:**
- If the OpenClaw gateway implements version-based security policies (e.g., requiring minimum client version for certain features or enforcing protocol changes), the hardcoded `1.14.0` would bypass or fail these checks incorrectly.
- The gateway cannot make accurate security decisions based on the client's actual capabilities.
- Protocol negotiation (`minProtocol: 3, maxProtocol: 3`) is separate from the version string, so protocol evolution is handled independently. The version mismatch is primarily a trust/audit concern rather than an active exploit vector.

---

## 7. Attack Scenarios

### 7a. Scenario: Network Eavesdropper -- Token Interception and Replay

**Prerequisites:** Attacker is on the same network segment as the Clave user (e.g., shared WiFi, corporate LAN, compromised router).

**Attack chain:**

1. Attacker runs a packet sniffer (e.g., Wireshark, tcpdump) monitoring traffic on the network.
2. Clave user connects to a remote OpenClaw gateway via `agent:connect`.
3. `agent-handlers.ts:29` constructs `ws://${loc.host}:${loc.openclawPort}` -- plaintext WebSocket.
4. TCP connection is established in the clear.
5. Gateway sends `connect.challenge` event.
6. Clave sends `request('connect', { auth: { token: "abc123..." } })` -- the full token is visible in the TCP stream.
7. Attacker captures the JSON frame containing the token.
8. Attacker replays the token to the same OpenClaw gateway with `operator.admin` scope.
9. Attacker now has full administrative access to the OpenClaw gateway.

**Exposure amplification:** If the connection is unstable, the reconnection loop (Section 4) resends the token every 1-30 seconds, providing the attacker with multiple capture opportunities even if the initial handshake was missed.

**Impact:** Full OpenClaw gateway compromise. The `operator.admin` scope grants control over all agents, sessions, and operations on the remote machine.

### 7b. Scenario: Man-in-the-Middle -- Message Injection

**Prerequisites:** Attacker can intercept and modify network traffic (ARP spoofing, DNS hijacking, compromised gateway/router).

**Attack chain:**

1. Attacker positions themselves between the Clave client and the OpenClaw gateway (MITM).
2. Clave establishes a `ws://` connection to what it believes is the gateway.
3. Attacker proxies the connection, forwarding legitimate traffic to maintain the session.
4. At any point, attacker injects a crafted WebSocket frame into the stream:

```json
{
  "type": "event",
  "event": "agent",
  "payload": {
    "stream": "assistant",
    "data": { "text": "<malicious content>" },
    "sessionKey": "agent:target-agent-id:main"
  }
}
```

5. `handleMessage()` at `openclaw-client.ts:278-303` processes this frame -- zero validation on the payload.
6. A `ChatMessage` is constructed with the attacker's content and forwarded to the renderer via IPC.
7. The renderer displays the attacker-controlled content. If this content is rendered via markdown/HTML, XSS may be achievable.

**Alternative injection:** The attacker could inject a `health` event with modified agent data, causing the renderer to display fake agents or redirect operations to attacker-controlled endpoints.

**Impact:** Data integrity compromise. The attacker can inject arbitrary content into the agent communication stream, potentially triggering XSS in the renderer or misleading the user with fabricated agent responses.

---

## 8. Cross-Reference with Phase 2 Findings

### Combined Attack Chain: Phase 2 Exfiltration + Phase 3 Network Exposure

Phase 2 finding RCE-04 documented `clave:read-image` as a universal file exfiltration channel -- it reads any file as binary and returns base64-encoded content with zero path validation. Combined with the OpenClaw network findings:

**Chain A: Credential theft via file read + network access**
1. Attacker achieves XSS in the renderer (multiple vectors documented in Phase 2).
2. XSS calls `window.electronAPI.readClaveFile()` targeting `locations.json` in the userData directory.
3. `locations.json` contains the plaintext `openclawToken` field (documented in NET-02).
4. Attacker now has the OpenClaw auth token and the `host:port` of the gateway.
5. Attacker connects directly to the OpenClaw gateway with the stolen token, bypassing Clave entirely.

**Chain B: Compromised OpenClaw connection + local file exfiltration**
1. Attacker performs MITM on the `ws://` connection (Scenario 7b).
2. Attacker injects messages that, when rendered, trigger XSS in the Clave renderer.
3. XSS payload calls `window.electronAPI.readImageFile(targetPath)` to read sensitive local files.
4. File contents (base64) exfiltrated back through the OpenClaw WebSocket or any other channel.

**Chain C: Token interception + agent impersonation**
1. Attacker intercepts the OpenClaw token from the `ws://` stream (Scenario 7a).
2. Attacker connects to the gateway as an operator with `operator.admin` scope.
3. Attacker sends commands to agents on the remote machine, executing arbitrary code under the agent's identity.
4. This extends the impact from the Clave user's local machine to every machine connected via OpenClaw.

These chains demonstrate that the `ws://` transport vulnerability and the `clave:read-image` exfiltration channel create a bidirectional attack amplification path.

---

## 9. Severity Rating

### Base Assessment

| Factor | Assessment |
|--------|-----------|
| **Vulnerability class** | Information Disclosure (CWE-319: Cleartext Transmission of Sensitive Information) |
| **Auth credential exposure** | YES -- OpenClaw auth token transmitted in cleartext JSON over ws:// |
| **Data validation** | NONE -- zero schema validation on received WebSocket messages |
| **Reconnection amplification** | YES -- infinite reconnect loop resends same token every 1-30 seconds |
| **Scope of compromise** | Full OpenClaw gateway access with `operator.admin` scope |

### Severity with Multiplier

| Component | Rating | Rationale |
|-----------|--------|-----------|
| Base severity | HIGH | Plaintext transmission of authentication credentials with admin scope |
| Multiplier | 1.5x | `sandbox: false` per Phase 1 framework -- XSS in renderer can trigger agent:connect, exposing tokens |
| **Final severity** | **HIGH (1.5x)** | Per D-01: rated HIGH regardless of deployment context |

### CVSS v3.1 Estimate

**Vector:** `AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:L`

| Metric | Value | Justification |
|--------|-------|---------------|
| Attack Vector (AV) | Adjacent Network (A) | Attacker must be on same network segment (or control network path) |
| Attack Complexity (AC) | Low (L) | Passive sniffing sufficient; no special conditions |
| Privileges Required (PR) | None (N) | No prior authentication needed to eavesdrop |
| User Interaction (UI) | None (N) | User simply uses the feature normally |
| Scope (S) | Changed (C) | Compromise extends from Clave to OpenClaw gateway and connected agents |
| Confidentiality (C) | High (H) | Auth token exposed; full gateway access |
| Integrity (I) | High (H) | MITM can inject arbitrary messages; agent commands can be issued with stolen token |
| Availability (A) | Low (L) | Connection disruption possible but not primary impact |

**Estimated CVSS Score: 9.0 (Critical)**

Note: The CVSS score is higher than the finding rating because CVSS does not account for deployment context probability. Per D-01, the finding is rated HIGH (not Critical) as a conservative assessment that acknowledges most OpenClaw deployments are on private networks, while maintaining that the vulnerability is severe regardless of deployment context.

---

## 10. Remediation Guidance

### Priority 1: Migrate to wss:// (TLS)

Replace the hardcoded `ws://` scheme with `wss://`:

```typescript
// agent-handlers.ts -- proposed change
const wsUrl = `wss://${loc.host}:${loc.openclawPort}`
```

This requires the OpenClaw gateway to support TLS. Options:
- Gateway native TLS support
- TLS termination proxy (nginx, caddy) in front of the gateway
- SSH tunnel wrapping the WebSocket connection (already established for the initial token extraction)

### Priority 2: Validate Received Message Schemas

Add runtime schema validation for all received WebSocket messages. Example using zod:

```typescript
const EventFrameSchema = z.object({
  type: z.literal('event'),
  event: z.enum(['connect.challenge', 'tick', 'agent', 'health']),
  payload: z.unknown()
})

const ResponseFrameSchema = z.object({
  type: z.literal('res'),
  id: z.string().uuid(),
  ok: z.boolean(),
  payload: z.unknown().optional(),
  error: z.object({ message: z.string(), code: z.string() }).optional()
})
```

Reject messages that do not match expected schemas. Log rejected messages for security monitoring.

### Priority 3: Implement Token Rotation

- Generate a new token on each reconnection rather than reusing the original.
- Request the gateway to issue short-lived session tokens after initial authentication.
- Implement token expiry to limit the window of a captured token's usefulness.

### Priority 4: Fix Hardcoded Version String

Replace the hardcoded `'1.14.0'` at `openclaw-client.ts:242` with the actual application version from `app.getVersion()` or `package.json`.

---

## References

### Source Files Analyzed

| File | Lines | Relevant Content |
|------|-------|-----------------|
| `src/main/openclaw-client.ts` | 1-389 (all) | WebSocket client: connection, auth, message handling, reconnection |
| `src/main/ipc-handlers/agent-handlers.ts` | 26-31 | `agent:connect` handler constructing `ws://` URL |
| `src/main/ipc-handlers/location-handlers.ts` | 24-51 | Token extraction via SSH and return to renderer |
| `src/preload/index.ts` | agent:connect wrapper | IPC bridge for agent connection |
| `src/shared/remote-types.ts` | 1-20 | Location interface with `openclawToken` field |

### Phase Cross-References

| Document | Relevant Finding |
|----------|-----------------|
| Phase 1: 01-SANDBOX-ANALYSIS.md | 1.5x severity multiplier framework |
| Phase 1: 01-IPC-INVENTORY.md | agent:connect (T2), agent:send (T2) channel documentation |
| Phase 2: 02-FINDING-RCE-04-file-handlers.md | clave:read-image exfiltration channel for credential theft chain |

---

*Finding: NET-01*
*Phase: 03-data-exposure-network*
*Audited: 2026-05-03*
