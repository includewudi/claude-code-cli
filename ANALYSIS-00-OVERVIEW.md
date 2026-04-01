# Claude Code CLI v2.1.88 — Master Analysis Overview

> **Source**: Restored from `@anthropic-ai/claude-code@2.1.88` npm package source map (`cli.js.map`)
> **Build date**: 2026-03-30T21:59:52Z
> **Restored files**: 4,756 total (1,902 in `src/`)
> **Total lines**: 514,587

---

## High-Level Architecture

```mermaid
flowchart TD
    subgraph Entrypoints["Entrypoints (cli.tsx → init → main)"]
        CLI[cli.tsx<br/>Fast-path dispatcher]
        INIT[init.ts<br/>Process setup]
        MAIN[main.tsx<br/>Commander + REPL/Print]
    end

    subgraph Core["Core Layer"]
        TOOLS_REG[tools.ts<br/>42 Tools Registry]
        CMDS_REG[commands.ts<br/>86 Commands Registry]
        TOOL_DEF[Tool.ts<br/>Tool Interface]
        TASK_SYS[Task.ts + tasks.ts<br/>Task System]
        CTX[context.ts<br/>System/User Context]
        STATE_BOOT[bootstrap/state.ts<br/>Global State]
    end

    subgraph UI["UI Layer (React + Custom Ink)"]
        INK[ink/<br/>Custom Renderer]
        REPL[screens/REPL.tsx<br/>Main TUI]
        COMPS[components/<br/>Messages, Inputs, Diffs]
        HOOKS[hooks/<br/>100+ Custom Hooks]
        APPSTATE[state/<br/>AppState Store]
    end

    subgraph Services["Services Layer"]
        API[api/<br/>Client + Retry]
        MCP[mcp/<br/>Multi-Transport Client]
        ANALYTICS[analytics/<br/>Datadog + GrowthBook]
        COMPACT[compact/<br/>Context Compaction]
        MEMORY[SessionMemory + extractMemories]
        PLUGINS[plugins/<br/>Marketplace]
        POLICY[policyLimits + remoteManagedSettings]
        LSP_SVC[lsp/<br/>Language Servers]
        OAUTH[oauth/<br/>PKCE Flow]
    end

    subgraph Agents["Multi-Agent System"]
        AGENT_TOOL[AgentTool<br/>Subagent Spawner]
        SKILL_TOOL[SkillTool<br/>Skill Executor]
        AGENTS_DEF[Agent Definitions<br/>.md frontmatter]
        SKILLS_DEF[Skills<br/>.claude/skills/]
        SWARM[Swarm/Teams<br/>tmux/in-process]
        COORD[Coordinator Mode]
    end

    subgraph Network["Bridge/Remote/Network"]
        BRIDGE[bridge/<br/>Env + Env-less Bridge]
        REMOTE[remote/<br/>WebSocket Sessions]
        SERVER[server/<br/>Direct Connect]
        PROXY[upstreamproxy/<br/>Corporate Relay]
        TELEPORT[Teleport<br/>Session Movement]
        MCP_SERVER[MCP Server Mode<br/>stdio]
    end

    subgraph Utils["Utils (564 files)"]
        SETTINGS[settings/<br/>5-Source Layering]
        PERMS[permissions/<br/>Rules + Classifier]
        AUTH[auth.ts<br/>OAuth + API Key]
        CONFIG[config.ts<br/>Global/Project Config]
        MESSAGES[messages.ts<br/>Message Builders]
        THINKING[thinking.ts + effort.ts]
        PLATFORM[platform.ts<br/>OS Detection]
    end

    subgraph Special["Special Modules"]
        VIM[vim/<br/>State Machine]
        KEYS[keybindings/<br/>Chords + Customize]
        MEMDIR[memdir/<br/>MEMORY.md System]
        VOICE[voice/<br/>Audio Capture]
        MIGRATE[migrations/<br/>Config Migrations]
        NATIVE[native-ts/<br/>TS Ports]
        QUERY[query/<br/>Turn Lifecycle]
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

## Module Index

| # | Module | Report | Files | Lines | Key Focus |
|---|--------|--------|------:|------:|-----------|
| 01 | Core Architecture & Startup | [ANALYSIS-01](ANALYSIS-01-CORE-ARCHITECTURE.md) | ~30 | ~5K | Startup flow, feature flags, config loading, `bun:bundle feature()` |
| 02 | Tools System | [ANALYSIS-02](ANALYSIS-02-TOOLS-SYSTEM.md) | 184 | 51K | 42 tools, Tool interface, permission model, execution lifecycle |
| 03 | Commands System | [ANALYSIS-03](ANALYSIS-03-COMMANDS-SYSTEM.md) | ~90 | ~15K | 86 slash commands, registration, skill/plugin merge, remote-safe filtering |
| 04 | UI Components | [ANALYSIS-04](ANALYSIS-04-UI-COMPONENTS.md) | 389 | 82K | Custom Ink runtime, REPL screen, messages, permissions, diffs, theming |
| 05 | Services Layer | [ANALYSIS-05](ANALYSIS-05-SERVICES-LAYER.md) | 130 | 54K | MCP (most complex), API client, analytics, memory, plugins, LSP |
| 06 | Hooks & State | [ANALYSIS-06](ANALYSIS-06-HOOKS-STATE.md) | ~120 | ~30K | 100+ hooks, AppState store, permission pipeline, message flow |
| 07 | Utils Subsystems | [ANALYSIS-07](ANALYSIS-07-UTILS-SUBSYSTEMS.md) | 564 | 181K | Settings 5-source layering, permission rules, auth, thinking/effort |
| 08 | Agent/Task/Skill | [ANALYSIS-08](ANALYSIS-08-AGENT-TASK-SYSTEM.md) | ~80 | ~25K | 7 task types, agent definitions, skills, swarm/teams, coordinator, buddy |
| 09 | Bridge/Remote | [ANALYSIS-09](ANALYSIS-09-BRIDGE-REMOTE.md) | ~40 | ~12K | Bridge protocols (v1/v2), WebSocket sessions, teleport, upstream proxy |
| 10 | Special Modules | [ANALYSIS-10](ANALYSIS-10-SPECIAL-MODULES.md) | ~50 | ~15K | Vim mode, keybindings, memdir, voice, migrations, native-ts ports |

---

## Cross-Module Dependency Map

```mermaid
flowchart LR
    M01[01 Core] --> M02[02 Tools]
    M01 --> M03[03 Commands]
    M01 --> M06[06 Hooks/State]
    M02 --> M05[05 Services]
    M02 --> M08[08 Agents/Tasks]
    M03 --> M10[10 Special]
    M04[04 UI] --> M06
    M04 --> M02
    M05 --> M07[07 Utils]
    M06 --> M02
    M06 --> M05
    M06 --> M07
    M08 --> M02
    M08 --> M05
    M09[09 Bridge] --> M05
    M09 --> M06
    M10 --> M06
    M07 --> M01
```

---

## Key Architectural Patterns

### 1. Conditional Compilation (`bun:bundle`)
The CLI uses `feature('FLAG')` from `bun:bundle` for dead-code elimination across build variants:
- **COORDINATOR_MODE** — multi-agent coordinator
- **KAIROS** — proactive agent features
- **PROACTIVE** — proactive CLI behaviors
- **VOICE_MODE** — voice input
- **WORKFLOW_SCRIPTS** — workflow automation
- **AGENT_TRIGGERS** — scheduled/cron tasks
- **FORK_SUBAGENT** — experimental fork mode

### 2. Fast-Path Startup
`cli.tsx` dispatches early exits (`--version`, `--mcp`, `--daemon`, `--bg`, `--bridge`) via dynamic imports to avoid loading the full application for single-purpose invocations. `init()` is memoized and defers heavy work (telemetry, remote settings) to promises resolved later.

### 3. Tool-Centric Design
Everything the model can do is a **Tool** with a uniform interface: input schema, permission check, execution, progress streaming, and result rendering. The 42 built-in tools are merged with MCP tools at runtime via `assembleToolPool()`, with sorted prefixes for prompt cache stability.

### 4. Multi-Source Settings
Settings merge from 6 sources with explicit precedence:
1. Plugin settings (lowest)
2. User settings (`~/.claude/settings.json`)
3. Project settings (`.claude/settings.json`)
4. Local settings (`.claude/settings.local.json`)
5. Flag/SDK settings
6. Policy/managed settings (highest)

Policy settings use first-source-wins across: remote managed → MDM → file drop-ins → HKCU.

### 5. Permission Pipeline
A multi-stage pipeline for every tool call:
1. Config allow/deny rules
2. Tool-specific `checkPermissions()`
3. Safety checks (`.git`, shell configs) — bypass-immune
4. Mode overrides (plan, bypass)
5. Classifier (auto-mode, bash confidence)
6. Interactive dialog / CCR bridge / swarm leader

### 6. Multi-Agent / Swarm
`AgentTool` spawns subagents via 4 paths:
- **Sync foreground** (blocking, can auto-background)
- **Async background** (`LocalAgentTask`)
- **Teammate** (tmux pane or in-process via `AsyncLocalStorage`)
- **Remote** (CCR teleport, ant-only)

Teams coordinate via mailbox, filesystem permission sync, and task lists.

### 7. React + Custom Ink TUI
The entire terminal UI is React-based using a **custom fork of Ink** (`src/ink/`) with:
- Custom renderer with alt-screen safety
- Virtualized message list
- Theme system (auto dark/light detection via OSC 11)
- 100+ hooks driving state, permissions, notifications, and input

### 8. MCP as First-Class Integration
MCP is the most architecturally complex subsystem:
- 6+ transport types (stdio, SSE, streamable HTTP, WS, IDE, in-process)
- OAuth discovery (RFC 9728/8414) + PKCE + XAA token exchange
- Server registry from claude.ai + official registry
- Tool normalization, truncation policies, reconnection handling

---

## Notable Numbers

| Metric | Value |
|--------|-------|
| Total restored files | 4,756 |
| Source files (`src/`) | 1,902 |
| Total lines of code | 514,587 |
| Built-in tools | 42 |
| Slash commands | 86+ |
| Custom hooks | 100+ |
| Services | 20+ |
| Task types | 7 |
| MCP transports | 6+ |
| Settings sources | 6 |
| Feature flags | 10+ |
| Internal-only commands | 20+ |

---

## Build & Runtime

- **Bundler**: Bun (`bun:bundle` with `feature()` for conditional compilation)
- **Runtime**: Node.js (with Bun compatibility)
- **UI Framework**: React + Custom Ink (forked terminal renderer)
- **Type System**: TypeScript + Zod schemas
- **Native Fallbacks**: Pure TS ports of Rust/C++ modules (fuzzy search, syntax diff, Yoga layout)
- **Auth**: OAuth PKCE + API keys + keychain + secure storage
- **Analytics**: Datadog + GrowthBook feature flags

---

## Security Model Highlights

- **Permission pipeline** with bypass-immune safety checks for sensitive paths
- **Policy settings** override all user/project settings
- **Secret scanning** before team memory sync
- **OAuth + PKCE** with local callback for auth
- **Session ingress** via short-lived JWTs with refresh scheduling
- **Upstream proxy** with pinned CA bundle and `CONNECT-over-WebSocket`
- **Sandbox** support for tool execution isolation
- **MCP auth**: RFC 9728 discovery + PKCE + XAA token exchange

---

## Files Not Restored

- `types/message.ts` — message types referenced but not in `sourcesContent`
- `types/tools.ts` — tool types referenced but not in `sourcesContent`
- Workflow implementations (`WorkflowTool`, `LocalWorkflowTask`) — feature-gated, likely separate build
- Monitor MCP implementations — referenced in types but not restored

---

*Generated from 10 modular analysis reports. Each report provides detailed architecture, code snippets, Mermaid diagrams, and design decision analysis for its module.*
