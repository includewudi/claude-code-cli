# ANALYSIS-09-BRIDGE-REMOTE — Claude Code CLI v2.1.88

> 范围: bridge/, remote/, server/, upstreamproxy/, entrypoints/cli.tsx, utils/sessionIngressAuth.ts
> 目标: bridge/remote/网络层架构、协议、认证、Teleport、MCP Server、代理、安全模型。

---

## 1. Bridge 架构 (本地 CLI ↔ claude.ai/code)

**主要流程**
- **基于环境的 bridge (经典模式)**: CLI 注册一个环境, 轮询任务, 确认任务, 然后生成子会话, 通过 **session ingress** 传输层连接到 Claude。
- **无环境的 bridge (v2 REPL)**: CLI 创建一个 code session, 换取 worker JWT + epoch, 然后通过 **CCR v2** 传输层连接 (SSE + worker channel)。

**核心组件**
- `entrypoints/cli.tsx`: `remote-control|rc|remote|sync|bridge` 的快速路径, 加载配置, 检查 OAuth token、GrowthBook 门控、最低版本要求以及 `policy.allow_remote_control`, 然后调用 `bridgeMain`。
- `bridge/bridgeMain.ts`: 编排基于环境的 bridge 生命周期, 包括容量、生成模式、心跳/轮询、归档/注销。
- `bridge/replBridge.ts`: 轮询任务并启动会话的环境 bridge。
- `bridge/remoteBridgeCore.ts`: 无环境的 v2 bridge, 创建会话并使用 CCR v2 传输层。
- `bridge/replBridgeTransport.ts`: v1 Session-Ingress (HybridTransport) 和 v2 CCR (SSETransport + CCRClient) 的传输层抽象。
- `bridge/sessionRunner.ts`: 生成子 CLI 会话; 连接 stdin/stdout JSON 、权限, 并更新 access token。

**生成模式**
- 单会话、同目录, 或 worktree 扇出。
- 通过 `--session-id` 或 `--continue` 恢复, 使用崩溃恢复指针 (`bridgePointer.ts`)。

---

## 2. 远程控制 (基于 WebSocket 的远程会话管理)

**远程会话通过 Sessions API 处理**
- `remote/RemoteSessionManager.ts` 使用 `SessionsWebSocket` 订阅:
  - `wss://api.../v1/sessions/ws/{session_id}/subscribe?organization_uuid=...`
  - OAuth 认证头; 支持 proxy/mTLS。
- 事件通过 HTTP 发送:
  - `POST /v1/sessions/{session_id}/events` (Teleport API)。
- 处理 control_request/cancel、权限流程以及 tool request 桥接。

**协议说明**
- **WebSocket** 用于服务端 → 客户端的事件流。
- **HTTP POST** 用于客户端 → 服务端的事件提交。
- 重连逻辑包含 ping、重试处理; 关闭码:
  - `4001` 临时性
  - `4003` 永久性

**直连模式 (server/)**
- `server/createDirectConnectSession.ts`: `POST /sessions` 返回 `ws_url` + `session_id`。
- `server/directConnectManager.ts`: 本地直连的原始 WS stream-json (此处无 MCP 逻辑)。

---

## 3. Bridge 登录 (认证与门控)

**CLI 门控**
- `entrypoints/cli.tsx` 检查:
  - OAuth token 是否存在
  - GrowthBook 门控 `bridge_remote_control` (feature gate)
  - 最低版本要求
  - Policy `allow_remote_control`

**Bridge API 客户端认证**
- `bridge/bridgeApi.ts` 使用 OAuth 头 + `x-claude-beta: environments-2025-11-01`。
- 对于受信任设备, 如果存在则添加 `x-claude-trusted-device-token`。
- 401/403/404/410 → 致命 bridge 错误。

**Session Ingress 认证**
- `utils/sessionIngressAuth.ts` 从以下来源获取 token:
  1. `CLAUDE_CODE_SESSION_ACCESS_TOKEN` 环境变量
  2. FD: `CLAUDE_CODE_WEBSOCKET_AUTH_FILE_DESCRIPTOR`
  3. 已知路径的 token 文件
- **请求头**:
  - 如果 token 以 `sk-ant-sid-` 开头 → Cookie `sessionKey=<token>`
  - 否则 → `Authorization: Bearer <token>`
- `updateSessionIngressAuthToken()` 更新环境变量以刷新 token。

---

## 4. MCP Server 模式

**入口路径**
- `cli/handlers/mcp.tsx` → `entrypoints/mcp.ts` → `startMCPServer()`。

**运行时**
- MCP Server 运行在 stdio 传输层上。
- 工具通过 `getTools` 注册; 支持 list/call。
- 无 bridge 专用传输层; MCP 模式与远程控制 bridge 是独立的。

---

## 5. 上游代理 (企业代理支持)

**用途**: 通过安全中继路由上游流量, 主要用于 CCR 远程环境。

**流程** (`upstreamproxy/`):
1. 从 `/run/ccr/session_token` 读取 session token。
2. 下载 CA 证书包: `GET /v1/code/upstreamproxy/ca-cert`。
3. 启动中继: 本地 TCP CONNECT → WebSocket 连接到 `/v1/code/upstreamproxy/ws`。
4. 导出子进程环境变量:
   - `HTTPS_PROXY` (中继端点)
   - `SSL_CERT_FILE` / `REQUESTS_CA_BUNDLE` (CA 证书包)
5. 对 Anthropic 和常用 registry 应用 `NO_PROXY`。

**安全措施**
- 使用 `prctl(PR_SET_DUMPABLE=0)` 防止 token 被转储。

---

## 6. Teleport (会话迁移与远程事件)

- Teleport 事件通过 `utils/teleport/api.ts` 发送:
  - `sendEventToRemoteSession()` → `POST /v1/sessions/{id}/events`
- Teleport 回放/恢复:
  - CCR v2: `getTeleportEvents()` 通过 CCR 端点读取。
  - v1: 通过 `services/api/sessionIngress.ts` 读取 session ingress 日志。

供 RemoteSessionManager 用于远程用户操作和会话连续性。

---

## 7. Session Ingress 认证 (远程会话认证)

**Token 来源**
- 环境变量、FD 或已知路径文件作为后备。

**请求头**
- 对于 `sk-ant-sid-*` token 使用 session cookie (`sessionKey`)。
- 对于 JWT 或非 sid token 使用 Bearer 认证。

**刷新机制**
- `jwtUtils.ts` 根据 `exp` 字段调度刷新。
- `updateSessionIngressAuthToken()` 将刷新后的 token 注入子进程环境变量。

---

## 8. 网络架构图 (Mermaid)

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

## 9. 安全模型

**访问控制**
- 远程控制由 OAuth token、GrowthBook feature flag、最低版本和 policy 白名单门控。
- Bridge API 强制执行 OAuth + beta 头; 401/403/404/410 为致命错误。
- Session ingress 认证使用短期 JWT 或 session cookie。

**Token 处理**
- Session ingress token 从安全的环境变量/FD/文件中获取。
- Token 刷新调度器防止长时间运行的 bridge 中 token 过期。
- 受信任设备 token 为设备身份提供加固。

**传输安全**
- HTTPS/WSS/SSE 连接使用 TLS。
- 上游代理 CA 证书包显式绑定到下载的证书。
- 中继使用 CONNECT-over-WebSocket; 子进程不会暴露原始上游凭据。

**运维安全**
- 崩溃恢复指针有 TTL (4 小时), 避免过期的恢复。
- 对敏感域名使用受限的 NO_PROXY 列表。

---

## 关键文件

- `src/entrypoints/cli.tsx`
- `src/utils/sessionIngressAuth.ts`
- `src/bridge/*`
- `src/remote/*`
- `src/server/*`
- `src/upstreamproxy/*`
- `src/cli/handlers/mcp.tsx`, `src/entrypoints/mcp.ts`
- `src/utils/teleport/*`
- `src/services/api/sessionIngress.ts`
