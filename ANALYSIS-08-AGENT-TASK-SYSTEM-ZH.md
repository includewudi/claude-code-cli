# ANALYSIS-08 — Agent/Task/Skill 多智能体系统 (Claude Code CLI v2.1.88)

> 范围：src-restored/src 中的 Task 及多智能体 task/skill/teammate 系统。来源包括 Task.ts、tasks.ts、tasks/*、tools/AgentTool、tools/SkillTool、utils/swarm、utils/teammate、coordinator mode、buddy，以及 task/skill 相关工具。

## 1. 多智能体架构概览

Claude Code 的多智能体系统围绕一个**统一的 Task 注册表**（Task.ts + tasks.ts）和一个 **AgentTool** 构建。AgentTool 可以通过三种模式生成子智能体：同步（前台）、异步（后台任务）和多智能体队友（swarm）。子智能体通过 `runAgent()` 运行，在 AppState 中以任务形式表示（`local_agent`、`remote_agent`、`in_process_teammate` 等），其进度、输出和生命周期事件通过 TaskOutput 文件和任务通知进行流式传输。

**核心层级**

- **Task 层**：Task 接口 + TaskStateBase + 各任务实现（local shell、local agent、remote agent、in-process teammate、dream、workflow/monitor）。
- **AgentTool**：生成子智能体的入口；负责选择智能体定义、设置 prompt/工具池、处理 worktree/remote 隔离、注册任务。
- **runAgent()**：执行智能体循环；处理 system/user 上下文、权限模式、工具过滤、MCP 服务器、skill 预加载、transcript 持久化。
- **Swarm/team 层**：team 文件 + tmux/in-process 后端；队友可以被生成/管理，拥有各自的团队任务列表和邮箱。

## 2. Task 系统

### 2.1 基础 Task 接口 (Task.ts)

- **TaskType**：`local_bash`、`local_agent`、`remote_agent`、`in_process_teammate`、`local_workflow`、`monitor_mcp`、`dream`。
- **TaskStatus**：`pending`、`running`、`completed`、`failed`、`killed`。
- **TaskStateBase**：核心字段，包括 id、type、status、description、toolUseId、开始/结束时间、输出文件路径和偏移量、通知标志。
- **Task 接口**：最小化契约 `{ name, type, kill(taskId, setAppState) }`。
- **generateTaskId(type)**：按类型添加前缀（`b`、`a`、`r`、`t`、`w`、`m`、`d`）+ 8 位随机字符。

### 2.2 Task 注册表 (tasks.ts)

- `getAllTasks()` 返回 LocalShellTask、LocalAgentTask、RemoteAgentTask、DreamTask，以及可选的（受 feature flag 控制的）LocalWorkflowTask 和 MonitorMcpTask。
- `getTaskByType(type)` 分发到正确的 Task 实现进行 kill/stop 操作。

### 2.3 Task 类型

- **LocalShellTask**（`local_bash`）
  - 生成 shell 命令，将输出写入 TaskOutput 文件，支持前台→后台切换。
  - Watchdog 检测交互式提示并发出通知。
  - 使用 `enqueueShellNotification` 发送 `<task-notification>` 更新。
- **LocalAgentTask**（`local_agent`）
  - 表示后台子智能体（由 AgentTool 生成）。
  - 跟踪进度（工具调用次数、token 用量、近期活动）、通知和 UI 面板保留信息。
  - 支持前台注册（用于可能的自动转后台）、异步后台执行和摘要生成。
- **RemoteAgentTask**（`remote_agent`）
  - 表示 CCR/Claude.ai 远程会话。
  - 轮询远程会话事件，将日志流式写入输出文件，处理完成检查器。
  - 支持特殊模式：`ultraplan`、`ultrareview`、`autofix-pr`、`background-pr`。
- **InProcessTeammateTask**（`in_process_teammate`）
  - 队友在同一进程中运行（AsyncLocalStorage 上下文）。
  - 拥有身份标识（`agentName@teamName`）、plan-mode 审批、idle/active 状态和会话镜像。
- **DreamTask**（`dream`）
  - 将 auto-dream 记忆整合作为后台任务暴露，供 UI 可见。
  - 跟踪阶段（starting/updating）、涉及的文件、近期的轮次，可被 kill。
- **LocalWorkflowTask**（`local_workflow`，受 feature flag 控制）
  - 在本次恢复的代码树中不存在，但在注册表/类型和 SDK progress emitter 中有引用。它可能管理 workflow 脚本，拥有逐步进度。
- **MonitorMcpTask**（`monitor_mcp`，受 feature flag 控制）
  - 在本次恢复的代码树中不存在，但在任务类型和 `runAgent()` 清理逻辑中有引用，暗示这是一个将 MCP monitor 工具输出桥接到任务生命周期的监控任务。

## 3. AgentTool 深度剖析 (tools/AgentTool)

### 3.1 工具 Schema

- **输入**（基础）：`description`、`prompt`、`subagent_type`、`model`、`run_in_background`。
- **多智能体参数**：`name`（队友名称）、`team_name`、`mode`（权限模式）、`isolation`（`worktree` 或 `remote`）、`cwd`。
- Schema 随 feature flag 变化（`KAIROS`、`FORK_SUBAGENT`、禁用后台任务）。

### 3.2 智能体选择与过滤

- 从活跃智能体列表（内置 + 自定义 + 插件）中按 `subagent_type` 选择智能体定义。
- 应用拒绝规则（`Agent(AgentName)` 语法）和 MCP 要求。
- Fork 实验：省略 `subagent_type` 会触发 **forked subagent** 路径（继承完整会话和系统 prompt）。

### 3.3 执行路径

**A) 队友生成 (swarm)**
- 当 `team_name` 和 `name` 被设置时触发。
- 调用 `spawnTeammate()`（tmux 或 in-process 后端）。
- 返回 `teammate_spawned` 结果（内部类型）。

**B) 远程隔离** (ant-only)
- 如果智能体隔离模式为 `remote`，使用 `teleportToRemote()` 并注册 `RemoteAgentTask`。
- 返回 `remote_launched`，包含 session URL + 输出文件。

**C) 本地智能体（异步后台）**
- 在 AppState 中注册 `LocalAgentTask`（`registerAsyncAgent`）。
- 运行 `runAsyncAgentLifecycle` → 流式传输消息、更新进度、完成任务、发出通知。
- 任务输出通过符号链接（TaskOutput）链接到 transcript 文件。

**D) 本地智能体（同步前台）**
- 同步运行智能体循环，注册前台任务，使其可以在超时或用户操作（Ctrl+B）后转为后台。
- 可以通过 GrowthBook gate 或环境变量自动转后台。

### 3.4 工具转发与进度

- 子智能体通过 `assembleToolPool` + `resolveAgentTools`（过滤不允许的工具、确保异步安全）获得自己的工具池。
- AgentTool 转发进度事件（`tool_progress`），并使用每个工具的 `getActivityDescription`。
- 通知包含摘要 + 用量 + worktree 信息。

## 4. 智能体定义 (loadAgentsDir.ts)

### 4.1 来源与优先级

- **内置智能体**：`getBuiltInAgents()`（general、explore、plan、verification 等）。
- **自定义智能体**：`.claude/agents/*.md`（项目级、用户级、托管级）。
- **插件智能体**：插件可能包含 `agents/` 目录。
- 活跃列表按优先级合并：内置 → 插件 → 用户 → 项目 → flag → 托管。

### 4.2 智能体定义格式

智能体 markdown frontmatter 支持：`name`、`description`、`tools`、`disallowedTools`、`skills`、`model`、`effort`、`permissionMode`、`mcpServers`、`hooks`、`maxTurns`、`initialPrompt`、`memory`、`background`、`isolation`。
- `skills` 作为 slash-command prompts 预加载。
- `mcpServers` 可以是内联定义或命名引用；由 schema 验证。
- `memory` 注入持久记忆 prompt（用户级/项目级/本地级）。
- `background: true` 强制异步执行。

### 4.3 智能体记忆

- 记忆范围：`user`、`project` 或 `local`（agent-memory 或 agent-memory-local）。
- `loadAgentMemoryPrompt()` 构建 prompt 并确保目录存在。
- 记忆路径用于检测智能体记忆文件的访问。

## 5. Skill 系统

### 5.1 Skill 加载 (skills/loadSkillsDir.ts)

- Skill 存放在 `.claude/skills/<skill-name>/SKILL.md`（目录格式）。
- 支持遗留的 `.claude/commands/` 目录。
- 从托管/用户/项目/额外目录中发现 skill；按解析后的文件标识去重。
- **条件 Skill**：`paths:` frontmatter 在特定文件被操作时激活 skill。
- **动态 Skill**：在文件操作期间通过 `discoverSkillDirsForPaths()` 发现。
- Skill 支持 frontmatter：description、allowed tools、arguments、model、effort、hooks、agent、context (fork)、shell execution。

### 5.2 内置 Skill (skills/bundledSkills.ts)

- 内置 Skill 在启动时注册，可以附带参考文件，提取到具有严格权限的安全临时目录中。

### 5.3 Skill 执行 (SkillTool)

- SkillTool 是一个工具封装器，按名称调用 skill；支持内联或 forked 执行。
- **内联模式**：将 skill prompt 转换为用户消息，并应用 allowedTools/model/effort 覆盖。
- **Forked 模式**：通过 `runAgent()` 在独立的子智能体中运行 skill prompt。
- 包含 MCP skill，但过滤为仅基于 prompt 的 MCP skill。
- `addInvokedSkill` 在压缩（compaction）期间保留 skill 内容；远程 skill 可以被获取（实验性功能）。

## 6. Team / Swarm 系统

### 6.1 团队管理

- TeamCreateTool 创建团队文件（`~/.claude/teams/<team>/config.json`），注册 leader，并初始化团队任务列表。
- TeamDeleteTool 清理团队目录、任务目录、worktree；如果有活跃成员则拒绝删除。

### 6.2 团队文件 (teamHelpers.ts)

- 团队文件包含成员、pane ID、session ID、worktree 和权限模式。
- 辅助函数支持读/写、移除成员、更新模式和清理。
- 会话关闭时，`cleanupSessionTeams()` 终止孤立的 pane 并移除目录。

### 6.3 In-Process 队友

- `spawnInProcessTeammate()` 创建 AsyncLocalStorage 上下文 + `InProcessTeammateTaskState`。
- 队友任务在 AppState 中跟踪，拥有邮箱队列和 idle 回调。

### 6.4 任务协调

- TaskCreate/TaskUpdate/TaskList/TaskGet 工具在团队模式下操作团队任务列表。
- TaskUpdateTool 可以在所有权变更时通过邮箱通知队友。

## 7. Coordinator 模式 (coordinator/coordinatorMode.ts)

- Feature flag `COORDINATOR_MODE` + 环境变量 `CLAUDE_CODE_COORDINATOR_MODE`。
- 修改主智能体的系统 prompt：coordinator 编排 worker，使用 AgentTool/SendMessage/TaskStop。
- Coordinator 模式强制子智能体异步运行，并限制 worker 的工具池。
- 会话恢复可以将 coordinator 模式切换为与存储的状态匹配。

## 8. Buddy 系统 (buddy/)

- Companion/buddy 是一个受 `BUDDY` flag 控制的轻量级 UI 功能。
- 为每个用户生成一个确定性的伙伴角色（物种、稀有度、属性）。
- `buddy/prompt.ts` 注入一个附件，介绍该伙伴，并指示主模型在用户以名称称呼 buddy 时做出最简回复。

## 9. Dream / AutoDream

- DreamTask 是记忆整合的后台任务封装器。
- 跟踪近期轮次、通过工具调用模式匹配涉及的文件以及阶段变化。
- 可以被 kill；kill 时会回滚整合锁的时间戳。

## 10. Workflow 任务 (WORKFLOW_SCRIPTS)

- Workflow 功能受 `WORKFLOW_SCRIPTS` 控制，可能从 `tools/WorkflowTool` 和 `workflows` 命令加载。
- 任务注册表/类型期望 `LocalWorkflowTaskState` 和 `LocalWorkflowTask`。
- 在本次恢复的代码树中，实现文件缺失，但 UI 和 SDK progress 中的钩子表明 workflow 任务通过 `emitTaskProgress()` 发出进度批次。

## 11. 智能体间通信

### 11.1 消息传递

- 子智能体可以通过 **SendMessageTool** 向其 `agentId` 或名称注册表发送消息来继续对话。
- 本地智能体任务跟踪 `pendingMessages`，可以在轮次中排空（drain）它们。

### 11.2 上下文共享

- Forked 子智能体复用**父级系统 prompt** 和**完整会话**以实现缓存共享。
- 普通子智能体从其智能体定义和 user/system 上下文构建全新的系统 prompt。
- Transcript 持久化到 `subagents/` JSONL 文件，并通过 TaskOutput 符号链接关联。

### 11.3 Worktree 和远程隔离

- `isolation: worktree` 克隆一个临时的 git worktree 并在其中运行智能体；清理时会移除它，除非存在变更。
- `isolation: remote`（ant-only）将运行传送到 CCR；RemoteAgentTask 轮询并写入输出。

---

## 附录：关键文件

- Task 系统：`Task.ts`、`tasks.ts`、`tasks/*`
- 智能体系统：`tools/AgentTool/*`、`tools/AgentTool/loadAgentsDir.ts`、`tools/AgentTool/runAgent.ts`
- Skill 系统：`skills/loadSkillsDir.ts`、`skills/bundledSkills.ts`、`tools/SkillTool/SkillTool.ts`
- Swarm/团队：`utils/swarm/*`、`utils/teammate.ts`、`tools/TeamCreateTool`、`tools/TeamDeleteTool`
- Coordinator：`coordinator/coordinatorMode.ts`
- Buddy：`buddy/*`
