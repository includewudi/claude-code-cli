# ANALYSIS-03 — 斜杠命令系统 (Claude Code CLI v2.1.88)

源码范围：`src/commands.ts`、`src/types/command.ts`，以及 `src/commands/` 中的抽样命令实现。

---

## 1. 命令接口与注册

### 核心命令类型（来自 `src/types/command.ts`）

一个 **Command** 由 `CommandBase` 加上以下三种变体之一组成：

- **PromptCommand**（`type: 'prompt'`）
  - 展开为发送给模型的 prompt 内容。
  - 字段：`progressMessage`、`contentLength`、`source`、`getPromptForCommand(...)`。
  - 可选字段：`allowedTools`、`model`、`disableNonInteractive`、`hooks`、`context`（`inline|fork`）、`agent`、`effort`、`paths`。
- **LocalCommand**（`type: 'local'`）
  - 在本地执行的非 UI 命令。
  - 字段：`supportsNonInteractive`，`load()` 返回 `{ call(...) }`。
- **LocalJSXCommand**（`type: 'local-jsx'`）
  - 在 Ink/React 中渲染的 UI 命令。
  - `load()` 返回 `{ call(...) }`，其结果是一个 React 节点。

**CommandBase** 关键字段：
- `name`、`description`、`aliases`（可选）
- `isEnabled?()`、`isHidden?`
- `availability?: ['claude-ai'|'console']`
- `argumentHint?`、`whenToUse?`、`version?`
- `immediate?`（不经队列立即执行）
- `disableModelInvocation?`、`userInvocable?`
- `loadedFrom?`（`skills`、`plugin`、`bundled`、`mcp`、`commands_DEPRECATED`）
- `isSensitive?`（对参数进行脱敏处理）

### 注册与组合（来自 `src/commands.ts`）

注册分为多层进行：

1. **静态内置命令**通过 `COMMANDS()`（带缓存）
   - 从 `src/commands/*` 导入，加上受 feature flag 控制的命令。
   - 当 `USER_TYPE === 'ant'` 时，列表会追加 `INTERNAL_ONLY_COMMANDS`。
2. **Skills 和 plugins 动态加载**：
   - Skill 目录 → `getSkillDirCommands()`
   - Plugin skills → `getPluginSkills()`
   - Bundled skills → `getBundledSkills()`
   - 内置 plugin skills → `getBuiltinPluginSkillCommands()`
   - Plugin 命令 → `getPluginCommands()`
   - Workflow 脚本 → `getWorkflowCommands()`（受 feature flag 控制）
3. **最终命令集**通过 `getCommands(cwd)`：
   - 按 `availability`（`meetsAvailabilityRequirement`）和 `isEnabled()` 进行过滤。
   - 注入在文件操作过程中发现的**动态 skills**，按名称去重。

其他关键行为：
- `builtInCommandNames()` 暴露内置命令名称 + 别名的集合。
- `getSkillToolCommands()` 返回模型可以调用的 prompt 类型命令。
- `getSlashCommandToolSkills()` 返回在 `/skills` UI 中可用的 skills。
- `clearCommandsCache()` 重置命令和 skill 缓存。
- `REMOTE_SAFE_COMMANDS` 和 `BRIDGE_SAFE_COMMANDS` 用于限制远程/bridge 执行。

---

## 2. 命令分类（共 86 个命令）

> 按功能范围分类。部分命令在逻辑上可能存在重叠，为清晰起见每个命令只列一次。

### 会话管理
- `session`（远程会话 URL/二维码）
- `resume`
- `export`
- `share`（仅限内部）
- `rename`
- `rewind`

### 配置
- `config`
- `model`
- `effort`
- `fast`
- `theme`
- `color`
- `output-style`
- `permissions`
- `privacy-settings`

### MCP / 插件
- `mcp`
- `plugin`
- `reload-plugins`

### 记忆 / 上下文
- `memory`
- `compact`
- `context`
- `add-dir`
- `files`

### 认证
- `login`
- `logout`
- `oauth-refresh`（仅限内部）

### Git / 代码
- `branch`
- `diff`
- `pr_comments`
- `review`
- `autofix-pr`（仅限内部）
- `tag`

### 开发 / 调试
- `debug-tool-call`（仅限内部）
- `doctor`
- `heapdump`
- `perf-issue`（仅限内部）
- `stats`
- `status`
- `cost`
- `usage`

### Agent / 任务
- `tasks`
- `agents`
- `skills`
- `plan`

### UI
- `vim`
- `voice`
- `keybindings`
- `stickers`
- `desktop`
- `ide`
- `chrome`
- `mobile`

### 远程
- `bridge`
- `remote-env`
- `remote-setup`（注册名为 `web-setup`）
- `teleport`（仅限内部）

### 其他
- `help`
- `exit`
- `upgrade`
- `feedback`
- `issue`（仅限内部）
- `release-notes`
- `install-github-app`
- `install-slack-app`
- `btw`
- `clear`
- `copy`
- `summary`（仅限内部）
- `passes`
- `hooks`
- `rate-limit-options`
- `sandbox-toggle`
- `reset-limits`（仅限内部）
- `mock-limits`（仅限内部）
- `break-cache`（仅限内部）
- `backfill-sessions`（仅限内部）
- `ant-trace`（仅限内部）
- `bughunter`（仅限内部）
- `good-claude`（仅限内部）
- `ctx_viz`（仅限内部）
- `onboarding`（仅限内部）
- `env`（仅限内部）
- `extra-usage`
- `thinkback`
- `thinkback-play`

---

## 3. 重点命令深入分析

### /memory（local-jsx）
- **用途**：编辑 Claude 记忆文件。
- UI 对话框提示选择记忆文件，不存在则创建，然后打开编辑器。
- 使用 `MemoryFileSelector`、`editFileInEditor` 和 `getClaudeConfigHomeDir()`。
- 添加一条系统消息，描述编辑器来源（`$EDITOR`/`$VISUAL`）和文件路径。

### /compact（local）
- **用途**：清空对话记录但保留摘要。
- 支持自定义摘要指令（`argumentHint`）。
- 流程：
  1. 过滤 compact 边界之后的消息。
  2. 优先尝试**会话记忆压缩**（如果没有自定义指令）。
  3. 如果启用了响应式压缩模式，则走响应式路径。
  4. 否则执行 micro-compact + full compaction。
  5. 重置 compact 状态，清空缓存，执行压缩后清理。
- 返回类型为 `compact` 的 `LocalCommandResult`，附带展示文本。

### /mcp（local-jsx）
- **用途**：管理 MCP 服务器。
- 支持的参数形式：
  - `/mcp enable [server|all]`
  - `/mcp disable [server|all]`
  - `/mcp reconnect <server>`
  - `/mcp no-redirect`（绕过 plugin 重定向）
- 不带参数时显示 MCP 设置 UI；ant 用户会被重定向到 plugin 设置。

### /plan（local-jsx）
- **用途**：启用 plan 模式或显示 plan 文件。
- 如果**未处于 plan 模式**：
  - 将权限模式切换为 `plan`，更新工具权限。
  - 如果提供了参数（且不是 `open`），则设置 `shouldQuery` 来触发模型查询。
- 如果已处于 plan 模式：
  - `open` → 在编辑器中打开 plan 文件。
  - 否则将当前 plan 内容渲染为文本输出。

### /skills（local-jsx）
- **用途**：列出可用的 skills。
- 使用 `context.options.commands` 渲染 `SkillsMenu`。

### /tasks（local-jsx）
- **用途**：列出/管理后台任务。
- 使用工具上下文渲染 `BackgroundTasksDialog`。

### /review（prompt）
- 基于 prompt 的命令，指示模型：
  1. 通过 `gh` 列出或查看 PR。
  2. 对 PR 执行 diff。
  3. 输出结构化的 review。
- 另有独立的 `/ultrareview` 是 `local-jsx` 类型，运行在 Claude Code 网页版。

---

## 4. 命令执行流程

1. **用户输入** `/command ...`
2. **命令查找**
   - `getCommands(cwd)` 构建命令列表：内置命令 + skills + plugins + workflows。
   - 按 `availability` 和 `isEnabled()` 过滤。
3. **解析命令**
   - `findCommand` 匹配 `name`、`aliases` 或 `userFacingName()`。
4. **按类型执行**
   - `local` → `load().call(args, context)` 返回 `LocalCommandResult`。
   - `local-jsx` → `load().call(onDone, context, args)` 返回 React 节点。
   - `prompt` → `getPromptForCommand(args, context)` 返回 prompt 块。
5. **执行后处理**
   - 结果可能以 `system` 或 `user` 消息形式展示。
   - 对于 prompt 命令，模型会收到展开后的 prompt 内容。

额外的执行限制：
- `REMOTE_SAFE_COMMANDS` 限制 `--remote` 模式下可用的命令。
- `BRIDGE_SAFE_COMMANDS` 是远程控制 bridge 的白名单。

---

## 5. 隐藏 / 内部（仅限 ANT）命令

这些命令注册在 `INTERNAL_ONLY_COMMANDS` 中，仅在 `USER_TYPE === 'ant'`（非 demo）时追加。在 OSS 构建中许多是空壳实现。

代表性的内部命令：
- `ant-trace`
- `bughunter`
- `good-claude`
- `ctx_viz`
- `perf-issue`
- `backfill-sessions`
- `break-cache`
- `mock-limits`
- `reset-limits`
- `debug-tool-call`
- `oauth-refresh`
- `autofix-pr`
- `issue`
- `onboarding`
- `share`
- `summary`
- `teleport`
- `env`

注意事项：
- 多个内部命令在还原的源码中**被置空**为 `isEnabled: false`（如 `ant-trace`、`bughunter`、`perf-issue`、`ctx_viz` 等）。
- 内部命令仍然是 `INTERNAL_ONLY_COMMANDS` 的一部分，仅对 ant 用户可见。

---

## 抽样命令实现（证据）

按类别抽样以覆盖深度：
- `memory`、`compact`、`mcp`、`plan`、`skills`、`tasks`、`review`
- `session`、`resume`、`export`、`rename`
- `config`、`model`、`effort`、`fast`、`theme`、`color`、`permissions`、`privacy-settings`
- `branch`、`diff`、`pr_comments`
- `plugin`、`reload-plugins`
- `usage`、`stats`、`status`、`doctor`、`cost`
- `context`、`add-dir`、`files`

---

## 备注 / 观察结论

- 命令可用性经过**双重门控**：静态 `availability` + 动态 `isEnabled()`。
- Skills 被视为 prompt 命令；系统将 skills、plugins 和 workflows 合并到统一的命令注册表中。
- `/mcp` 支持直接 enable/disable 操作，无需完整 UI 导航。
- `/plan` 修改权限模式，并使用 `shouldQuery` 在适当时触发模型立即跟进。
- 远程和 bridge 上下文有明确的白名单，避免不安全的命令执行。
