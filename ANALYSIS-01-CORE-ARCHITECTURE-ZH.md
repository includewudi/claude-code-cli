# ANALYSIS-01-CORE-ARCHITECTURE — Claude Code CLI v2.1.88（模块 1）

> 范围：核心架构与启动流程
> 源码：/Users/wudi/data/code/ai_tools/research/claude-code-cli/src-restored/src

## 架构概览

高层模块与流程（启动路径 + 核心子系统）：

```mermaid
flowchart TD
  subgraph Entrypoints
    CLI[entrypoints/cli.tsx]
    INIT[entrypoints/init.ts]
    MAIN[main.tsx]
  end

  subgraph Core
    COMMANDS[commands.ts]
    TOOLS[tools.ts]
    TOOL[Tool.ts]
    CTX[context.ts]
    STATE[bootstrap/state.ts]
    APPSTATE[state/*]
    SETUP[setup.ts]
    HISTORY[history.ts]
    COST[cost-tracker.ts]
  end

  subgraph Services
    TOOL_EXEC[services/tools/toolExecution.ts]
    TOOL_ORCH[services/tools/toolOrchestration.ts]
  end

  CLI --> INIT --> MAIN
  MAIN --> COMMANDS
  MAIN --> TOOLS
  MAIN --> CTX
  MAIN --> STATE
  MAIN --> SETUP
  MAIN --> APPSTATE
  MAIN --> HISTORY
  MAIN --> COST
  TOOLS --> TOOL
  TOOL_EXEC --> TOOL
  TOOL_ORCH --> TOOL
  CTX --> STATE
  APPSTATE --> STATE
```

### 关键架构模式

- **快速路径分支 + 延迟导入**以保持低启动时间：`cli.tsx` 和 `main.tsx` 中的早期 argv 解析使用 `feature()` + 动态导入，仅在需要时加载重型模块。
- **条件编译**通过 `bun:bundle` 的 `feature('FLAG')` 实现，支持针对不同变体（coordinator、kairos、proactive 等）进行 tree-shaking 构建。
- **全局启动状态**（`bootstrap/state.ts`）集中管理跨模块的共享值（session ID、权限锁存器、缓存、遥测计数器）。
- **AppState store** 位于 `state/` 目录，管理 UI/交互运行时状态，而 `bootstrap/state` 保存底层进程状态。
- **Tool 系统**将工具定义（`Tool.ts`）与组装（`tools.ts`）解耦，编排在 `services/tools` 中完成。

## 启动流程（cli.tsx → init → main → Commander → REPL/print）

### 1) `entrypoints/cli.tsx`
`cli.tsx` 是一个**快速入口**调度器，包含多个提前退出路径。它使用 feature flag 和动态导入来最小化启动开销。

关键模式：

```ts
if (feature("ablation-baseline") && process.env.ABLATION_BASELINE) {
  // module-eval guard to stop early
}

if (process.argv.includes("--version")) {
  // fast version output
}

if (process.argv.includes("--dump-system-prompt")) {
  const { dumpSystemPrompt } = await import("../systemPrompt/dumpSystemPrompt.js");
  await dumpSystemPrompt();
  return;
}

if (process.argv.includes("--mcp")) {
  const { main } = await import("../mcp/cli.js");
  await main();
  return;
}

if (process.argv.includes("--daemon")) {
  const { startDaemon } = await import("../daemon/daemon.js");
  await startDaemon();
  return;
}

if (process.argv.includes("--bg")) {
  const { startBgSession } = await import("../bg/startBgSession.js");
  await startBgSession();
  return;
}

// fallthrough:
const { init } = await import("./init.js");
await init();
const { main } = await import("../main.js");
await main();
```

其他快速路径还包括 `--chrome`、`--claude-in-chrome`、`--bridge`、`--environment-runner`、`--self-hosted`、`--tmux-worktree`、模板等。注意：`cli.tsx` 还会在需要时为 CCR 设置 `COREPACK_ENABLE_STRICT` 和 `NODE_OPTIONS`。

### 2) `entrypoints/init.ts`
`init()` 执行**进程级初始化**，同时具有 memoize 保护（防止重复执行）。它包括：安全的 env 变量处理、CA 证书、优雅关闭钩子、1P 日志、OAuth 信息、JetBrains 检测、仓库检测，以及一组用于远程托管设置/策略限制的异步任务。

示例：

```ts
const init = memoize(async () => {
  await enableConfigs();
  setSafeEnvVars();
  setupCACerts();
  setupGracefulShutdown();
  setup1pLogging();
  await detectRepo();

  // remote managed settings + policy limits (promises reused later)
  loadRemoteManagedSettingsPromise = loadRemoteManagedSettings();
  loadPolicyLimitsPromise = loadPolicyLimits();

  setupMTLS();
  setupProxyAgents();
  preconnectAPI();
  setupWindowsShell();
  createScratchpad();
});
```

遥测初始化被延迟：

```ts
export async function initializeTelemetryAfterTrust() {
  const managed = await loadRemoteManagedSettingsPromise;
  if (managed.enableTelemetry) {
    const { initTelemetry } = await import("../telemetry/init.js");
    await initTelemetry();
  }
}
```

### 3) `main.tsx`
`main()` 是**中央编排器**：处理 argv，决定是交互模式还是无头模式，设置入口/clientType，初始化 Commander，加载 tools/commands，然后运行交互式 REPL 或 print 模式。

关键的早期步骤：

```ts
setupStartupProfiler();
readMDMRawSettings();
await prefetchKeychain();

const program = new Command();
program
  .name("claude")
  .usage("[command] [options]")
  .option("-p, --print", "print response and exit")
  .option("-q, --quiet", "disable streaming UI")
  // ... many options

program.hook("preAction", async () => {
  await init();
  process.title = "claude";
  // init logging sinks, plugin dir, migrations, remote settings
});
```

命令注册：

```ts
const commands = await getCommands();
for (const cmd of commands) {
  registerCommand(program, cmd);
}
```

然后进入 REPL/print 路径：

```ts
if (opts.print) {
  await runPrintMode(...);
} else {
  await runInteractiveREPL(...);
}
```

### 4) Commander.js 集成
CLI 使用 `commander` 处理所有子命令。`main.tsx` 构建 `program`，绑定选项，使用 `preAction` 确保 `init()` 和共享设置在每个命令执行前运行。

### 5) REPL 与 Print 模式
- **Print** 模式：非交互式，输出最终响应。
- **交互式** REPL：基于 ink 的 UI，有状态应用，多个 Context Provider（队列、通知、覆盖层）。

## 命令注册（86 个子命令 + 42 个工具）

命令在 `commands.ts` 中通过 feature flag 和动态导入组装。

```ts
const COMMANDS = memoize(async () => {
  const commands: CommandDef[] = [
    await import("./commands/agent.js"),
    await import("./commands/chat.js"),
    await import("./commands/doctor.js"),
    // ... many more
  ];

  if (feature("kairos")) {
    commands.push(await import("./commands/kairos.js"));
  }

  return commands;
});

export async function getCommands() {
  const builtins = await COMMANDS();
  const skillCommands = await getSkillToolCommands();
  const workflowCommands = await getWorkflowCommands();
  return [...builtins, ...skillCommands, ...workflowCommands];
}
```

`getCommands()` 合并：内置命令 + 打包的 skill 命令 + 插件 skill 命令 + 动态 skill 命令 + 工作流命令。它还暴露了过滤器：远程安全命令集和 bridge 安全命令集（如 `getRemoteSafeCommands`、`getBridgeSafeCommands`）。

**工具**（约 42 个内置工具）在 `tools.ts` 中单独注册。这些不是 Commander 子命令，而是 assistant 运行时的工具定义。

```ts
const BASE_TOOLS = [
  await import("./tools/assistantTask.js"),
  await import("./tools/bash.js"),
  await import("./tools/read.js"),
  // ... tools list
];

export async function getAllBaseTools() {
  return (await Promise.all(BASE_TOOLS)).map(m => m.default);
}

export async function getTools(opts: ToolLoadOptions) {
  const tools = await getAllBaseTools();
  if (opts.simpleMode) return filterSimpleTools(tools);
  return tools;
}
```

`assembleToolPool()` 将内置工具与 MCP 工具合并，并确保**工具前缀有序排列**以保持 prompt cache 稳定性。

## Context 系统（getSystemContext / getUserContext）

`context.ts` 定义了两个核心 Context Provider，具有 memoize 和缓存感知能力。

```ts
export const getSystemContext = memoize(async ({ cwd, isBare }) => {
  if (isBare) return "";
  const status = await getGitStatus(cwd);
  const cacheBreaker = getSystemContextCacheBreaker();
  return renderSystemContext({ status, cacheBreaker });
});

export const getUserContext = memoize(async ({ cwd, isBare }) => {
  if (isBare) return "";
  const claudeMd = await loadClaudeMd(cwd);
  return renderUserContext({
    claudeMd,
    currentDate: new Date().toISOString(),
  });
});
```

值得注意的细节：
- 使用 `bootstrap/state` 缓存 CLAUDE.md 内容。
- 尊重 "bare" 模式（无仓库上下文）。
- System context 包含 **git status** 和一个 cache breaker，确保 prompt cache 的正确性。

## 状态管理

两层架构：
1) **全局启动状态**位于 `bootstrap/state.ts`（进程/全局缓存、session ID、权限）。
2) **AppState** 位于 `state/`，用于交互式 UI 逻辑。

### bootstrap/state.ts（全局）

```ts
let state = {
  sessionId: undefined,
  toolPermissionContext: undefined,
  systemPromptCache: new Map(),
  claudeMdCache: undefined,
  // ... many fields
};

export function setSessionId(id: string) {
  state.sessionId = id;
}

export function getSystemPromptCache() {
  return state.systemPromptCache;
}
```

### AppState（交互式）

`state/AppStateStore.ts` 定义了完整的运行时应用状态结构和默认值；`state/AppState.tsx` 提供 React Context 和 Hook。

```ts
export type AppState = {
  mode: "interactive" | "print";
  input: string;
  messages: Message[];
  // ... lots of UI & runtime flags
};

export function getDefaultAppState(): AppState {
  return {
    mode: "interactive",
    input: "",
    messages: [],
    // ... defaults
  };
}
```

`onChangeAppState.ts` 在状态变更时同步权限模式、持久化设置、重新应用 env 覆盖。

## 类型系统（Tool / Command / Message / Permission）

### Tool（Tool.ts）

```ts
export type Tool = {
  name: string;
  description: string;
  run: (input: unknown, ctx: ToolUseContext) => Promise<ToolResult>;
  inputSchema?: JSONSchema;
  // ... more fields
};

export function buildTool(tool: Partial<Tool> & Pick<Tool, "name" | "run">): Tool {
  return {
    description: "",
    inputSchema: { type: "object", properties: {} },
    ...tool,
  };
}
```

### Command（types/command.ts）

```ts
export interface CommandDef {
  name: string;
  description: string;
  run: (opts: CommandRunOptions) => Promise<void>;
  // ... flags for visibility/availability
}
```

### Message 类型
在恢复的代码树中，`types/message.ts` 缺失；消息类型通过 `utils/messages.ts` 引用。这应在分析中注明，作为恢复产物的已知缺失。

### Permission 类型
`types/permissions.ts` 定义了权限模型和安全模式。示例：

```ts
export type PermissionMode = "ask" | "auto" | "blocked";
```

权限还被嵌入到 `ToolPermissionContext`（Tool.ts）和 `bootstrap/state` 中。

## 配置加载（env 变量、MDM、Keychain、GrowthBook、策略限制）

多源配置在 `init()` + `main()` 的 preAction 钩子中组装：

- **环境变量**：init 中的 `setSafeEnvVars()`。
- **MDM**：`main.tsx` 中的 `readMDMRawSettings()`（早期执行）。
- **Keychain**：`main.tsx` pre-init 阶段的 `prefetchKeychain()`。
- **GrowthBook**：通过 `feature()` 和 GrowthBook 使用的 feature flag 配置。
- **策略限制**：`loadPolicyLimits()` 在 init 中启动，在 `main()` 设置期间等待完成。
- **远程托管设置**：`loadRemoteManagedSettings()` 在 init 中启动，然后等待完成以确定遥测、限制和策略。

```ts
await init();
const managedSettings = await loadRemoteManagedSettingsPromise;
const policyLimits = await loadPolicyLimitsPromise;
```

这种设计避免了阻塞早期 CLI 启动，同时保证设置在命令执行前就绪。

## Feature Flag 系统（bun:bundle feature()）

`feature()` 从 `bun:bundle` 导入，广泛用于守卫导入和行为。示例：

```ts
if (feature("coordinator_mode")) {
  // coordinator-only command/tool variants
}

if (feature("kairos")) {
  commands.push(await import("./commands/kairos.js"));
}
```

值得注意的 flag：
- **COORDINATOR_MODE**（工具和命令过滤）
- **KAIROS**（命令 + 功能）
- **PROACTIVE**（主动式 CLI 行为）
- **CHICAGO**（MCP / 连接器）

这支持通过死代码消除实现多种构建变体。

## 设计决策（从代码推断）

1) **启动性能优先**：大量使用早期 argv 检查 + 动态导入，确保 `--version`、`--help` 和一次性命令的快速执行。
2) **安全/策略门控**：权限和策略限制在重型操作前从多个源加载。这便于遵守企业 MDM/远程设置。
3) **关注点分离**：工具、命令、上下文和状态被拆分到专用模块。`main.tsx` 负责协调，但不定义具体行为。
4) **缓存稳定性**：`assembleToolPool()` 中工具前缀排序确保 LLM 上下文的 prompt cache 稳定性。
5) **可插拔性**：Skill 工具和工作流被合并到命令列表；MCP 工具被合并到工具池。

## 依赖关系图（核心到工具/服务/组件）

- `main.tsx` 依赖：`commands.ts`、`tools.ts`、`setup.ts`、`context.ts`、`state/*`、`bootstrap/state.ts`、`history.ts`、`cost-tracker.ts`。
- `commands.ts` 依赖：各个命令模块 + skill 工具 + 工作流 + feature flag。
- `tools.ts` 依赖：工具模块 + feature flag + MCP 配置。
- `Tool.ts` 被 `tools.ts`、`toolExecution.ts`、`toolOrchestration.ts` 依赖。
- `context.ts` 依赖：git status、CLAUDE.md 加载器、bootstrap state。
- `state/` 依赖：UI context、消息类型，并响应设置/权限变更。

## 值得注意的实现细节

- `cli.tsx` 在早期为 CCR 和 Node 行为设置 **COREPACK** 和 **NODE_OPTIONS**。
- `main.tsx` 在 Commander 解析前重写 argv 以处理 `cc://` URI，并处理 `ssh` 入口点。
- `main.tsx` 中的 **无头模式**初始化轻量级 AppState，并为每个服务端构建 MCP 客户端。
- `tools.ts` 合并 MCP 工具集，并在需要 JSON Schema 时添加合成输出工具。
- `context.ts` 在 bootstrap state 中缓存 CLAUDE.md 以避免重复 IO。
- 恢复的代码树中缺少 `types/message.ts` / `types/tools.ts`（类型在其他地方被引用）。

---

### 引用的源文件
- entrypoints/cli.tsx
- entrypoints/init.ts
- main.tsx
- commands.ts
- tools.ts
- Tool.ts
- context.ts
- bootstrap/state.ts
- state/*
- setup.ts
- history.ts
- cost-tracker.ts
- constants/tools.ts
- services/tools/toolExecution.ts
- services/tools/toolOrchestration.ts
