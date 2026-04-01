# Claude Code CLI v2.1.88 — 模块 10: 特殊功能模块

范围: keybindings/, vim/, voice/, memdir/, migrations/, plugins/, query/, native-ts/, outputStyles/, schemas/, moreright/, coordinator/

## 1. Vim 模式 — 终端 Vim 键绑定

**位置:** `src/vim/`

**核心设计:** Vim 模式是一个类型化的状态机，在 **INSERT** 或 **NORMAL** 模式下解析按键输入，NORMAL 模式下有一个详细的命令状态子机。状态机类型本身就是文档。

### 状态机结构
- `VimState`: `INSERT`（追踪 insertedText 以支持 dot 重复）vs `NORMAL`（追踪命令解析状态）。
- `CommandState` 包含: `idle`、`count`、`operator`、`operatorCount`、`operatorFind`、`operatorTextObj`、`find`、`g`、`operatorG`、`replace`、`indent`。
- 持久状态: 上一次修改（用于 `.` 重复）、上一次查找（`f/F/t/T`）、寄存器内容 + linewise 标志。

### 运动和操作符
- 运动是纯光标计算（`resolveMotion` + `applySingleMotion`），包含包容性和 linewise 语义（`isInclusiveMotion`、`isLinewiseMotion`）。
- 操作符（delete/change/yank 等）是由 `OperatorContext`（文本、光标、寄存器、插入位置）驱动的纯变换。
- 操作符逻辑处理文本对象、查找运动和 linewise 操作（`dd`、`cc`、`yy`），以及 `x`、`~`、`J`、`p/P`、`>`/`<`、`o/O`。
- 范围处理避免部分删除"图片引用芯片"（`snapOutOfImageRef`）。

### 文本对象
- 文本对象解析支持**单词**、**引号**和**括号/圆括号/花括号/尖括号**。
- 实现了 inner/around 范围，使用 grapheme 感知的迭代来保证 unicode 正确性。

### 命令解析行为
- 数字计数被累积并有上限（`MAX_VIM_COUNT`）。
- `.` 重放使用记录的修改数据；`;`/`,` 重复上一次查找；`u` 调用 undo 回调。
- `g` 和 `gg` 是多步转换；`G` 直接处理。
- `r<BS>` 取消替换以避免误删。

**要点:** Vim 模式是一个自包含的、纯函数状态机 + 操作符引擎。它是确定性的、可测试的，在提供的上下文之外不会产生副作用。

---

## 2. 键绑定系统 — 注册与自定义

**位置:** `src/keybindings/`

### 架构
- **上下文提供者:** `KeybindingProvider` 存储所有已解析的绑定、活动上下文、处理函数注册表和 chord 状态。
- **Chord 拦截:** `ChordInterceptor` *最先* 注册 `useInput`，在其他处理函数之前消费多键 chord 序列（防止输入泄漏到提示栏）。
- **解析:** `resolveKeyWithChordState` 返回 `match`、`unbound`、`none`、`chord_started` 或 `chord_cancelled`。
- **动作分发:** 处理函数按 action + context 注册。优先级由活动上下文 + 显式上下文 + Global（去重后）决定。

### Chord 支持
- Chord 是按键序列，如 `ctrl+x ctrl+k`。
- Chord 超时: 1 秒。如果未完成，挂起的 chord 会被清除。
- "更长的 chord 优先": 如果一个前缀可能是更长绑定的一部分，解析器会启动 chord 而不是触发单键。
- 支持"null 解绑": 将动作设为 `null` 可以解绑默认值并阻止它。

### 自定义流程 (`~/.claude/keybindings.json`)
- 默认值来自 `defaultBindings.ts`；用户绑定覆盖默认值（后者优先）。
- 文件格式: `{ "bindings": [ { context, bindings }, ... ] }`。
- Zod schema 发布在 `https://www.schemastore.org/claude-code-keybindings.json`。
- 验证会捕获解析错误、未知上下文、无效动作、重复 JSON 键和保留快捷键。
- **保留/不可重绑定的键:** `ctrl+c`、`ctrl+d`、`ctrl+m`（回车），以及操作系统/终端保留的组合键。
- **功能开关:** 自定义功能通过 GrowthBook 标志（`tengu_keybinding_customization_release`）控制。外部用户只能使用默认值。
- **热重载:** `chokidar` 监听 `keybindings.json`；变更会重新解析并通过通知发送警告。

### 显示辅助工具
- React hook `useShortcutDisplay()` 和非 React 的 `getShortcutDisplay()` 获取最终绑定用于 UI 显示，当绑定缺失时有分析回退日志。

**自定义总结:** 用户可以按上下文覆盖绑定、添加命令，或将条目设为 `null` 来解绑。验证器 + 保留列表可以防止意外创建不可用的快捷键。Chord 序列是一等公民。

---

## 3. CLAUDE.md / Memdir — 记忆目录系统

**位置:** `src/memdir/`

> 此模块实现了 Claude Code 使用的持久记忆系统。入口文件是 **MEMORY.md**（不是 CLAUDE.md），存储在项目专属的记忆目录中。

### 记忆目录路径
- 默认根目录: `~/.claude/projects/<sanitized-git-root>/memory/`
- 覆盖选项:
  - `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE`（完整路径；在 Cowork 中使用）
  - **受信任的**设置源中的 `autoMemoryDirectory`（策略/本地/用户设置，非项目设置）
  - `CLAUDE_CODE_REMOTE_MEMORY_DIR` 用于远程会话
- 路径规范化会拒绝危险值（相对路径、根路径、UNC、null 字节）。

### 入口文件与截断
- `ENTRYPOINT_NAME = MEMORY.md`
- 硬性上限以保持 prompt 精简: **最多 200 行**且**最大 25KB**。
- 如果被截断，会追加一行警告说明触发了哪个限制。
- 入口文件是**仅索引**: 每条记忆一行，指向一个文件。

### Prompt 构建
- `buildMemoryLines()` 构建指导文本 + 保存说明 + 访问规则。
- `buildMemoryPrompt()` 读取 MEMORY.md 并注入到系统 prompt 中。
- 额外指导可以通过 `CLAUDE_COWORK_MEMORY_EXTRA_GUIDELINES` 注入。
- `buildSearchingPastContextSection()` 在启用 `tengu_coral_fern` 开关时提供记忆文件 + transcript 日志的 grep 命令。

### 类型化记忆分类法
- **四种类型:** `user`、`feedback`、`project`、`reference`。
- 指导文本明确排除可推导的信息（代码结构、git 历史等）。
- 提供独立的合并版本（团队 + 私有）和仅个人版本的指导文本。
- 强调时效性: 记忆是快照，需要对照当前仓库状态验证。

### 团队记忆 (TEAMMEM)
- 团队记忆是自动记忆目录的**子目录**: `<auto>/team/`。
- 仅在启用自动记忆 + GrowthBook 开关 `tengu_herring_clock` 时可用。
- 严格的路径验证: 对最深层的已有祖先目录进行规范化和符号链接解析，以防止路径穿越。
- 合并的 prompt 包含私有 + 团队目录，每种记忆类型有各自的作用域规则。

### 回忆与扫描
- `scanMemoryFiles()` 读取最多 200 个 md 文件的 frontmatter（排除 MEMORY.md）。
- `findRelevantMemories()` 使用**侧查询**（Sonnet）根据文件名/描述选择最多 5 条相关记忆。
- 通过 `memoryAge()` / `memoryFreshnessText()` 呈现时效性信息。

### 特殊"助手日志"模式 (KAIROS)
- 当 `feature('KAIROS') && getKairosActive()` 时，新记忆是按日期追加的日志。
- `MEMORY.md` 被视为由夜间流程更新的精炼索引，而非实时编辑。

**要点:** Memdir 是一个安全的、类型化的记忆系统，具有明确的保存/回忆规则、大小上限、团队/私有作用域，以及通过小型 LLM 侧查询进行的回忆选择。

---
## 4. 语音模式 — 音频捕获集成

**位置:** `src/voice/voiceModeEnabled.ts`

- **全局开关:** GrowthBook 开关 `tengu_amber_quartz_disabled` 全局禁用语音模式。
- **功能标志:** 外部构建必须存在 `feature('VOICE_MODE')`。
- **认证要求:** 语音需要 Anthropic OAuth token；不支持 API key/Bedrock/Vertex/Foundry。
- `isVoiceModeEnabled()` 结合**认证 + GrowthBook** 检查用于运行时判断。

**要点:** 语音模式严格受功能标志和有效 OAuth token 控制，防止在后端不支持语音流时显示 UI。

---

## 5. Query/搜索引擎 — 会话/对话搜索钩子

**位置:** `src/query/`

### Query 依赖注入
- `deps.ts` 暴露少量可注入依赖: 模型调用、micro-compact、auto-compact、uuid。
- 测试可以覆盖依赖而不需要大量模块 mock。

### Query 配置快照
- `config.ts` 构建每个 query 的不可变配置: sessionId + 运行时开关（流式工具执行、工具摘要、反用户标志、快速模式）。
- 功能开关有意不在此处入（以保留 tree-shaking）。

### 停止钩子与回合结束处理
- `stopHooks.ts` 运行停止钩子管线，以及:
  - prompt 建议
  - 记忆提取（如果 EXTRACT_MEMORIES + 提取模式）
  - auto-dream
  - 模板任务分类（如果 TEMPLATES）
- 处理钩子摘要、阻塞错误和用户通知。
- 集成键绑定显示（`getShortcutDisplay`），在钩子出错时告知用户如何打开 transcript。

### Token 预算管理
- `tokenBudget.ts` 跟踪回合预算，可以基于收益递减来提示或停止继续生成。

**要点:** Query 层专注于回合生命周期: 功能开关、停止钩子、记忆提取和安全继续逻辑。

---

## 6. Native TypeScript — 原生功能的纯 TS 回退实现

**位置:** `src/native-ts/`

### file-index (模糊搜索)
- Rust NAPI `file-index` 的纯 TS 移植（nucleo 风格模糊搜索）。
- 支持异步索引以保持响应性；结果使用 fzf 风格启发式评分，对 `test` 路径有轻微惩罚。
- 实现空查询结果的顶层路径缓存。

### color-diff (语法 + 单词差异)
- `color-diff` 原生模块的纯 TS 移植。
- 使用 **highlight.js** 进行语法高亮，使用 `diffArrays` 进行单词差异。
- 支持 ANSI/truecolor 模式、按主题调色板，以及 hljs 延迟加载以避免沉重的启动开销。

### yoga-layout (布局引擎)
- 纯 TS、简化的 Yoga flexbox 引擎，兼容 Ink 的 `yoga-layout/load` API。
- 实现行/列 flex、对齐/居中、margin/padding/border/gap、换行和测量函数。
- 提供缓存优化和脏节点追踪以提升性能。

**要点:** `native-ts` 用 API 兼容的 TypeScript 实现替换原生模块，降低了构建复杂度，同时保持与 Rust/C++ 原版接近的行为。

---

## 7. 插件类型 — 内置插件接口

**位置:** `src/plugins/`

- 内置插件注册表定义了随 CLI 分发的可切换插件。
- 插件 ID 为 `{name}@builtin`（与 marketplace 插件区分）。
- `getBuiltinPlugins()` 根据用户设置和插件默认值返回启用/禁用列表。
- 内置插件技能可以转换为命令（`getBuiltinPluginSkillCommands()`）。
- `plugins/bundled/index.ts` 是初始化脚手架（目前没有注册内置插件）。

**要点:** 这是一个轻量级注册表，用于用户可切换的内置功能，与捆绑技能是分开的。

---

## 8. 迁移系统 — 设置/数据迁移

**位置:** `src/migrations/`

迁移是在启动时运行的、小的、**幂等的**函数，在演进配置和模型默认值的同时保留用户意图。要点:

- **配置 → 设置迁移:**
  - `migrateAutoUpdatesToSettings`: 将 `autoUpdates=false` 移入设置环境变量。
  - `migrateBypassPermissionsAcceptedToSettings`: 将绕过权限标志移入设置。
  - `migrateEnableAllProjectMcpServersToSettings`: 将项目 MCP 审批字段移入本地设置。
  - `migrateReplBridgeEnabledToRemoteControlAtStartup`: 重命名泄露的配置键。

- **模型别名迁移:**
  - `migrateFennecToOpus`: 将已移除的 `fennec-*` 别名重新映射到 `opus` 或 `opus[1m]`。
  - `migrateLegacyOpusToCurrent`: 将显式的旧 Opus 4.0/4.1 字符串重新映射到 `opus`。
  - `migrateOpusToOpus1m`: 将符合条件的 Opus 用户迁移到合并的 Opus 1M。
  - `migrateSonnet1mToSonnet45`: 将 `sonnet[1m]` 固定到 4.5 以保留用户意图。
  - `migrateSonnet45ToSonnet46`: 将 4.5 固定升级到 `sonnet` 别名（4.6）。
  - `resetProToOpusDefault`: 重置 Pro 订阅者的默认值（通过全局配置追踪）。
  - `resetAutoModeOptInForDefaultOffer`: 为新默认选项重新显示自动模式对话框。

**要点:** 迁移是保守的、限于用户设置的，设计为只运行一次且不会破坏旧配置。

---

## 9. 输出样式 — 输出格式选项

**位置:** `src/outputStyles/`

- 从 `.claude/output-styles/`（项目）和 `~/.claude/output-styles/`（用户）加载 markdown 文件。
- 项目样式覆盖用户样式。
- Frontmatter 字段: `name`、`description`，可选 `keep-coding-instructions`。
- `force-for-plugin` 对非插件样式被忽略（会发出警告）。
- 带缓存清除辅助函数的 memoized 加载器，用于插件。

**要点:** 输出样式是用户/项目定义的 prompt，用于调整 Claude 格式化响应的方式，采用简单的基于 markdown 的配置。

---

## 10. 功能总结表

| 模块 | 用途 | 文件数 | 成熟度 | 备注 |
|---|---|---:|---|---|
| keybindings/ | 键绑定注册、chord、上下文、自定义 | 14 | 成熟 | 热重载、验证、schema、保留键、仅 ant 可用的自定义开关 |
| vim/ | Vim 风格输入解析 + 操作符 | 5 | 成熟 | 类型化状态机、文本对象、dot 重复、unicode 安全 |
| voice/ | 语音模式开关控制 | 1 | 小/稳定 | 功能标志 + OAuth token 要求 |
| memdir/ | 持久记忆系统 (MEMORY.md + 类型化记忆) | 8 | 成熟 | 安全路径、团队记忆、prompt 指导、回忆选择器 |
| migrations/ | 配置和模型迁移 | 11 | 成熟 | 幂等、保守的配置迁移 + 模型别名更新 |
| plugins/ | 内置插件注册表 | 2 | 早期 | 可切换内置插件的脚手架 |
| query/ | Query 生命周期 + 停止钩子 | 4 | 成熟 | 停止钩子、记忆提取、token 预算、依赖注入 |
| native-ts/ | 原生模块的 TS 移植 | 4 | 成熟 | file-index、color-diff、yoga 布局引擎 |
| outputStyles/ | 自定义输出样式加载 | 1 | 稳定 | markdown 驱动的样式 prompt、带缓存的加载器 |
| schemas/ | 设置/插件的 Hook schema | 1 | 稳定 | Zod schema 提取以打破循环依赖 |
| moreright/ | 外部 stub hook | 1 | Stub | 在外部构建中为空操作 |
| coordinator/ | Coordinator 模式上下文 | 1 | 稳定 | Worker 工具上下文 + scratchpad 指导 |

---

## 附录: 值得注意的实现细节

- **键绑定警告**以 UI 通知形式呈现，附带 `/doctor` 指导。
- **Chord 匹配**显式处理解绑，确保前缀键不会吞掉单键动作。
- **记忆回忆**使用 LLM 根据文件名/描述选择相关记忆文件，而非暴力读取所有文件。
- **团队记忆路径验证**通过解析符号链接来防止路径穿越（纵深防御）。
- **Yoga TS 移植**优化了缓存，在没有原生代码的情况下保持可接受的滚动性能。
