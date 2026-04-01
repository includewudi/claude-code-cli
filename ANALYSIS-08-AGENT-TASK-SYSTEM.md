# ANALYSIS-08 — Agent/Task/Skill Multi-Agent System (Claude Code CLI v2.1.88)

> Scope: src-restored/src Task + multi-agent task/skill/teammate system. Sources include Task.ts, tasks.ts, tasks/*, tools/AgentTool, tools/SkillTool, utils/swarm, utils/teammate, coordinator mode, buddy, and task/skill tools.

## 1. Multi-Agent Architecture Overview
Claude Code’s multi-agent system is built around a **unified Task registry** (Task.ts + tasks.ts) and an **AgentTool** that can spawn subagents in three modes: synchronous (foreground), asynchronous (background task), and multi-agent teammates (swarm). Subagents run via `runAgent()` and are represented in AppState as tasks (`local_agent`, `remote_agent`, `in_process_teammate`, etc.), with progress, output, and lifecycle events streamed through TaskOutput files and task notifications.

**Key layers**
- **Task layer**: Task interface + TaskStateBase + per-task implementations (local shell, local agent, remote agent, in-process teammate, dream, workflow/monitor).
- **AgentTool**: entry point for spawning subagents; selects agent definitions, sets prompts/tool pools, handles worktree/remote isolation, and registers tasks.
- **runAgent()**: executes the agent loop; handles system/user context, permission modes, tool filtering, MCP servers, skill preload, transcript persistence.
- **Swarm/team layer**: team files + tmux/in-process backends; teammates can be spawned/managed and have per-team task lists and mailboxes.

## 2. Task System
### 2.1 Base Task Interface (Task.ts)
- **TaskType**: `local_bash`, `local_agent`, `remote_agent`, `in_process_teammate`, `local_workflow`, `monitor_mcp`, `dream`.
- **TaskStatus**: `pending`, `running`, `completed`, `failed`, `killed`.
- **TaskStateBase**: core fields including id, type, status, description, toolUseId, start/end time, output file path and offset, notification flag.
- **Task interface**: minimal contract `{ name, type, kill(taskId, setAppState) }`.
- **generateTaskId(type)**: per-type prefix (`b`, `a`, `r`, `t`, `w`, `m`, `d`) + 8 random chars.

### 2.2 Task Registry (tasks.ts)
- `getAllTasks()` returns LocalShellTask, LocalAgentTask, RemoteAgentTask, DreamTask, plus optional LocalWorkflowTask and MonitorMcpTask behind feature flags.
- `getTaskByType(type)` dispatches to the correct Task implementation for kill/stop.

### 2.3 Task Types
- **LocalShellTask** (`local_bash`)
  - Spawns shell commands, writes output to TaskOutput file, supports foreground→background transitions.
  - Watchdog detects interactive prompts and emits notifications.
  - Uses `enqueueShellNotification` to send `<task-notification>` updates.
- **LocalAgentTask** (`local_agent`)
  - Represents background subagents (spawned by AgentTool).
  - Tracks progress (tool uses, token counts, recent activities), notifications, and retention for UI panels.
  - Supports foreground registration (for potential auto-background), async background execution, and summaries.
- **RemoteAgentTask** (`remote_agent`)
  - Represents CCR/Claude.ai remote sessions.
  - Polls remote session events, streams logs to output file, handles completion checkers.
  - Supports special modes: `ultraplan`, `ultrareview`, `autofix-pr`, `background-pr`.
- **InProcessTeammateTask** (`in_process_teammate`)
  - Teammates run in the same process (AsyncLocalStorage context).
  - Has identity (`agentName@teamName`), plan-mode approval, idle/active state, and conversation mirror.
- **DreamTask** (`dream`)
  - Exposes auto-dream memory consolidation as a background task for UI visibility.
  - Tracks phases (starting/updating), files touched, recent turns, and can be killed.
- **LocalWorkflowTask** (`local_workflow`, feature gated)
  - Not present in this restored tree, but referenced in registry/types and SDK progress emitter. It likely manages workflow scripts and has per-step progress.
- **MonitorMcpTask** (`monitor_mcp`, feature gated)
  - Not present in this restored tree, but referenced in task types and `runAgent()` cleanup, implying a monitoring task that bridges MCP monitor tool output to task lifecycle.

## 3. AgentTool Deep Dive (tools/AgentTool)
### 3.1 Tool Schema
- **Input** (base): `description`, `prompt`, `subagent_type`, `model`, `run_in_background`.
- **Multi-agent params**: `name` (teammate name), `team_name`, `mode` (permission mode), `isolation` (`worktree` or `remote`), `cwd`.
- Schema varies by feature flags (`KAIROS`, `FORK_SUBAGENT`, background tasks disabled).

### 3.2 Agent Selection + Filtering
- Selects agent definition by `subagent_type` from active agents (built-in + custom + plugin).
- Applies deny rules (`Agent(AgentName)` syntax) and MCP requirements.
- Fork experiment: omitting `subagent_type` triggers **forked subagent** path (inherits full conversation and system prompt).

### 3.3 Execution Paths
**A) Teammate spawn (swarm)**
- Triggered when `team_name` and `name` are set.
- Calls `spawnTeammate()` (tmux or in-process backend).
- Returns `teammate_spawned` result (internal type).

**B) Remote isolation** (ant-only)
- If agent isolation is `remote`, uses `teleportToRemote()` and registers a `RemoteAgentTask`.
- Returns `remote_launched` with session URL + output file.

**C) Local agent (async background)**
- Registers `LocalAgentTask` in AppState (`registerAsyncAgent`).
- Runs `runAsyncAgentLifecycle` → streams messages, updates progress, completes task, emits notifications.
- Task output is linked to transcript file via symlink (TaskOutput).

**D) Local agent (sync foreground)**
- Runs agent loop synchronously, registers foreground task so it can be backgrounded after timeout or user action (Ctrl+B).
- Can be auto-backgrounded using GrowthBook gate or env.

### 3.4 Tool Forwarding + Progress
- Subagents get their own tool pool via `assembleToolPool` + `resolveAgentTools` (filters disallowed tools, async-safe tools).
- AgentTool forwards progress events (`tool_progress`) and uses `getActivityDescription` per tool.
- Notifications include summary + usage + worktree info.

## 4. Agent Definitions (loadAgentsDir.ts)
### 4.1 Sources and Precedence
- **Built-in agents**: `getBuiltInAgents()` (general, explore, plan, verification, etc.).
- **Custom agents**: `.claude/agents/*.md` (project, user, managed).
- **Plugin agents**: plugins may include `agents/` directories.
- Active list is merged with precedence: built-in → plugin → user → project → flag → managed.

### 4.2 Agent Definition Format
Agent markdown frontmatter supports: `name`, `description`, `tools`, `disallowedTools`, `skills`, `model`, `effort`, `permissionMode`, `mcpServers`, `hooks`, `maxTurns`, `initialPrompt`, `memory`, `background`, `isolation`.
- `skills` are preloaded as slash-command prompts.
- `mcpServers` can be inline or named references; validated by schema.
- `memory` injects persistent memory prompt (user/project/local).
- `background: true` forces async execution.

### 4.3 Agent Memory
- Memory scope: `user`, `project`, or `local` (agent-memory or agent-memory-local).
- `loadAgentMemoryPrompt()` builds prompt and ensures directories exist.
- Memory paths are used to detect agent memory file access.

## 5. Skill System
### 5.1 Skill Loading (skills/loadSkillsDir.ts)
- Skills live in `.claude/skills/<skill-name>/SKILL.md` (directory format).
- Legacy `.claude/commands/` is supported.
- Skills are discovered from managed/user/project/additional dirs; deduplicated by resolved file identity.
- **Conditional skills**: `paths:` frontmatter activates skills when certain files are touched.
- **Dynamic skills**: discovered during file operations via `discoverSkillDirsForPaths()`.
- Skills support frontmatter: description, allowed tools, arguments, model, effort, hooks, agent, context (fork), shell execution.

### 5.2 Bundled Skills (skills/bundledSkills.ts)
- Bundled skills are registered at startup and can ship reference files, extracted to a safe temp dir with strict permissions.

### 5.3 Skill Execution (SkillTool)
- SkillTool is a tool wrapper that invokes skills by name; supports inline or forked execution.
- **Inline**: converts skill prompt into user messages and applies allowedTools/model/effort overrides.
- **Forked skill**: runs skill prompt in its own subagent via `runAgent()`.
- MCP skills are included but filtered to prompt-based MCP skills.
- `addInvokedSkill` preserves skill content across compaction; remote skills can be fetched (experimental).

## 6. Team / Swarm System
### 6.1 Team Management
- TeamCreateTool creates a team file (`~/.claude/teams/<team>/config.json`), registers leader, and initializes a team task list.
- TeamDeleteTool cleans up team dir, tasks dir, worktrees; refuses to delete if active members exist.

### 6.2 Team Files (teamHelpers.ts)
- Team file includes members, pane IDs, session IDs, worktrees, and permission modes.
- Helper functions support reading/writing, removing members, updating modes, and cleanup.
- On session shutdown, `cleanupSessionTeams()` kills orphan panes and removes directories.

### 6.3 In-Process Teammates
- `spawnInProcessTeammate()` creates AsyncLocalStorage context + `InProcessTeammateTaskState`.
- Teammate tasks are tracked in AppState, and have mailbox queues and idle callbacks.

### 6.4 Task Coordination
- TaskCreate/TaskUpdate/TaskList/TaskGet tools operate on team task list when in a team.
- TaskUpdateTool can notify teammates via mailbox when ownership changes.

## 7. Coordinator Mode (coordinator/coordinatorMode.ts)
- Feature flag `COORDINATOR_MODE` + env `CLAUDE_CODE_COORDINATOR_MODE`.
- Alters system prompt for the main agent: coordinator orchestrates workers, uses AgentTool/SendMessage/TaskStop.
- Coordinator mode forces subagents async and restricts tool pool for workers.
- Session restore can flip coordinator mode to match stored state.

## 8. Buddy System (buddy/)
- Companion/buddy is a lightweight UI feature gated by `BUDDY`.
- Generates a deterministic companion character (species, rarity, stats) per user.
- `buddy/prompt.ts` injects an attachment that introduces the companion and instructs the main model to respond minimally when the user addresses the buddy by name.

## 9. Dream / AutoDream
- DreamTask is a background task wrapper for memory consolidation.
- Tracks recent turns, files touched via tool-use pattern matching, and phase changes.
- Can be killed; on kill it rewinds the consolidation lock timestamp.

## 10. Workflow Tasks (WORKFLOW_SCRIPTS)
- Workflow features are gated by `WORKFLOW_SCRIPTS` and likely load from `tools/WorkflowTool` and command `workflows`.
- Task registry/types expect `LocalWorkflowTaskState` and `LocalWorkflowTask`.
- In this restored tree, the implementation files are missing, but hooks in UI and SDK progress indicate workflow tasks emit progress batches via `emitTaskProgress()`.

## 11. Agent-to-Agent Communication
### 11.1 Message Passing
- Subagents can be continued via **SendMessageTool** to their `agentId` or name registry.
- Local agent tasks track `pendingMessages` and can drain them mid-turn.

### 11.2 Context Sharing
- Forked subagents reuse the **parent system prompt** and **full conversation** for cache sharing.
- Normal subagents start with a clean system prompt built from their agent definition and user/system context.
- Transcripts are persisted to `subagents/` JSONL files and linked via TaskOutput symlinks.

### 11.3 Worktree and Remote Isolation
- `isolation: worktree` clones a temporary git worktree and runs the agent there; cleanup removes it unless changes exist.
- `isolation: remote` (ant-only) teleports the run to CCR; RemoteAgentTask polls and writes output.

---

## Appendix: Key Files
- Task system: `Task.ts`, `tasks.ts`, `tasks/*`
- Agent system: `tools/AgentTool/*`, `tools/AgentTool/loadAgentsDir.ts`, `tools/AgentTool/runAgent.ts`
- Skill system: `skills/loadSkillsDir.ts`, `skills/bundledSkills.ts`, `tools/SkillTool/SkillTool.ts`
- Swarm/team: `utils/swarm/*`, `utils/teammate.ts`, `tools/TeamCreateTool`, `tools/TeamDeleteTool`
- Coordinator: `coordinator/coordinatorMode.ts`
- Buddy: `buddy/*`
