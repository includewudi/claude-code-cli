# ANALYSIS-09-BRIDGE-REMOTE — Claude Code CLI v2.1.88

> Scope: bridge/, remote/, server/, upstreamproxy/, entrypoints/cli.tsx, utils/sessionIngressAuth.ts
> Goal: bridge/remote/network layer architecture, protocols, auth, teleport, MCP server, proxy, security model.

---

## 1. Bridge Architecture (local CLI ↔ claude.ai/code)

**Primary flows**
- **Env-based bridge (classic)**: CLI registers an environment, polls for work, acknowledges work, then spawns child sessions that connect to Claude via **session ingress** transport.
- **Env-less bridge (v2 REPL)**: CLI creates a code session, exchanges for a worker JWT + epoch, then connects via **CCR v2** transport with SSE + worker channel.

**Core components**
- `entrypoints/cli.tsx`: fast-path for `remote-control|rc|remote|sync|bridge` → loads config, checks OAuth tokens, GrowthBook gate, min version, and `policy.allow_remote_control`, then calls `bridgeMain`.
- `bridge/bridgeMain.ts`: orchestrates env-based bridge lifecycle, capacity, spawn modes, heartbeat/polling, archive/deregister.
- `bridge/replBridge.ts`: environment bridge that polls for work and launches sessions.
- `bridge/remoteBridgeCore.ts`: env-less v2 bridge that creates session and uses CCR v2 transport.
- `bridge/replBridgeTransport.ts`: transport abstraction for v1 Session-Ingress (HybridTransport) and v2 CCR (SSETransport + CCRClient).
- `bridge/sessionRunner.ts`: spawns child CLI sessions; wires stdin/stdout JSON stream, permissions, and updates access tokens.

**Spawn modes**
- Single-session, same-dir, or worktree fan-out.
- Resume via `--session-id` or `--continue` using a crash-recovery pointer (`bridgePointer.ts`).

---

## 2. Remote Control (WebSocket-based remote session management)

**Remote sessions are handled via Sessions API**
- `remote/RemoteSessionManager.ts` uses `SessionsWebSocket` to subscribe:
  - `wss://api.../v1/sessions/ws/{session_id}/subscribe?organization_uuid=...`
  - OAuth headers; supports proxy/mTLS.
- Events are sent via HTTP:
  - `POST /v1/sessions/{session_id}/events` (Teleport API).
- Handles control_request/cancel, permission flow, and tool request bridging.

**Protocol notes**
- **WebSocket** is used for server → client event streaming.
- **HTTP POST** is used for client → server event submission.
- Reconnect logic with ping, retry handling; close codes:
  - `4001` transient
  - `4003` permanent

**Direct-connect (server/)**
- `server/createDirectConnectSession.ts`: `POST /sessions` returns `ws_url` + `session_id`.
- `server/directConnectManager.ts`: raw WS stream-json for local direct connections (no MCP logic here).

---

## 3. Bridge Login (authentication & gating)

**CLI gate**
- `entrypoints/cli.tsx` checks:
  - OAuth tokens present
  - GrowthBook gate `bridge_remote_control` (feature gate)
  - Minimum version requirement
  - Policy `allow_remote_control`

**Bridge API client auth**
- `bridge/bridgeApi.ts` uses OAuth headers + `x-claude-beta: environments-2025-11-01`.
- For trusted devices, adds `x-claude-trusted-device-token` if present.
- 401/403/404/410 → fatal bridge errors.

**Session ingress auth**
- `utils/sessionIngressAuth.ts` resolves token from:
  1. `CLAUDE_CODE_SESSION_ACCESS_TOKEN` env
  2. FD: `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR`
  3. well-known token file
- **Headers**:
  - If token starts with `sk-ant-sid-` → Cookie `sessionKey=<token>`
  - Else → `Authorization: Bearer <token>`
- `updateSessionIngressAuthToken()` updates env for token refresh.

---

## 4. MCP Server Mode

**Entry path**
- `cli/handlers/mcp.tsx` → `entrypoints/mcp.ts` → `startMCPServer()`.

**Runtime**
- MCP server runs on stdio transport.
- Tools are registered via `getTools`; supports list/call.
- No bridge-specific transport; MCP mode is separate from remote-control bridge.

---

## 5. Upstream Proxy (corporate proxy support)

**Purpose**: Route upstream traffic via a secure relay, primarily for CCR remote environments.

**Flow** (`upstreamproxy/`):
1. Read session token from `/run/ccr/session_token`.
2. Download CA bundle: `GET /v1/code/upstreamproxy/ca-cert`.
3. Start relay: local TCP CONNECT → WebSocket to `/v1/code/upstreamproxy/ws`.
4. Export env vars for subprocesses:
   - `HTTPS_PROXY` (relay endpoint)
   - `SSL_CERT_FILE` / `REQUESTS_CA_BUNDLE` (CA bundle)
5. Applies `NO_PROXY` for Anthropic and common registries.

**Security**
- Uses `prctl(PR_SET_DUMPABLE=0)` to prevent token dumping.

---

## 6. Teleport (session movement & remote events)

- Teleport events are sent via `utils/teleport/api.ts`:
  - `sendEventToRemoteSession()` → `POST /v1/sessions/{id}/events`
- Teleport replay / resume:
  - CCR v2: `getTeleportEvents()` reads via CCR endpoints.
  - v1: Session ingress logs via `services/api/sessionIngress.ts`.

Used by RemoteSessionManager for remote user actions and session continuity.

---

## 7. Session Ingress Auth (remote session authentication)

**Token sources**
- Env var, FD, or well-known file fallback.

**Headers**
- Session cookie (`sessionKey`) for `sk-ant-sid-*` tokens.
- Bearer for JWT or non-sid tokens.

**Refresh**
- `jwtUtils.ts` schedules refresh based on `exp` claim.
- `updateSessionIngressAuthToken()` injects refreshed token into child process env.

---

## 8. Network Architecture Diagram (Mermaid)

```mermaid
flowchart LR
  subgraph Local
    CLI[Claude Code CLI]
    Runner[SessionRunner child CLI]
    MCP[MCP Server (stdio)]
    Proxy[Upstream Proxy Relay]
  end

  subgraph Cloud
    CA[claude.ai/code UI]
    EnvAPI[/Environments API\n/register|poll|ack|heartbeat|stop|archive/]
    SessionsAPI[/Sessions API\n/v1/sessions/*/]
    IngressV1[/Session Ingress v1\nWS + POST/]
    CCRv2[/CCR v2\nSSE + /worker/]
    Upstream[/Upstream Proxy\n/ca-cert + /ws/]
  end

  CA -->|Remote control UI| EnvAPI
  CLI -->|register/poll/ack| EnvAPI

  CLI --> Runner
  Runner -->|WS + POST (v1)| IngressV1
  Runner -->|SSE + worker JWT (v2)| CCRv2

  CLI -->|create session + exchange| SessionsAPI
  CLI -->|teleport events| SessionsAPI
  CLI <-->|subscribe WS| SessionsAPI

  CLI -->|stdio| MCP

  CLI --> Proxy
  Proxy -->|WS relay| Upstream
  Proxy -->|CA bundle| Upstream
```

---

## 9. Security Model

**Access control**
- Remote control gated by OAuth presence, GrowthBook feature flag, min version, and policy allowlist.
- Bridge API enforces OAuth + beta header; 401/403/404/410 are fatal.
- Session ingress auth uses short-lived JWTs or session cookies.

**Token handling**
- Session ingress tokens are retrieved from secure env/FD/file.
- Token refresh scheduler prevents expiry during long-running bridges.
- Trusted device token adds hardening for device identity.

**Transport security**
- TLS for HTTPS/WSS/SSE connections.
- Upstream proxy CA bundle is explicitly pinned to the downloaded cert.
- Relay uses CONNECT-over-WebSocket; no raw upstream credentials are exposed to child processes.

**Operational safety**
- Crash-recovery pointers have TTL (4h) to avoid stale resume.
- Restricted NO_PROXY list for sensitive domains.

---

## Key Files

- `src/entrypoints/cli.tsx`
- `src/utils/sessionIngressAuth.ts`
- `src/bridge/*`
- `src/remote/*`
- `src/server/*`
- `src/upstreamproxy/*`
- `src/cli/handlers/mcp.tsx`, `src/entrypoints/mcp.ts`
- `src/utils/teleport/*`
- `src/services/api/sessionIngress.ts`
