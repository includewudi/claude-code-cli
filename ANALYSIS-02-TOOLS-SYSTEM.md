# Claude Code CLI v2.1.88 — Module 2: Tools System (42 Tools)

Scope: `src/Tool.ts`, `src/tools.ts`, and selected tool implementations under `src/tools/`.

---

## 1. Tool Interface Design

The tool system is defined by a **typed Tool interface** with strong defaults via `buildTool`. The interface supports input schemas, permission checks, UI rendering, concurrency safety, and output mapping.

### Core types (from `Tool.ts`)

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

### Defaults via `buildTool`

`buildTool()` fills in safe defaults (fail-closed semantics):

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

**Key implications**:
- **Fail-closed**: tools are treated as non-concurrency-safe and non-read-only unless explicitly marked.
- **Permissions**: default is “allow,” but tools usually override.
- **Strict mode** (`strict: true`) is set for risky tools (e.g., Bash/FileEdit) to enforce schema adherence.

---

## 2. Tool Registry (getTools / getAllBaseTools)

`tools.ts` builds the tool list with multiple gates:

- **Feature flags** (GrowthBook or `feature('...')`)
- **USER_TYPE=ant** for internal-only tools
- **Simple mode** (CLAUDE_CODE_SIMPLE)
- **REPL mode** (wraps/filters tools)
- **Deny-rule filtering** (permission context)

### Registry assembly highlights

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

### getTools() behaviors
- **Simple mode**: only `Bash`, `FileRead`, `FileEdit` (plus `Agent`/`TaskStop` in coordinator mode). If REPL enabled, return only REPL.
- **Deny-rule filtering**: `filterToolsByDenyRules()` removes tools that are blanket-denied.
- **REPL mode**: hides primitive tools when REPL tool is present.
- **isEnabled()** per tool is evaluated at the end.

---

## 3. Tool Categories Table (All 42 Tools)

| Category | Tools |
|---|---|
| **File Ops / Code** | FileReadTool, FileWriteTool, FileEditTool, NotebookEditTool, GlobTool, GrepTool, LSPTool |
| **Shell / Exec** | BashTool, PowerShellTool, REPLTool |
| **Agent / Tasks / Teams** | AgentTool, TaskCreateTool, TaskGetTool, TaskListTool, TaskUpdateTool, TaskOutputTool, TaskStopTool, TeamCreateTool, TeamDeleteTool, SendMessageTool |
| **MCP / Integrations** | MCPTool, McpAuthTool, ListMcpResourcesTool, ReadMcpResourceTool |
| **Planning / Workflow** | EnterPlanModeTool, ExitPlanModeTool, EnterWorktreeTool, ExitWorktreeTool, TodoWriteTool |
| **UX / Interaction** | AskUserQuestionTool, BriefTool |
| **Web** | WebFetchTool, WebSearchTool |
| **Automation / Scheduling** | ScheduleCronTool (CronCreateTool, CronDeleteTool, CronListTool), RemoteTriggerTool |
| **Skills / Prompt Programs** | SkillTool |
| **System / Testing / Misc** | ConfigTool, SyntheticOutputTool, ToolSearchTool, SleepTool |

**Notes**:
- `ScheduleCronTool` is represented by 3 tools (create/delete/list).
- `ToolSearchTool` is a deferred tool that unlocks other deferred tools.
- `SyntheticOutputTool` is a system tool (not user-facing output).

---

## 4. Deep Dive — BashTool

**Core execution**: `BashTool` runs shell commands via `exec()` and streams progress. It supports sandboxing, auto-backgrounding, and persisted output for large results.

### Safety & validation
- `validateInput()` blocks long sleeps when Monitor is available.
- `checkPermissions()` uses `bashToolHasPermission` (tool-specific rules).
- `preparePermissionMatcher()` parses command AST to match hooks on subcommands (e.g., `Bash(git *)`).
- `_simulatedSedEdit` is stripped from model input in `toolExecution.ts` for defense-in-depth.

### Timeout & background
- Default timeout from `getDefaultTimeoutMs()`; capped by `getMaxTimeoutMs()`.
- Auto-backgrounding after timeout for allowed commands and assistant mode budget.
- Manual background: `run_in_background: true`.

### Large output handling
- Large output is persisted to `tool-results` dir and returned as a preview to the model.

### Progress
Bash emits `bash_progress` events:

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

## 5. Deep Dive — AgentTool

**Purpose**: spawn subagents (sync/async), manage worktrees, support forks, teams, and remote isolation.

### Key behaviors
- **Agent selection**: filters by deny rules and MCP requirements.
- **Isolation**: worktree isolation or remote execution (ant-only remote).
- **Async lifecycle**: registers background tasks, streams progress, sends notifications on completion.
- **Fork mode**: special path that reuses parent system prompt + tools for cache stability.

### Tool pool for workers
Workers rebuild their tool pool via `assembleToolPool()` using their own permission mode:

```ts
const workerPermissionContext = {
  ...appState.toolPermissionContext,
  mode: selectedAgent.permissionMode ?? 'acceptEdits'
}
const workerTools = assembleToolPool(workerPermissionContext, appState.mcp.tools)
```

### Progress
AgentTool emits `agent_progress` and forwards nested tool progress (bash/powershell) for SDK streaming.

---

## 6. Deep Dive — FileEditTool

**Design**: diff-based in-place edit with validation and staleness checks.

### Validation
- Rejects no-op edits, missing files, multiple matches without `replace_all`.
- Blocks notebook edits (`.ipynb` → NotebookEditTool).
- Requires **prior Read**: rejects edits without `readFileState` entry.
- Prevents stale writes if file has changed since read.

### Execution flow
1. Read file (sync read for atomicity in write section).
2. Normalize quotes and locate actual old string.
3. Build structured patch.
4. Write updated content preserving encoding/line endings.
5. Notify LSP (`didChange` + `didSave`) and VS Code.

### Permission model
`checkWritePermissionForTool()` is used; `preparePermissionMatcher()` supports wildcard matching against `file_path`.

---

## 7. Deep Dive — MCPTool

`MCPTool` is a **shim tool** whose real behavior is injected by MCP client (`services/mcp/client.ts`).

```ts
export const MCPTool = buildTool({
  isMcp: true,
  name: 'mcp',
  inputSchema: z.object({}).passthrough(),
  checkPermissions: async () => ({ behavior: 'passthrough', message: 'MCPTool requires permission.' }),
})
```

**Actual execution** happens in MCP client:
- MCP tools are dynamically created with **real name** (`mcp__server__tool`) and schema.
- Tool discovery via `list_tools` and updates from MCP servers.
- Progress events of type `mcp_progress` are treated as ephemeral in transcripts.

---

## 8. Deep Dive — SkillTool

**Purpose**: execute slash-command skills (local, bundled, or MCP). Supports inline execution and forked subagent execution.

Key features:
- **Command resolution** via local commands + MCP skills.
- **Permission checks**: allow/deny rules on skill name (supports prefix rule `skill:*`).
- **Forked execution** when `command.context === 'fork'` (runs in a subagent with its own token budget).
- **Remote canonical skills** (ant-only, experimental): load SKILL.md from remote cache and inject into context.

---

## 9. Permission Model

Permissions are **tool-specific** plus a shared decision system. Each tool:

- defines `checkPermissions(input, context)` returning `PermissionResult`.
- can define `preparePermissionMatcher()` for rule/hook matching.
- can opt into **ask** or **deny** logic with suggestions (e.g., WebFetch and SkillTool).

Permission types (from `types/permissions.ts`):

```ts
export type PermissionResult =
  | { behavior: 'allow' | 'deny' | 'ask'; ... }
  | { behavior: 'passthrough'; ... }
```

Tools commonly use centralized helpers:
- `checkReadPermissionForTool` / `checkWritePermissionForTool`
- `bashToolHasPermission` for command-specific rules

---

## 10. Tool Execution Lifecycle

Implemented in `services/tools/toolExecution.ts`:

1. **Locate tool**: by name or alias.
2. **Schema validation**: `tool.inputSchema.safeParse`.
3. **Tool-specific validation**: `tool.validateInput`.
4. **Pre-tool hooks**: `runPreToolUseHooks`.
5. **Permission decision**: `resolveHookPermissionDecision` → allow/ask/deny.
6. **Tool call**: `tool.call(...)` with progress streaming.
7. **Result mapping**: `mapToolResultToToolResultBlockParam` and persistence for large output.
8. **Post-tool hooks**: `runPostToolUseHooks` + final tool_result message.

This flow also manages telemetry, progress events, and blocking/interrupt behavior.

---

## 11. ANT-ONLY & Feature-Gated Tools

### ANT-only (USER_TYPE=ant)
- **ConfigTool**
- **REPLTool** (native REPL integration)

### Feature/flag gated (not exhaustive but relevant):
- **LSPTool** (`ENABLE_LSP_TOOL` env)
- **Enter/ExitWorktreeTool** (worktree mode enabled)
- **TaskCreate/TaskGet/TaskList/TaskUpdate** (TodoV2)
- **ScheduleCronTool** (AGENT_TRIGGERS)
- **RemoteTriggerTool** (AGENT_TRIGGERS_REMOTE)
- **SleepTool** (PROACTIVE/KAIROS)
- **PowerShellTool** (OS + shell enablement)
- **ToolSearchTool** (tool search threshold)

---

## 12. Tool Progress Reporting

Progress events are **typed** and streamed as `ProgressMessage<ToolProgressData>`; tool progress is filtered by `filterToolProgressMessages` in `Tool.ts`.

Examples:
- **BashTool** → `bash_progress` (output, lines, elapsedTimeSeconds, taskId).
- **AgentTool / SkillTool** → `agent_progress` / `skill_progress` (wraps normalized tool_use/tool_result messages).
- **TaskOutputTool** → `waiting_for_task` progress event.
- **MCPTool** → `mcp_progress` (ephemeral, excluded from transcript storage).

Ephemeral progress types (from `utils/sessionStorage.ts`):
`bash_progress`, `powershell_progress`, `mcp_progress`, `sleep_progress` (if enabled).

---

## Appendix: Sample Tool Patterns Observed

- **FileReadTool**: read-only, strict, token-aware, dedup by `readFileState` to avoid repeated content.
- **WebFetchTool**: permission rules by hostname, preapproved host allowlist, redirect handling.
- **WebSearchTool**: proxy to Anthropic web search tool with progress on each search result.
- **ToolSearchTool**: deferred tool discovery with name/description scoring + direct select: tool.
- **TaskOutputTool**: deprecated, wraps background task outputs for display.

---

### References
- `src/Tool.ts` — Tool types and defaults
- `src/tools.ts` — registry + gating
- `src/services/tools/toolExecution.ts` — execution lifecycle
- `src/tools/BashTool/BashTool.tsx` — execution + progress
- `src/tools/AgentTool/AgentTool.tsx` — agent spawning
- `src/tools/FileEditTool/FileEditTool.ts` — diff-based edits
- `src/tools/MCPTool/MCPTool.ts` + `src/services/mcp/client.ts` — MCP bridge
- `src/tools/SkillTool/SkillTool.ts` — skill execution
