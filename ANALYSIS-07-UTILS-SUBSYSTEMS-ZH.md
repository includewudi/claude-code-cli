# Claude Code CLI v2.1.88 — 模块 7: Utils 核心子系统

## 范围
本报告覆盖 `src/utils/` 中架构上最重要的子系统，重点介绍 settings 和 permissions。源码根目录：`/Users/wudi/data/code/ai_tools/research/claude-code-cli/src-restored/src/utils`。

## 1) Utils 目录地图（功能区域）
**图例：** 关键子系统用**粗体**标注，与本报告范围最相关的用_斜体_标注。

- **Settings 与 Policy**
  - _settings/_（settings.json 分层、校验、MDM、变更检测）
  - managedEnv.ts（settings.env 应用与信任门控）
  - settingsCache.ts、internalWrites.ts、validation.ts、permissionValidation.ts、schemaOutput.ts
- **权限与安全**
  - _permissions/_（规则、模式、分类器、拒绝追踪、同步）
  - autoModeDenials.ts、classifierApprovals.ts、sandbox/、路径校验
- **认证与凭据**
  - _auth.ts_、authFileDescriptor.ts、authPortable.ts
  - secureStorage/、keychainPrefetch.ts、aws.ts/gcp 认证刷新、billing.ts
- **配置与状态**
  - _config.ts_（全局 + 每项目配置）
  - configConstants.ts、env.ts、envUtils.ts、envValidation.ts
- **消息与对话记录**
  - _messages.ts_、messages/（消息工具函数）
  - attachments.ts、messagePredicates.ts、displayTags.ts
- **思考 / 推理**
  - _thinking.ts_、effort.ts、planModeV2.ts
- **Agent / Swarm / Teams**
  - _swarm/_（队友生成、后端、权限同步）
  - agentContext.ts、agentId.ts、agentSwarmsEnabled.ts、teammate*.ts
- **性能与性能分析**
  - _fastMode.ts_、effort.ts、startupProfiler.ts、headlessProfiler.ts
- **平台与环境**
  - _platform.ts_、windowsPaths.ts、xdg.ts、systemDirectories.ts
- **Git / Worktrees**
  - _worktree.ts_、worktreeModeEnabled.ts、getWorktreePaths.ts
- **Skills 与命令**
  - _skills/skillChangeDetector.ts_（动态 skills 重载）
- **输入与 UI 胶水层**
  - _earlyInput.ts_、promptEditor.ts、keyboardShortcuts.ts、terminal.ts

> 注意：该目录包含 564 个文件；本地图按主要子系统分组。

---

## 2) Settings 系统（加载、来源、MDM、变更检测）

### 2.1 来源类型与路径
Settings 表示为 `SettingsJson`（`utils/settings/types.ts` 中的 Zod schema）。来源由 `SettingSource` 枚举，包括：
- `userSettings` → `~/.claude/settings.json`（cowork 模式下为 `cowork_settings.json`）
- `projectSettings` → `<project>/.claude/settings.json`
- `localSettings` → `<project>/.claude/settings.local.json`（gitignored）
- `flagSettings` → CLI 标志 `--settings` 路径 + 内联 SDK settings
- `policySettings` → 托管/管理员 settings（remote/MDM/file/HKCU）

### 2.2 托管 Settings 解析（Policy Settings）
Policy settings 使用**首个来源优先**语义（非全部合并）：
1. **远程托管 settings**（缓存）— 最高优先级
2. **MDM / 管理员注册表 / macOS plist**（Windows 上为 `HKLM`，macOS 上为 `/Library/Managed Preferences/`）
3. **托管文件**：`/etc/claude-code/managed-settings.json` + `/etc/claude-code/managed-settings.d/*.json` 中的 drop-in
4. **HKCU**（用户可写的 policy）— 最低优先级

**关键文件逻辑：** `utils/settings/settings.ts`
- `getSettingsForSource('policySettings')` 返回上述第一个非空来源。
- `getPolicySettingsOrigin()` 报告哪个来源胜出。

**托管文件 drop-in：**
- `managed-settings.json` 是基础文件（最低优先级）。
- `managed-settings.d/*.json` 按**字母顺序**合并并覆盖基础文件（systemd 风格的 drop-in 语义）。

### 2.3 非 Policy Settings 合并顺序
基于文件的 settings 按照从**低到高**优先级使用 `lodash.mergeWith` 合并，数组做拼接+去重：
1. **插件 settings 基础**（最低）
2. `userSettings`
3. `projectSettings`
4. `localSettings`
5. `flagSettings`（+ 内联 SDK settings）
6. `policySettings`（上述 policy 链中的胜出者）

数组通过 `settingsMergeCustomizer()` 进行**拼接+去重**。在 `updateSettingsForSource()` 中显式传入 `undefined` 会删除对应键。

### 2.4 校验与容错
- `parseSettingsFile()` 加载 JSON，在 schema 校验**之前**过滤无效的权限规则，避免因一条坏规则导致整个文件被拒绝。
- 无效文件会产生 `ValidationError[]` 但不会导致加载崩溃。
- Schema 通过 `.optional()`、`.passthrough()` 以及在特定字段上使用安全的 `.catch()` 来实现**向后兼容**。

### 2.5 缓存与变更检测
- `getSettingsWithErrors()` 使用**会话缓存**（`settingsCache`）避免重复磁盘 I/O。
- `changeDetector.ts` 使用 **chokidar** 监听 settings 文件和托管 drop-in 目录，设有稳定阈值。
- MDM 来源无法被监听；通过 **30 分钟轮询**（`refreshMdmSettings`）更新缓存并触发重置。
- 内部写入通过 `markInternalWrite()` 标记，避免无限变更循环。

### 2.6 Settings 安全与信任影响
- 某些字段被排除在 project settings 之外以确保安全（例如，skip dangerous/auto mode prompts 只从受信任来源读取）。
- `allowManagedPermissionRulesOnly` 强制仅使用 **policy 规则**（见权限系统）。
- Policy settings 中的 `strictPluginOnlyCustomization` 锁定自定义表面（`skills`、`agents`、`hooks`、`mcp`）。

---

## 3) 权限系统（规则、模式、拒绝、Auto Mode）

### 3.1 规则来源
权限规则来自：`userSettings`、`projectSettings`、`localSettings`、`policySettings`、`flagSettings`，以及**运行时**来源：`cliArg`、`command`、`session`。

`permissionsLoader.ts` 通过解析 `settings.permissions.{allow|deny|ask}` 来加载各来源的规则，使用 `permissionRuleParser`。
- 如果 policy settings 中设置了 `allowManagedPermissionRulesOnly`，则**仅**加载 policy 规则。

### 3.2 核心决策流水线（`permissions.ts`）
**检查顺序：**
1. **基于规则的检查**
   - Deny 规则（工具级别）→ 拒绝
   - Ask 规则（工具级别）→ 询问（Bash 的 sandbox-auto-allow 除外）
   - 工具特定的 `checkPermissions()`（如 Bash 子命令规则）→ 可能拒绝/询问
   - 安全检查（`.git`、`.claude`、`.vscode`、shell 配置）**免疫绕过**
2. **模式覆盖**
   - `bypassPermissions` / `plan`（如果允许绕过）→ 允许
   - 始终允许规则 → 允许
3. **默认结果**：`passthrough` → `ask`（附带合成的 prompt）
4. **Headless/Auto 逻辑**
   - `dontAsk` 模式将 ask 转换为 deny
   - `auto`（TRANSCRIPT_CLASSIFIER）使用分类器；追踪拒绝次数，达到限制后可回退到提示
   - Headless agent 运行 PermissionRequest hooks；否则自动拒绝

### 3.3 权限模式（`PermissionMode.ts`、`getNextPermissionMode.ts`）
- 模式包括 `default`、`acceptEdits`、`plan`、`bypassPermissions`、`dontAsk` 和 `auto`（分类器启用）。
- 循环逻辑尊重环境和 auto-mode 可用性；`auto` 仅限内部使用，由 feature flags 门控。

### 3.4 拒绝追踪（Auto Mode）
- `denialTracking.ts` 追踪连续拒绝次数和总拒绝次数。
- 阈值：`maxConsecutive=3`，`maxTotal=20`。
- 达到阈值时，系统**回退到提示**或中止 headless session。

### 3.5 Swarm 权限同步
- `swarm/permissionSync.ts` 通过 mailbox 和/或文件系统提供 leader-worker 权限协调。
- Worker 向 leader 发送权限请求；leader 回复批准/拒绝 + 可选的权限更新。

---

## 4) 认证系统（OAuth、API Keys、订阅）

### 4.1 认证来源与优先级
`auth.ts` 处理 OAuth 和 API-key 两种认证方式。关键决策：
- **裸模式**（`--bare`）→ 仅 API-key，无 OAuth，无 keychain。
- **托管 OAuth 上下文**（CCR/desktop）避免从 settings 中读取用户 API key。
- Token 来源（按顺序）：
  1. `ANTHROPIC_AUTH_TOKEN`（非托管）
  2. `CLAUDE_CODE_OAUTH_TOKEN` / OAuth FD（CCR）
  3. `apiKeyHelper`（settings）
  4. Keychain / 配置（`/login` 管理的 key）

### 4.2 API Key Helper
- `apiKeyHelper` 是 settings 中的一个命令；带 TTL 缓存（默认 5 分钟）。
- 在 project/local settings 中设置时受工作区信任保护。
- 使用 stale-while-revalidate 语义：刷新时返回过期的 key。

### 4.3 OAuth Token 存储
- Token 存储在**安全存储**中（`secureStorage/`）。
- `saveOAuthTokensIfNeeded()` 写入 `claudeAiOauth`，包含 access/refresh/expiry + 订阅类型。
- `clearOAuthTokenCache()` 在 401 时使缓存的 token 和 keychain 缓存失效。
- 通过检查 `.credentials.json` 的 mtime 来处理跨进程的陈旧数据。

### 4.4 订阅 / 计费
- `getOauthProfileFromOauthToken` 填充订阅元数据（类型/速率限制层级）。
- Fast Mode 等功能会查询订阅状态（`isProSubscriber` 等）。

---

## 5) 配置架构（全局 + 项目 + Settings 分层）

### 5.1 全局配置（`~/.claude.json`）
- `config.ts` 定义了存储在 `~/.claude.json` 中的 `GlobalConfig` 和 `ProjectConfig`。
- 使用**写穿透缓存**配合 `fs.watchFile` 保持内存状态最新。
- 写入受 lockfile 和**认证丢失保护**守卫，防止覆盖损坏的部分读取结果。
- 备份存储在 `~/.claude/backups/` 中，带轮转策略。

### 5.2 项目配置
- `projects` 映射以标准化路径为键；用于信任、引导标记、worktree session 和 MCP 批准。
- 信任从父目录继承（在父目录接受信任会应用到子目录）。

### 5.3 Config vs Settings
- **全局 config**（状态/历史/偏好）存储在 `~/.claude.json`。
- **Settings**（行为和策略）存储在 `settings.json`（user/project/local/managed）。
- Settings 是分层的（见第 2 节），可通过变更检测器在运行时更新。

---

## 6) 消息系统（创建 + 操作）

### 6.1 核心消息构建器
`messages.ts` 提供以下构造器和辅助函数：
- `createAssistantMessage`、`createUserMessage`、`createProgressMessage`
- 带有引导信息的合成拒绝/中断/拒绝消息（`DENIAL_WORKAROUND_GUIDANCE`）
- Tool result 配对工具函数和缺失 tool result 的合成占位符

### 6.2 规范化与重排
- `normalizeMessages()` 将多块消息拆分为单条目，附带确定性 UUID。
- `reorderMessagesInUI()` 将 tool_use + 前后 hook 附件 + tool_results 分组在一起。
- 通过 `buildMessageLookups()` 构建查找表（O(1) 消息图）。

### 6.3 拒绝消息
- Auto-mode 分类器拒绝带前缀格式化，方便 UI 渲染简洁摘要。
- `buildClassifierUnavailableMessage()` 引导重试和安全回退操作。

---

## 7) 思考 / 推理配置

### 7.1 思考支持
`thinking.ts` 确定模型思考支持和默认行为：
- `modelSupportsThinking()` 由 provider 和模型系列门控（Claude 4+）。
- `modelSupportsAdaptiveThinking()` 白名单（Opus/Sonnet 4.6），对 1P/Foundry 使用安全默认值。
- `shouldEnableThinkingByDefault()` 查询 `settings.alwaysThinkingEnabled` 和 `MAX_THINKING_TOKENS`。

### 7.2 Effort 级别（`effort.ts`）
- settings 中的 `effortLevel` 控制 token 预算/质量级别（`low|medium|high|max`）。
- 模型能力检查 effort 和 `max`（仅 Opus 4.6）。
- 优先级：环境变量覆盖 → appState effort → 模型默认值。
- `getDefaultEffortForModel()` 在 Pro/Max/Team 中为 Opus 4.6 设置默认 medium（带 GB 门控）。

---

## 8) Swarm / Team 工具函数

### 8.1 Team 文件与生命周期
`swarm/teamHelpers.ts` 管理 `~/.claude/teams/<team>/config.json`：
- 存储成员、面板、模式、允许的路径和 session 元数据。
- 支持关闭时清理 team 目录和 worktree。

### 8.2 队友初始化
`swarm/teammateInit.ts` 为队友注册 hooks：
- 将团队范围的允许路径作为 session 权限规则应用。
- 在停止事件时通过 mailbox 向 leader 发送空闲通知。

### 8.3 后端选择
`swarm/backends/registry.ts` 选择执行后端：
- 优先级：tmux（如果在 tmux 内）、iTerm2 with it2、回退 tmux、否则报错。
- `isInProcessEnabled()` 为非交互 session 或无面板后端时选择进程内模式。

### 8.4 权限同步
`swarm/permissionSync.ts` 通过 mailbox 和持久化文件提供 leader 代理的 worker 工具使用批准。

---

## 9) 性能特性（Fast Mode、Effort、启动性能分析）

### 9.1 Fast Mode（`fastMode.ts`）
- 由 feature flags 和组织级 policy 端点 `/api/claude_code_penguin_mode` 门控。
- 要求使用第一方 provider；Bedrock/Vertex/Foundry 下禁用。
- 使用全局配置中的缓存组织状态减少启动调用。
- 运行时状态包括速率限制后的冷却，配合事件信号。

### 9.2 Effort 级别
见第 7.2 节。Effort 级别与思考默认值和模型能力集成。

### 9.3 启动性能分析（`startupProfiler.ts`）
- 采样计时日志（内部 100%，外部 0.5%）。
- 当 `CLAUDE_CODE_PROFILE_STARTUP=1` 时，详细性能分析会将每个 session 的报告写入 `~/.claude/startup-perf/<session>.txt`。

---

## 10) 平台抽象

### 10.1 平台检测（`platform.ts`）
- 检测 `macos`、`windows`、`wsl`、`linux`、`unknown`。
- 使用 `/proc/version` 识别 WSL。
- `getLinuxDistroInfo()` 读取 `/etc/os-release`。
- `detectVcs()` 扫描 VCS 标记（`.git`、`.hg`、`.svn`、`.jj`、`.sl` 等）。

### 10.2 安全存储（macOS Keychain）
- macOS 使用 keychain 存储，带缓存并回退到明文存储。
- 明文存储写入 `~/.claude/.credentials.json`，权限设为 `0600`。
- 回退存储会删除陈旧的主条目，避免陈旧数据覆盖新数据。

---

## 附录：配置分层 vs 托管环境的说明
- `managedEnv.ts` 分两个阶段应用 `settings.env`：**受信任来源在信任之前**，项目/本地的**安全变量在信任之后**。
- 这确保企业/CLI settings 可以提前设置路由或认证变量，而不受信任的项目 settings 无法劫持 provider 路由。
- Policy settings 仍然胜出（最高优先级），但当设置了 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` 时，会被过滤以防止主机托管的 provider 覆盖。
