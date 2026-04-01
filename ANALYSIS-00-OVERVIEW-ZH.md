# Claude Code CLI v2.1.88 — 总览与架构概览

> **来源**: 从 `@anthropic-ai/claude-code@2.1.88` npm 包的 source map (`cli.js.map`) 中还原
> **构建日期**: 2026-03-30T21:59:52Z
> **还原文件**: 共 4,756 个（其中 `src/` 下 1,902 个）
> **总行数**: 514,587

---

## 高层架构

```mermaid
flowchart TD
    subgraph Entrypoints["入口 (cli.tsx → init → main)"]
        CLI[cli.tsx<br/>快速路径分发器]
        INIT[init.ts<br/>进程初始化]
        MAIN[main.tsx<br/>Commander + REPL/Print]
    end

    subgraph Core["核心层"]
        TOOLS_REG[tools.ts<br/>42 个工具注册表]
        CMDS_REG[commands.ts<br/>86 个命令注册表]
        TOOL_DEF[Tool.ts<br/>工具接口]
        TASK_SYS[Task.ts + tasks.ts<br/>任务系统]
        CTX[context.ts<br/>系统/用户上下文]
        STATE_BOOT[bootstrap/state.ts<br/>全局状态]
    end

    subgraph UI["UI 层 (React + 自定义 Ink)"]
        INK[ink/<br/>自定义渲染器]
        REPL[screens/REPL.tsx<br/>主 TUI 界面]
        COMPS[components/<br/>消息、输入、差异展示]
        HOOKS[hooks/<br/>100+ 自定义 Hook]
        APPSTATE[state/<br/>AppState Store]
    end

    subgraph Services["服务层"]
        API[api/<br/>客户端 + 重试]
        MCP[mcp/<br/>多传输客户端]
        ANALYTICS[analytics/<br/>Datadog + GrowthBook]
        COMPACT[compact/<br/>上下文压缩]
        MEMORY[SessionMemory + extractMemories]
        PLUGINS[plugins/<br/>市场]
        POLICY[policyLimits + remoteManagedSettings]
        LSP_SVC[lsp/<br/>语言服务器]
        OAUTH[oauth/<br/>PKCE 流程]
    end

    subgraph Agents["多 Agent 系统"]
        AGENT_TOOL[AgentTool<br/>子 Agent 生成器]
        SKILL_TOOL[SkillTool<br/>技能执行器]
        AGENTS_DEF[Agent 定义<br/>.md frontmatter]
        SKILLS_DEF[Skills<br/>.claude/skills/]
        SWARM[Swarm/Teams<br/>tmux/进程内]
        COORD[协调者模式]
    end

    subgraph Network["桥接/远程/网络"]
        BRIDGE[bridge/<br/>Env + Env-less 桥接]
        REMOTE[remote/<br/>WebSocket 会话]
        SERVER[server/<br/>直连]
        PROXY[upstreamproxy/<br/>企业代理]
        TELEPORT[Teleport<br/>会话迁移]
        MCP_SERVER[MCP Server 模式<br/>stdio]
    end

    subgraph Utils["工具模块 (564 个文件)"]
        SETTINGS[settings/<br/>5 层来源合并]
        PERMS[permissions/<br/>规则 + 分类器]
        AUTH[auth.ts<br/>OAuth + API Key]
        CONFIG[config.ts<br/>全局/项目配置]
        MESSAGES[messages.ts<br/>消息构建器]
        THINKING[thinking.ts + effort.ts]
        PLATFORM[platform.ts<br/>操作系统检测]
    end

    subgraph Special["特殊模块"]
        VIM[vim/<br/>状态机]
        KEYS[keybindings/<br/>组合键 + 自定义]
        MEMDIR[memdir/<br/>MEMORY.md 系统]
        VOICE[voice/<br/>音频采集]
        MIGRATE[migrations/<br/>配置迁移]
        NATIVE[native-ts/<br/>TS 移植]
        QUERY[query/<br/>回合生命周期]
    end

    CLI --> INIT --> MAIN
    MAIN --> TOOLS_REG & CMDS_REG & CTX & STATE_BOOT
    MAIN --> REPL
    REPL --> COMPS & HOOKS & APPSTATE
    HOOKS --> APPSTATE & TOOLS_REG & CMDS_REG
    TOOLS_REG --> TOOL_DEF
    TOOL_DEF --> API & MCP
    AGENT_TOOL --> TASK_SYS & AGENTS_DEF & SWARM
    SKILL_TOOL --> SKILLS_DEF
    BRIDGE --> REMOTE & API
    MCP --> OAUTH
    HOOKS -.-> PERMS & SETTINGS
    APPSTATE -.-> STATE_BOOT
```

---

## 模块索引

| # | 模块 | 报告 | 文件数 | 行数 | 核心内容 |
|---|------|------|------:|------:|----------|
| 01 | 核心架构与启动 | [ANALYSIS-01](ANALYSIS-01-CORE-ARCHITECTURE.md) | ~30 | ~5K | 启动流程、特性开关、配置加载、`bun:bundle feature()` |
| 02 | 工具系统 | [ANALYSIS-02](ANALYSIS-02-TOOLS-SYSTEM.md) | 184 | 51K | 42 个工具、Tool 接口、权限模型、执行生命周期 |
| 03 | 命令系统 | [ANALYSIS-03](ANALYSIS-03-COMMANDS-SYSTEM.md) | ~90 | ~15K | 86 个斜杠命令、注册、技能/插件合并、远程安全过滤 |
| 04 | UI 组件 | [ANALYSIS-04](ANALYSIS-04-UI-COMPONENTS.md) | 389 | 82K | 自定义 Ink 运行时、REPL 界面、消息、权限、差异展示、主题 |
| 05 | 服务层 | [ANALYSIS-05](ANALYSIS-05-SERVICES-LAYER.md) | 130 | 54K | MCP（最复杂）、API 客户端、分析、记忆、插件、LSP |
| 06 | Hook 与状态 | [ANALYSIS-06](ANALYSIS-06-HOOKS-STATE.md) | ~120 | ~30K | 100+ 个 Hook、AppState Store、权限管道、消息流 |
| 07 | 工具子系统 | [ANALYSIS-07](ANALYSIS-07-UTILS-SUBSYSTEMS.md) | 564 | 181K | 设置 5 层来源合并、权限规则、认证、thinking/effort |
| 08 | Agent/任务/技能 | [ANALYSIS-08](ANALYSIS-08-AGENT-TASK-SYSTEM.md) | ~80 | ~25K | 7 种任务类型、Agent 定义、技能、Swarm/Teams、协调者、Buddy |
| 09 | 桥接/远程 | [ANALYSIS-09](ANALYSIS-09-BRIDGE-REMOTE.md) | ~40 | ~12K | 桥接协议 (v1/v2)、WebSocket 会话、Teleport、上游代理 |
| 10 | 特殊模块 | [ANALYSIS-10](ANALYSIS-10-SPECIAL-MODULES.md) | ~50 | ~15K | Vim 模式、快捷键、memdir、语音、迁移、native-ts 移植 |

---

## 跨模块依赖图

```mermaid
flowchart LR
    M01[01 核心] --> M02[02 工具]
    M01 --> M03[03 命令]
    M01 --> M06[06 Hook/状态]
    M02 --> M05[05 服务]
    M02 --> M08[08 Agent/任务]
    M03 --> M10[10 特殊]
    M04[04 UI] --> M06
    M04 --> M02
    M05 --> M07[07 工具]
    M06 --> M02
    M06 --> M05
    M06 --> M07
    M08 --> M02
    M08 --> M05
    M09[09 桥接] --> M05
    M09 --> M06
    M10 --> M06
    M07 --> M01
```

---

## 关键架构模式

### 1. 条件编译 (`bun:bundle`)
CLI 使用 `bun:bundle` 提供的 `feature('FLAG')` 进行死代码消除，支持不同构建变体：
- **COORDINATOR_MODE** — 多 Agent 协调者
- **KAIROS** — 主动式 Agent 特性
- **PROACTIVE** — 主动式 CLI 行为
- **VOICE_MODE** — 语音输入
- **WORKFLOW_SCRIPTS** — 工作流自动化
- **AGENT_TRIGGERS** — 定时/cron 任务
- **FORK_SUBAGENT** — 实验性 fork 模式

### 2. 快速路径启动
`cli.tsx` 通过动态 import 处理早期退出场景（`--version`、`--mcp`、`--daemon`、`--bg`、`--bridge`），避免为单用途调用加载完整应用。`init()` 使用 memoize 缓存，并将耗时操作（遥测、远程设置）延迟到后续 Promise 中执行。

### 3. 以工具为中心的设计
模型能做的所有事情都是一个 **Tool**，遵循统一接口：输入 schema、权限检查、执行、进度流式传输和结果渲染。42 个内置工具在运行时通过 `assembleToolPool()` 与 MCP 工具合并，并使用排序前缀保持 prompt 缓存稳定性。

### 4. 多源设置
设置从 6 个来源合并，具有明确的优先级：
1. 插件设置（最低）
2. 用户设置 (`~/.claude/settings.json`)
3. 项目设置 (`.claude/settings.json`)
4. 本地设置 (`.claude/settings.local.json`)
5. Flag/SDK 设置
6. 策略/托管设置（最高）

策略设置在远程托管、MDM、文件投放、HKCU 之间采用首个来源优先的策略。

### 5. 权限管道
每次工具调用都经过多阶段管道处理：
1. 配置允许/拒绝规则
2. 工具特定的 `checkPermissions()`
3. 安全检查（`.git`、shell 配置）— 免于绕过
4. 模式覆盖（plan、bypass）
5. 分类器（自动模式、bash 置信度）
6. 交互式对话框 / CCR 桥接 / Swarm Leader

### 6. 多 Agent / Swarm
`AgentTool` 通过 4 种路径生成子 Agent：
- **同步前台**（阻塞式，可自动转后台）
- **异步后台** (`LocalAgentTask`)
- **队友**（tmux 窗格或通过 `AsyncLocalStorage` 进程内）
- **远程**（CCR teleport，仅限 ant 模式）

Teams 通过邮箱、文件系统权限同步和任务列表进行协调。

### 7. React + 自定义 Ink TUI
整个终端 UI 基于 React，使用 **Ink 的自定义分支** (`src/ink/`)，具备：
- 带备选屏幕安全性的自定义渲染器
- 虚拟化消息列表
- 主题系统（通过 OSC 11 自动检测深色/浅色模式）
- 100+ 个驱动状态、权限、通知和输入的 Hook

### 8. MCP 作为一等集成
MCP 是架构上最复杂的子系统：
- 6+ 种传输类型（stdio、SSE、streamable HTTP、WS、IDE、进程内）
- OAuth 发现 (RFC 9728/8414) + PKCE + XAA token 交换
- 来自 claude.ai + 官方注册表的服务器注册
- 工具标准化、截断策略、重连处理

---

## 关键数据

| 指标 | 数值 |
|------|------|
| 还原文件总数 | 4,756 |
| 源文件数 (`src/`) | 1,902 |
| 代码总行数 | 514,587 |
| 内置工具 | 42 |
| 斜杠命令 | 86+ |
| 自定义 Hook | 100+ |
| 服务 | 20+ |
| 任务类型 | 7 |
| MCP 传输协议 | 6+ |
| 设置来源 | 6 |
| 特性开关 | 10+ |
| 仅内部可用命令 | 20+ |

---

## 构建与运行时

- **打包器**: Bun（`bun:bundle`，使用 `feature()` 进行条件编译）
- **运行时**: Node.js（兼容 Bun）
- **UI 框架**: React + 自定义 Ink（分叉的终端渲染器）
- **类型系统**: TypeScript + Zod schema
- **原生回退**: Rust/C++ 模块的纯 TS 移植（模糊搜索、语法差异、Yoga 布局）
- **认证**: OAuth PKCE + API Key + Keychain + 安全存储
- **分析**: Datadog + GrowthBook 特性开关

---

## 安全模型要点

- **权限管道** 对敏感路径设置免于绕过的安全检查
- **策略设置** 覆盖所有用户/项目设置
- **密钥扫描** 在团队记忆同步前执行
- **OAuth + PKCE** 使用本地回调进行认证
- **会话入口** 使用短期 JWT，带刷新调度
- **上游代理** 使用固定的 CA 证书包和 `CONNECT-over-WebSocket`
- **沙箱** 支持工具执行隔离
- **MCP 认证**: RFC 9728 发现 + PKCE + XAA token 交换

---

## 未还原的文件

- `types/message.ts` — 消息类型被引用但不在 `sourcesContent` 中
- `types/tools.ts` — 工具类型被引用但不在 `sourcesContent` 中
- 工作流实现（`WorkflowTool`、`LocalWorkflowTask`）— 特性开关控制，可能属于单独构建
- Monitor MCP 实现 — 在类型中被引用但未还原

---

*由 10 个模块化分析报告生成。每份报告提供其模块的详细架构、代码片段、Mermaid 图表和设计决策分析。*
