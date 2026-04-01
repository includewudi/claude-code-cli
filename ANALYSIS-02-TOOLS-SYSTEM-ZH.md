# Claude Code CLI v2.1.88 — 模块二：工具系统（42 个工具）

范围：`src/Tool.ts`、`src/tools.ts`，以及 `src/tools/` 下的部分工具实现。

---

## 1. 工具接口设计

工具系统由一个**带类型的 Tool 接口**定义，通过 `buildTool` 提供强默认值。该接口支持输入 schema、权限检查、UI 渲染、并发安全性和输出映射。

### 核心类型（来自 `Tool.ts`）

```ts
export type Tool<
  Input extends AnyObject = AnyObject,
  Output = unknown,
  P extends ToolProgressData = ToolProgressData,
> = {
  aliases?: string[]
  searchHint?: string
  call(args, context, canUseTool, parentMessage, onProgress?): Promise<ToolResult<Output>>
  description(input, options): Promise<string>
  readonly inputSchema: Input
  readonly inputJSONSchema?: ToolInputJSONSchema
  outputSchema?: z.ZodType<unknown>
  inputsEquivalent?(a, b): boolean
  isConcurrencySafe(input): boolean
  isEnabled(): boolean
  isReadOnly(input): boolean
  isDestructive?(input): boolean
  interruptBehavior?(): 'cancel' | 'block'
  isSearchOrReadCommand?(input): { isSearch: boolean; isRead: boolean; isList?: boolean }
  isOpenWorld?(input): boolean
  requiresUserInteraction?(): boolean
  isMcp?: boolean
  isLsp?: boolean
  readonly shouldDefer?: boolean
  readonly alwaysLoad?: boolean
  mcpInfo?: { serverName: string; toolName: string }
  readonly name: string
  maxResultSizeChars: number
  readonly strict?: boolean
  backfillObservableInput?(input: Record<string, unknown>): void
  validateInput?(input, context): Promise<ValidationResult>
  checkPermissions(input, context): Promise<PermissionResult>
  getPath?(input): string
  preparePermissionMatcher?(input): Promise<(pattern: string) => boolean>
  prompt(options): Promise<string>
  userFacingName(input): string
  userFacingNameBackgroundColor?(input): keyof Theme | undefined
  isTransparentWrapper?(): boolean
  getToolUseSummary?(input): string | null
  getActivityDescription?(input): string | null
  toAutoClassifierInput(input): unknown
  mapToolResultToToolResultBlockParam(content, toolUseID): ToolResultBlockParam
  renderToolResultMessage?(content, progress, options): React.ReactNode
  extractSearchText?(out): string
  renderToolUseMessage(input, options): React.ReactNode
  isResultTruncated?(output): boolean
  renderToolUseTag?(input): React.ReactNode
  renderToolUseProgressMessage?(progress, options): React.ReactNode
  renderToolUseQueuedMessage?(): React.ReactNode
  renderToolUseRejectedMessage?(input, options): React.ReactNode
  renderToolUseErrorMessage?(result, options): React.ReactNode
  renderGroupedToolUse?(toolUses, options): React.ReactNode | null
}
```

### 通过 `buildTool` 设置的默认值

`buildTool()` 填充安全的默认值（fail-closed 语义）：

```ts
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: () => false,
  isReadOnly: () => false,
  isDestructive: () => false,
  checkPermissions: async (input) => ({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: () => '',
  userFacingName: () => '',
}

export function buildTool(def) {
  return { ...TOOL_DEFAULTS, userFacingName: () => def.name, ...def }
}
```

**关键影响**：
- **Fail-closed**：除非显式标记，工具默认被视为非并发安全且非只读。
- **权限**：默认行为是"允许"，但工具通常会覆写此设置。
- **严格模式**（`strict: true`）用于高风险工具（如 BashTool、FileEditTool）以强制遵循 schema。

---

## 2. 工具注册表（getTools / getAllBaseTools）

`tools.ts` 通过多个门控条件构建工具列表：

- **特性开关**（GrowthBook 或 `feature('...')`）
- **USER_TYPE=ant** 用于内部专用工具
- **简洁模式**（CLAUDE_CODE_SIMPLE）
- **REPL 模式**（包装/过滤工具）
- **拒绝规则过滤**（权限上下文）

### 注册表组装要点

```ts
export function getAllBaseTools(): Tools {
  return [
    AgentTool,
    TaskOutputTool,
    BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ExitPlanModeV2Tool,
    FileReadTool,
    FileEditTool,
    FileWriteTool,
    NotebookEditTool,
    WebFetchTool,
    TodoWriteTool,
    WebSearchTool,
    TaskStopTool,
    AskUserQuestionTool,
    SkillTool,
    EnterPlanModeTool,
    ...(process.env.USER_TYPE === 'ant' ? [ConfigTool] : []),
    ...(process.env.USER_TYPE === 'ant' ? [TungstenTool] : []),
    ...(SuggestBackgroundPRTool ? [SuggestBackgroundPRTool] : []),
    ...(WebBrowserTool ? [WebBrowserTool] : []),
    ...(isTodoV2Enabled() ? [TaskCreateTool, TaskGetTool, TaskUpdateTool, TaskListTool] : []),
    ...(isEnvTruthy(process.env.ENABLE_LSP_TOOL) ? [LSPTool] : []),
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    getSendMessageTool(),
    ...(isAgentSwarmsEnabled() ? [getTeamCreateTool(), getTeamDeleteTool()] : []),
    ...(process.env.USER_TYPE === 'ant' && REPLTool ? [REPLTool] : []),
    ...(SleepTool ? [SleepTool] : []),
    ...cronTools,
    ...(RemoteTriggerTool ? [RemoteTriggerTool] : []),
    BriefTool,
    ...(getPowerShellTool() ? [getPowerShellTool()] : []),
    ...(process.env.NODE_ENV === 'test' ? [TestingPermissionTool] : []),
    ListMcpResourcesTool,
    ReadMcpResourceTool,
    ...(isToolSearchEnabledOptimistic() ? [ToolSearchTool] : []),
  ]
}
```

### getTools() 行为
- **简洁模式**：仅保留 `Bash`、`FileRead`、`FileEdit`（协调器模式下还会加上 `Agent`/`TaskStop`）。如果启用了 REPL，则只返回 REPL。
- **拒绝规则过滤**：`filterToolsByDenyRules()` 会移除被全局拒绝的工具。
- **REPL 模式**：当 REPL 工具存在时，隐藏原始工具。
- 每个工具的 `isEnabled()` 在最后进行评估。

---

## 3. 工具分类表（部 42 个工具）

| 分类 | 工具 |
|---|---|
| **文件操作 / 代码** | FileReadTool, FileWriteTool, FileEditTool, NotebookEditTool, GlobTool, GrepTool, LSPTool |
| **Shell / 执行** | BashTool, PowerShellTool, REPLTool |
| **Agent / 任务 / 团队** | AgentTool, TaskCreateTool, TaskGetTool, TaskListTool, TaskUpdateTool, TaskOutputTool, TaskStopTool, TeamCreateTool, TeamDeleteTool, SendMessageTool |
| **MCP / 集成** | MCPTool, McpAuthTool, ListMcpResourcesTool, ReadMcpResourceTool |
| **规划 / 工作流** | EnterPlanModeTool, ExitPlanModeTool, EnterWorktreeTool, ExitWorktreeTool, TodoWriteTool |
| **UX / 交互** | AskUserQuestionTool, BriefTool |
| **Web** | WebFetchTool, WebSearchTool |
| **自动化 / 定时** | ScheduleCronTool (CronCreateTool, CronDeleteTool, CronListTool), RemoteTriggerTool |
| **技能 / 提示程序** | SkillTool |
| **系统 / 测试 / 其他** | ConfigTool, SyntheticOutputTool, ToolSearchTool, SleepTool |

**备注**：
- `ScheduleCronTool` 由 3 个工具表示（创建/删除/列表）。
- `ToolSearchTool` 是一个延迟加载工具，用于解锁其他延迟加载的工具。
- `SyntheticOutputTool` 是系统工具（不是面向用户的输出）。

---

## 4. 深入分析 — BashTool

**核心执行**：`BashTool` 通过 `exec()` 运行 shell 命令并流式输出进度。支持沙箱化、自动后台运行，以及对大结果进行持久化输出。

### 安全与验证
- `validateInput()` 在 Monitor 可用时阻止长时间 sleep。
- `checkPermissions()` 使用 `bashToolHasPermission`（工具专用规则）。
- `preparePermissionMatcher()` 解析命令 AST，将 hooks 匹配到子命令（例如 `Bash(git *)`）。
- `_simulatedSedEdit` 在 `toolExecution.ts` 中从模型输入中剥离，作为纵深防御。

### 超时与后台
- 默认超时来自 `getDefaultTimeoutMs()`，上限由 `getMaxTimeoutMs()` 控制。
- 超时后对允许的命令和助手模式预算自动后台运行。
- 手动后台：`run_in_background: true`。

### 大输出处理
- 大输出会被持久化到 `tool-results` 目录，并以预览形式返回给模型。

### 进度
Bash 发出 `bash_progress` 事件：

```ts
onProgress({
  toolUseID: `bash-progress-${i}`,
  data: {
    type: 'bash_progress',
    output, fullOutput, elapsedTimeSeconds,
    totalLines, totalBytes, taskId, timeoutMs,
  }
})
```

---

## 5. 深入分析 — AgentTool

**用途**：生成子 agent（同步/异步），管理 worktree，支持 fork、团队和远程隔离。

### 关键行为
- **Agent 选择**：通过拒绝规则和 MCP 要求进行过滤。
- **隔离**：worktree 隔离或远程执行（仅限 ant 的远程模式）。
- **异步生命周期**：注册后台任务，流式输出进度，完成时发送通知。
- **Fork 模式**：特殊路径，复用父级系统提示 + 工具以保持缓存稳定性。

### Worker 的工具池
Worker 通过 `assembleToolPool()` 使用自己的权限模式重建工具池：

```ts
const workerPermissionContext = {
  ...appState.toolPermissionContext,
  mode: selectedAgent.permissionMode ?? 'acceptEdits'
}
const workerTools = assembleToolPool(workerPermissionContext, appState.mcp.tools)
```

### 进度
AgentTool 发出 `agent_progress` 事件，并转发嵌套工具进度（bash/powershell）用于 SDK 流式传输。

---

## 6. 深入分析 — FileEditTool

**设计**：基于 diff 的原地编辑，带有验证和过期检查。

### 验证
- 拒绝无效编辑、缺失文件、未指定 `replace_all` 时的多重匹配。
- 阻止 notebook 编辑（`.ipynb` 会重定向到 NotebookEditTool）。
- 要求**先读取文件**：没有 `readFileState` 条目的编辑会被拒绝。
- 如果文件自读取后已更改，防止写入过期内容。

### 执行流程
1. 读取文件（在写入阶段使用同步读取以保证原子性）。
2. 标准化引号并定位实际的旧字符串。
3. 构建结构化 patch。
4. 写入更新内容，保留编码/行尾格式。
5. 通知 LSP（`didChange` + `didSave`）和 VS Code。

### 权限模型
使用 `checkWritePermissionForTool()`；`preparePermissionMatcher()` 支持对 `file_path` 的通配符匹配。

---

## 7. 深入分析 — MCPTool

`MCPTool` 是一个**垫片工具**，其真实行为由 MCP client（`services/mcp/client.ts`）注入。

```ts
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',
  inputSchema: z.object({}).passthrough(),
  checkPermissions: async () => ({ behavior: 'passthrough', message: 'MCPTool requires permission.' }),
})
```

**实际执行**发生在 MCP client 中：
- MCP 工具使用**真实名称**（`mcp__server__tool`）和 schema 动态创建。
- 通过 `list_tools` 从 MCP 服务器进行工具发现和更新。
- 类型为 `mcp_progress` 的进度事件在 transcript 中被视为临时的。

---

## 8. 深入分析 — SkillTool

**用途**：执行斜杠命令技能（本地、内置或 MCP）。支持内联执行和 fork 子 agent 执行。

关键特性：
- **命令解析**：通过本地命令 + MCP 技能进行。
- **权限检查**：对技能名称应用允许/拒绝规则（支持前缀规则 `skill:*`）。
- **Fork 执行**：当 `command.context === 'fork'` 时（在子 agent 中运行，拥有独立的 token 预算）。
- **远程规范技能**（仅限 ant，实验性）：从远程缓存加载 SKILL.md 并注入上下文。

---

## 9. 权限模型

权限是**工具专用**的，加上一个共享的决策系统。每个工具：

- 定义 `checkPermissions(input, context)`，返回 `PermissionResult`。
- 可以定义 `preparePermissionMatcher()` 用于规则/hook 匹配。
- 可以选择加入**询问**或**拒绝**逻辑并提供建议（例如 WebFetch 和 SkillTool）。

权限类型（来自 `types/permissions.ts`）：

```ts
export type PermissionResult =
  | { behavior: 'allow' | 'deny' | 'ask'; ... }
  | { behavior: 'passthrough'; ... }
```

工具通常使用集中化的辅助函数：
- `checkReadPermissionForTool` / `checkWritePermissionForTool`
- `bashToolHasPermission` 用于命令专用规则

---

## 10. 工具执行生命周期

实现在 `services/tools/toolExecution.ts` 中：

1. **定位工具**：按名称或别名。
2. **Schema 验证**：`tool.inputSchema.safeParse`。
3. **工具专用验证**：`tool.validateInput`。
4. **前置工具 hooks**：`runPreToolUseHooks`。
5. **权限决策**：`resolveHookPermissionDecision` → 允许/询问/拒绝。
6. **工具调用**：`tool.call(...)`，带进度流式传输。
7. **结果映射**：`mapToolResultToToolResultBlockParam`，大输出持久化。
8. **后置工具 hooks**：`runPostToolUseHooks` + 最终的 tool_result 消息。

此流程还管理遥测、进度事件以及阻塞/中断行为。

---

## 11. ANT 专用与特性门控工具

### ANT 专用（USER_TYPE=ant）
- **ConfigTool**
- **REPLTool**（原生 REPL 集成）

### 特性/开关门控（非完整列表但相关）：
- **LSPTool**（`ENABLE_LSP_TOOL` 环境变量）
- **Enter/ExitWorktreeTool**（worktree 模式启用）
- **TaskCreate/TaskGet/TaskList/TaskUpdate**（TodoV2）
- **ScheduleCronTool**（AGENT_TRIGGERS）
- **RemoteTriggerTool**（AGENT_TRIGGERS_REMOTE）
- **SleepTool**（PROACTIVE/KAIROS）
- **PowerShellTool**（操作系统 + shell 启用）
- **ToolSearchTool**（工具搜索阈值）

---

## 12. 工具进度报告

进度事件是**带类型的**，作为 `ProgressMessage<ToolProgressData>` 进行流式传输；工具进度由 `Tool.ts` 中的 `filterToolProgressMessages` 过滤。

示例：
- **BashTool** → `bash_progress`（输出、行数、elapsedTimeSeconds、taskId）。
- **AgentTool / SkillTool** → `agent_progress` / `skill_progress`（包装标准化的 tool_use/tool_result 消息）。
- **TaskOutputTool** → `waiting_for_task` 进度事件。
- **MCPTool** → `mcp_progress`（临时的，从 transcript 存储中排除）。

临时进度类型（来自 `utils/sessionStorage.ts`）：
`bash_progress`、`powershell_progress`、`mcp_progress`、`sleep_progress`（如果启用）。

---

## 附录：观察到的工具模式示例

- **FileReadTool**：只读、严格模式、token 感知，通过 `readFileState` 去重以避免重复内容。
- **WebFetchTool**：按主机名的权限规则、预批准主机允许列表、重定向处理。
- **WebSearchTool**：代理到 Anthropic web search 工具，每个搜索结果带有进度。
- **ToolSearchTool**：延迟工具发现，带名称/描述评分 + 直接选择：tool。
- **TaskOutputTool**：已弃用，包装后台任务输出用于展示。

---

### 参考资料
- `src/Tool.ts` — 工具类型和默认值
- `src/tools.ts` — 注册表 + 门控
- `src/services/tools/toolExecution.ts` — 执行生命周期
- `src/tools/BashTool/BashTool.tsx` — 执行 + 进度
- `src/tools/AgentTool/AgentTool.tsx` — agent 生成
- `src/tools/FileEditTool/FileEditTool.ts` — 基于 diff 的编辑
- `src/tools/MCPTool/MCPTool.ts` + `src/services/mcp/client.ts` — MCP 桥接
- `src/tools/SkillTool/SkillTool.ts` — 技能执行
