# ANALYSIS-01-CORE-ARCHITECTURE — Claude Code CLI v2.1.88 (Module 1)

> Scope: Core Architecture & Startup Flow
> Source: /Users/wudi/data/code/ai_tools/research/claude-code-cli/src-restored/src

## Architecture Overview

High-level modules and flow (startup path + core subsystems):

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

### Key Architectural Patterns

- **Fast-path branching + lazy imports** to keep startup time low: early argv parsing in `cli.tsx` and `main.tsx` uses `feature()` + dynamic import to avoid loading heavy modules unless needed.
- **Conditional compilation** via `feature('FLAG')` from `bun:bundle` to allow tree-shaken builds for variants (coordinator, kairos, proactive, etc.).
- **Global bootstrap state** (`bootstrap/state.ts`) centralizes shared, cross-module values (session IDs, permission latches, caches, telemetry counters).
- **AppState store** in `state/` manages UI/interactive runtime state, while `bootstrap/state` holds low-level process state.
- **Tool system** decouples tool definitions (`Tool.ts`) from assembly (`tools.ts`), with orchestration in `services/tools`.

## Startup Flow (cli.tsx → init → main → Commander → REPL/print)

### 1) `entrypoints/cli.tsx`
`cli.tsx` is a **fast-entry** dispatcher with multiple early exit paths. It uses feature flags and dynamic imports to minimize startup cost.

Key patterns:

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

Other fast-paths include `--chrome`, `--claude-in-chrome`, `--bridge`, `--environment-runner`, `--self-hosted`, `--tmux-worktree`, templates, etc. Note: `cli.tsx` also sets `COREPACK_ENABLE_STRICT` and `NODE_OPTIONS` for CCR when needed.

### 2) `entrypoints/init.ts`
`init()` performs **process-level initialization** while staying memoized (prevents double run). It includes: safe env var handling, CA certs, graceful shutdown hooks, 1P logging, OAuth info, JetBrains detection, repo detection, and a set of async tasks for remote-managed settings/policy limits.

Examples: 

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

Telemetry init is deferred: 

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
`main()` is the **central orchestrator**: processes argv, decides interactive vs headless, sets entrypoint/clientType, sets up commander, loads tools/commands, and runs interactive REPL or print-mode.

Key early steps:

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

Command registration: 

```ts
const commands = await getCommands();
for (const cmd of commands) {
  registerCommand(program, cmd);
}
```

Then REPL/print path: 

```ts
if (opts.print) {
  await runPrintMode(...);
} else {
  await runInteractiveREPL(...);
}
```

### 4) Commander.js Integration
The CLI uses `commander` for all subcommands. `main.tsx` builds `program`, wires options, uses `preAction` to ensure `init()` and shared setup run before every command.

### 5) REPL vs Print Mode
- **Print** mode: non-interactive, outputs final response.
- **Interactive** REPL: ink-based UI, stateful app, multiple context providers (queues, notifications, overlays).

## Command Registration (86 subcommands + 42 tools)

Commands are assembled in `commands.ts` with feature flags and dynamic imports.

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

`getCommands()` merges: built-ins + bundled skills + plugin skills + dynamic skill commands + workflows. It also exposes filters: remote-safe and bridge-safe command sets (e.g., `getRemoteSafeCommands`, `getBridgeSafeCommands`).

**Tools** (≈42 built-in tools) are registered separately in `tools.ts`. These are not Commander subcommands but are tool definitions for the assistant runtime.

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

`assembleToolPool()` merges built-in tools with MCP tools and ensures **sorted tool prefixes** for prompt cache stability.

## Context System (getSystemContext / getUserContext)

`context.ts` defines the two core context providers, memoized and cache-aware.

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

Notable details: 
- Uses `bootstrap/state` to cache CLAUDE.md content.
- Respects “bare” mode (no repo context).
- System context includes **git status** and a cache breaker for prompt caching correctness.

## State Management

Two layers: 
1) **Global bootstrap state** in `bootstrap/state.ts` (process/global caches, session IDs, permissions).
2) **AppState** in `state/` for interactive UI logic.

### bootstrap/state.ts (global)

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

### AppState (interactive)

`state/AppStateStore.ts` defines the full runtime app state shape and default values; `state/AppState.tsx` provides React context and hooks.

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

`onChangeAppState.ts` syncs permission mode, persists settings, and re-applies env overrides on change.

## Type System (Tool / Command / Message / Permission)

### Tool (Tool.ts)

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

### Command (types/command.ts)

```ts
export interface CommandDef {
  name: string;
  description: string;
  run: (opts: CommandRunOptions) => Promise<void>;
  // ... flags for visibility/availability
}
```

### Message types
In the restored tree, `types/message.ts` is missing; message types are referenced via `utils/messages.ts`. This should be noted in analysis as a restored artifact.

### Permission types
`types/permissions.ts` defines permission models and safety modes. Example: 

```ts
export type PermissionMode = "ask" | "auto" | "blocked";
```

Permissions are also embedded in `ToolPermissionContext` (Tool.ts) and `bootstrap/state`.

## Configuration Loading (env vars, MDM, Keychain, GrowthBook, policy limits)

Multi-source config is assembled during `init()` + `main()` preAction hook: 

- **Environment**: `setSafeEnvVars()` in init.
- **MDM**: `readMDMRawSettings()` in `main.tsx` (early).
- **Keychain**: `prefetchKeychain()` in `main.tsx` pre-init.
- **GrowthBook**: feature flag configuration used via `feature()` and GrowthBook.
- **Policy limits**: `loadPolicyLimits()` is kicked in init and awaited during `main()` setup.
- **Remote managed settings**: `loadRemoteManagedSettings()` in init, then awaited to determine telemetry, restrictions, and policy.

```ts
await init();
const managedSettings = await loadRemoteManagedSettingsPromise;
const policyLimits = await loadPolicyLimitsPromise;
```

This design avoids blocking early CLI startup while still guaranteeing settings are ready before command execution.

## Feature Flag System (bun:bundle feature())

`feature()` is imported from `bun:bundle` and used extensively to guard imports and behavior. Example: 

```ts
if (feature("coordinator_mode")) {
  // coordinator-only command/tool variants
}

if (feature("kairos")) {
  commands.push(await import("./commands/kairos.js"));
}
```

Notable flags referenced: 
- **COORDINATOR_MODE** (tools and command filtering)
- **KAIROS** (commands + features)
- **PROACTIVE** (proactive CLI behavior)
- **CHICAGO** (MCP / connectors)

This enables multiple build variants with dead-code elimination.

## Design Decisions (Inferred from Code)

1) **Startup performance priority**: Extensive use of early argv checks + dynamic imports ensures fast operations for `--version`, `--help`, and one-off commands.
2) **Safety / policy gating**: Permissions and policy limits are loaded from multiple sources before heavy operations. This makes it easier to comply with enterprise MDM/remote settings.
3) **Separation of concerns**: Tools, commands, contexts, and state are split into dedicated modules. `main.tsx` coordinates but does not define behaviors.
4) **Cache stability**: Tool prefixes sorted in `assembleToolPool()` ensures prompt cache stability for LLM context.
5) **Pluggability**: Skill tools and workflows are merged into command lists; MCP tools are merged into tool pool.

## Dependency Map (Core to Tools/Services/Components)

- `main.tsx` depends on: `commands.ts`, `tools.ts`, `setup.ts`, `context.ts`, `state/*`, `bootstrap/state.ts`, `history.ts`, `cost-tracker.ts`.
- `commands.ts` depends on: individual command modules + skill tools + workflows + feature flags.
- `tools.ts` depends on: tool modules + feature flags + MCP configuration.
- `Tool.ts` is depended on by `tools.ts`, `toolExecution.ts`, `toolOrchestration.ts`.
- `context.ts` depends on: git status, CLAUDE.md loader, bootstrap state.
- `state/` depends on: UI contexts, message types, and reacts to settings/permissions.

## Noteworthy Implementation Details

- `cli.tsx` sets **COREPACK** and **NODE_OPTIONS** early for CCR and Node behaviors.
- `main.tsx` rewrites argv for `cc://` URIs and handles `ssh` entrypoints before commander parsing.
- **Headless mode** in `main.tsx` initializes a lightweight AppState and builds MCP clients per server.
- `tools.ts` merges MCP tool sets and adds a synthetic output tool when JSON schema is required.
- `context.ts` caches CLAUDE.md in bootstrap state to avoid repeated IO.
- Restored tree missing `types/message.ts` / `types/tools.ts` (types referenced elsewhere).

---

### Source Files Referenced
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
