# Claude Code CLI v2.1.88 — 模块 6：Hooks 与状态管理

范围：`src/hooks/`、`src/state/`、`src/costHook.ts`、`src/context.ts`、`src/context/*`

---

## 1) Hooks 架构概览（hooks 如何驱动 CLI）

Claude Code 的 React+Ink CLI 由一层密集的 hooks 驱动，具体职责包括：
- 通过 `useSyncExternalStore` 选择器将 **AppState**（自定义 store）绑定到 UI。
- 将**消息来源**（用户输入、队友收件箱、CCR 桥接）桥接为统一队列。
- 编排**工具权限**（配置允许/拒绝、分类器检查、hooks、远程审批）。
- 管理**后台任务**（swarm 队友、任务列表、会话后台化）。
- 提供**交互体验**（文本输入编辑、叠加层焦点、通知、建议 UI）。

核心架构特征：
- **中央 store**（`state/AppStateStore.ts` + `state/store.ts`）是唯一的单一数据源；hooks 读写各个切片。
- **队列驱动执行**：`useCommandQueue` + `useQueueProcessor` 在守卫条件允许时将队列输入连接到执行。
- **权限管道**：`useCanUseTool` + PermissionContext + handler 协调本地、分类器、CCR 桥接和队友 leader 审批之间的允许/拒绝。
- **异步同步桥接**：`useReplBridge`、`useInboxPoller`、`useMailboxBridge` 在本地 UI、CCR web 会话和队友进程之间传递消息。

---

## 2) 所有 Hooks 及 Hook 相关模块（完整列表）

### hooks/
- useTeleportResume.tsx
- useTimeout.ts
- useScheduledTasks.ts
- useVoiceIntegration.tsx
- useCopyOnSelect.ts
- useIssueFlagBanner.ts
- useClaudeCodeHintRecommendation.tsx
- useLspPluginRecommendation.tsx
- usePluginRecommendationBase.tsx
- useOfficialMarketplaceNotification.tsx
- usePromptsFromClaudeInChrome.tsx
- useAwaySummary.ts
- useChromeExtensionNotification.tsx
- useTaskListWatcher.ts
- useIDEIntegration.tsx
- useSessionBackgrounding.ts
- useInboxPoller.ts
- useDynamicConfig.ts
- useQueueProcessor.ts
- useMailboxBridge.ts
- useSkillsChange.ts
- useMergedClients.ts
- useMergedCommands.ts
- useManagePlugins.ts
- useIdeSelection.ts
- useCanUseTool.tsx
- useSwarmInitialization.ts
- useBackgroundTaskNavigation.ts
- useCancelRequest.ts
- useCommandKeybindings.tsx
- useTeammateViewAutoExit.ts
- useApiKeyVerification.ts
- useGlobalKeybindings.tsx
- useAfterFirstRender.ts
- useAssistantHistory.ts
- useDirectConnect.ts
- useSSHSession.ts
- useRemoteSession.ts
- useSkillImprovementSurvey.ts
- usePrStatus.ts
- useVimInput.ts
- useTypeahead.tsx
- unifiedSuggestions.ts
- useHistorySearch.ts
- useInputBuffer.ts
- useArrowKeyHistory.tsx
- usePromptSuggestion.ts
- useMemoryUsage.ts
- useVoiceEnabled.ts
- useCommandQueue.ts
- useIdeAtMentioned.ts
- useIdeConnectionStatus.ts
- useUpdateNotification.ts
- useDiffInIDE.ts
- useIdeLogging.ts
- useReplBridge.tsx
- useNotifyAfterTimeout.ts
- useLogMessages.ts
- useVoice.ts
- useMergedTools.ts
- useVirtualScroll.ts
- useDiffData.ts
- useTurnDiffs.ts
- useSearchInput.ts
- fileSuggestions.ts
- renderPlaceholder.ts
- usePasteHandler.ts
- useTextInput.ts
- useClipboardImageHint.ts
- useMinDisplayTime.ts
- useMainLoopModel.ts
- useElapsedTime.ts
- useSwarmPermissionPoller.ts
- useTasksV2.ts
- useBlink.ts
- useSettings.ts
- useExitOnCtrlCDWithKeybindings.ts
- useExitOnCtrlCD.ts
- useDoublePress.ts
- useSettingsChange.ts
- useTerminalSize.ts

### hooks/notifs/
- useModelMigrationNotifications.tsx
- useNpmDeprecationNotification.tsx
- useCanSwitchToExistingSubscription.tsx
- useDeprecationWarningNotification.tsx
- useRateLimitWarningNotification.tsx
- useIDEStatusIndicator.tsx
- useFastModeNotification.tsx
- useTeammateShutdownNotification.ts
- usePluginInstallationStatus.tsx
- usePluginAutoupdateNotification.tsx
- useMcpConnectivityStatus.tsx
- useAutoModeUnavailableNotification.ts
- useLspInitializationNotification.tsx
- useStartupNotification.ts
- useInstallMessages.tsx
- useSettingsErrors.tsx

### hooks/toolPermission/
- PermissionContext.ts
- permissionLogging.ts
- handlers/interactiveHandler.ts
- handlers/coordinatorHandler.ts
- handlers/swarmWorkerHandler.ts

### costHook.ts
- useCostSummary（费用追踪 hook）

---
## 3) Hook 分类（所有 hooks 的归类）

> 注：少数模块是 `hooks/` 中的 hook 辅助工具（如 `fileSuggestions.ts`、`renderPlaceholder.ts`、`unifiedSuggestions.ts`）。为完整性起见，它们被归入最接近的类别。

### A) 消息 / 会话 Hooks
- useAssistantHistory（将远程历史延迟加载到消息列表）
- useDeferredHookMessages（在不阻塞 REPL 的情况下注入 SessionStart hook 消息）
- useLogMessages（仅追加的转录日志记录 + 压缩处理）
- useInboxPoller（队友收件箱 → 轮次或队列化收件箱）
- useMailboxBridge（邮箱 → 空闲时提交消息）
- useQueueProcessor（在守卫条件允许时处理统一命令队列）
- useCommandQueue（订阅统一命令队列）
- useSessionBackgrounding（前台/后台切换运行中的任务，同步其消息）
- usePromptSuggestion（提示建议生命周期 + 分析）
- useTurnDiffs（从工具结果中推导每个轮次的文件差异）
- useHistorySearch（历史 UI 搜索）
- useInputBuffer / useArrowKeyHistory（输入历史编辑）
- useVimInput（类似 vim 的输入模式行为）
- useTypeahead（建议 UI 机制）
- unifiedSuggestions / fileSuggestions（建议数据源）

### B) 工具执行与权限 Hooks
- useCanUseTool（核心权限决策管道）
- toolPermission/PermissionContext（权限上下文 + hooks + 持久化）
- toolPermission/handlers/interactiveHandler（UI 提示 + 桥接/通道竞态）
- toolPermission/handlers/coordinatorHandler（先自动检查，再弹窗对话）
- toolPermission/handlers/swarmWorkerHandler（swarm worker → leader 权限）
- toolPermission/permissionLogging（分析 + OTel + 决策记录）
- useMergedTools（组装包含 MCP + 拒绝规则的工具池）
- useMergedCommands（合并 CLI 和 MCP 命令）
- useMergedClients（合并 MCP 客户端列表）
- useQueueProcessor（执行队列化输入）——也属于消息流
- useTaskListWatcher（任务模式 → 提交任务提示）
- useSwarmPermissionPoller（轮询 leader 的 worker 权限响应）
- useDynamicConfig（影响工具行为的 feature/config 值）

### C) 权限 / 安全 / 策略 Hooks
- useCanUseTool（权限核心）
- useSwarmPermissionPoller（worker 审批）
- useCancelRequest（Escape/Ctrl+C 处理，agent 终止）
- useExitOnCtrlCD / useExitOnCtrlCDWithKeybindings
- useApiKeyVerification
- useSettingsChange（设置变更检测）
- useSettings（设置访问）

### D) 状态管理 Hooks
- useAppState / useSetAppState / useAppStateStore（来自 `state/AppState.tsx`）
- useMainLoopModel（模型解析 + GrowthBook 刷新）
- useTasksV2（+ useTasksV2WithCollapseEffect）
- useSwarmInitialization（初始化 swarm 上下文 + hooks）
- useSessionBackgrounding
- useIdeSelection / useIdeConnectionStatus / useIdeLogging
- useSkillsChange
- useManagePlugins
- useDynamicConfig

### E) UI / 输入 / 交互 Hooks
- useTextInput（核心输入编辑 + 按键处理）
- usePasteHandler（粘贴批处理 + 图片粘贴）
- useSearchInput
- useVirtualScroll
- useDiffInIDE / useDiffData
- useMinDisplayTime
- useBlink
- useAfterFirstRender
- useCommandKeybindings / useGlobalKeybindings
- useTerminalSize
- useClipboardImageHint
- useCopyOnSelect
- useNotifyAfterTimeout
- useTeammateViewAutoExit
- useBackgroundTaskNavigation
- useVoice / useVoiceEnabled / useVoiceIntegration
- useIDEIntegration

### F) 分析 / 通知 Hooks
- useLogMessages（转录日志）
- usePromptSuggestion（提示建议分析）
- useManagePlugins（插件遥测）
- useCostSummary（退出时记录费用）
- notifs/*（所有通知 hooks）
- useUpdateNotification
- useIssueFlagBanner
- usePrStatus
- useMemoryUsage
- useElapsedTime
- useSkillImprovementSurvey
- useClaudeCodeHintRecommendation
- useLspPluginRecommendation
- useOfficialMarketplaceNotification
- useChromeExtensionNotification

---
## 4) 关键 Hooks 深入分析

### 4.1 useCanUseTool — 工具权限检查
**文件**：`hooks/useCanUseTool.tsx` + `hooks/toolPermission/*`

**用途**：工具执行的核心守门人。给定工具 + 输入 + 上下文，返回 `PermissionDecision`。

**管道流程**：
1. **创建 PermissionContext**（`createPermissionContext`）：
   - 追踪工具/输入/消息/toolUseId、队列操作、中断处理。
   - 封装权限更新持久化和 hook 执行。
2. **配置允许/拒绝**（`hasPermissionsToUseTool`）：
   - 如果允许 → 立即返回允许。
   - 如果拒绝 → 返回拒绝（并记录自动模式拒绝追踪）。
3. **Ask 流程**（交互式）：
   - 可选地先通过 `handleCoordinatorPermission` 进行**coordinator 检查**（hooks、分类器）。
   - 可选地通过 `handleSwarmWorkerPermission` 进行 **swarm worker** 解析。
   - 可选地对 bash 工具进行**分类器预测性**审批。
   - 回退到**交互式对话框**（`handleInteractivePermission`），创建 UI 队列条目。
4. **清理**：即使在错误/中断情况下也会清除分类器标记。

** notable 集成**：
- **分类器**：bash 工具分类器在高置信度时自动审批。
- **自动模式**：拒绝被记录 + 发送通知。
- **桥接/通道**：交互式 handler 可以竞速 CCR 响应和通道审批。

### 4.2 消息处理 hooks（LLM 消息流）
**关键 hooks**：`useQueueProcessor`、`useCommandQueue`、`useDeferredHookMessages`、`useLogMessages`、`useAssistantHistory`、`useInboxPoller`、`useMailboxBridge`、`useReplBridge`

**流程概要**：
1. **用户输入**进入 prompt 组件，成为队列化命令（`messageQueueManager`）。
2. **useQueueProcessor** 订阅队列 + 查询守卫，空闲时调用 `executeQueuedInput`。
3. **useDeferredHookMessages** 在第一次 API 调用之前插入 SessionStart hook 消息（不阻塞 UI）。
4. **LLM 响应**变成 `Message[]`（assistant + 工具结果），然后：
   - `useLogMessages` 使用压缩安全逻辑将它们追加到转录。
   - `useTurnDiffs` 从工具结果中提取文件差异摘要。
5. **远程 + 队友输入**：
   - `useInboxPoller` 读取队友收件箱，路由权限，并对消息进行队列化/分发。
   - `useMailboxBridge` 轮询邮箱，空闲时自动提交。
   - `useReplBridge` 将会话同步到 CCR 远程会话，并将入站 CCR 消息注入队列。
6. **历史**：
   - `useAssistantHistory` 将远程历史分页加载到消息列表（只读查看）。

### 4.3 工具执行 hooks（工具调用处理）
**关键 hooks**：`useMergedTools`、`useCanUseTool`、`useQueueProcessor`、`useSwarmPermissionPoller`、`useTaskListWatcher`

- `useMergedTools` 构建活跃工具池（内置工具 + MCP 工具）及拒绝规则。
- `useCanUseTool` 确定每个工具调用的允许/拒绝。
- `useQueueProcessor` 在守卫条件允许时将队列化输入送入执行管道。
- `useSwarmPermissionPoller` 在以 worker 身份运行时从 team leader 解析权限。
- `useTaskListWatcher` 监视任务列表目录并将任务作为提示提交。

### 4.4 useAppState — 主应用状态 hook
**文件**：`state/AppState.tsx`

- 用 `useSyncExternalStore` 包装自定义 store（`createStore`），支持基于选择器的订阅。
- `AppStateProvider` 强制单一 provider 实例并应用设置变更。
- `useSetAppState` 返回稳定的 setter 用于非响应式更新。
- `useAppStateMaybeOutsideOfProvider` 允许在 provider 可能不存在的上下文中安全访问。

这个 hook 是所有响应式状态的中枢：设置、权限、任务、通知、插件、MCP 等。

---

## 5) 状态管理（state/ 目录）

**文件**：
- `AppStateStore.ts` — 定义完整的 AppState 模式（深度不可变数据 + 可变 task 映射）、默认值和类型。
- `store.ts` — 最小化的发布/订阅 store，提供 `getState`、`setState`、`subscribe`。
- `AppState.tsx` — React provider + hooks（`useAppState`、`useSetAppState`、`useAppStateStore`）。
- `selectors.ts` — 纯选择器（如将输入路由到查看中的 agent）。
- `onChangeAppState.ts` — AppState 变更时的集中副作用（同步权限模式、设置持久化等）。
- `teammateViewHelpers.ts` — 视图状态转换 + 任务释放行为。

**设计要点**：
- 大部分状态使用 **DeepImmutable** 来强制不可变性，包含函数类型的 task 映射除外。
- 权限模式同步的**单一检查点**：`onChangeAppState` 发出外部元数据更新。
- **状态切片**包括：权限、任务、MCP、插件、通知、收件箱、swarm 上下文、提示建议、预测等。

---

## 6) React Context Providers（context.ts + context/）

### context/ 中的 Providers
- **MailboxProvider**（`context/mailbox.tsx`）：提供跨组件消息传递的邮箱。
- **VoiceProvider**（`context/voice.tsx`）：语音状态的独立 store。
- **Notifications**（`context/notifications.tsx`）：hook 使用 AppState 管理队列/当前通知流。
- **PromptOverlayProvider**（`context/promptOverlayContext.tsx`）：浮动叠加层数据 + prompt UI 对话框。
- **QueuedMessageProvider**（`context/QueuedMessageContext.tsx`）：提供队列化消息渲染上下文。
- **ModalContext**（`context/modalContext.tsx`）：全屏模态框布局的模态框尺寸 + 滚动引用。
- **Overlay tracking**（`context/overlayContext.tsx`）：使用 AppState 的 `activeOverlays` 协调 Escape 键行为。
- **StatsProvider**（`context/stats.tsx`）：持久化到项目配置的指标计数器 + 直方图。
- **FpsMetricsProvider**（`context/fpsMetrics.tsx`）：暴露 FPS 指标的 getter。

### context.ts（非 React 的 prompt 上下文）
- **getSystemContext**：有缓存的系统上下文（git 状态、缓存破坏器注入）。
- **getUserContext**：有缓存的用户上下文（CLAUDE.md 聚合、当前日期）。

这些被注入到模型 prompt 中，而非 UI。

---
## 7) 数据流（LLM API → hooks → 组件 → 用户）

**高层链路**：
1. **输入**：`useTextInput` → messageQueueManager 入队。
2. **队列**：`useCommandQueue` + `useQueueProcessor` 在查询守卫空闲时释放队列化输入。
3. **Pre-hook 上下文**：`useDeferredHookMessages` 在首次 API 调用前插入 SessionStart hook 消息。
4. **权限检查**：`useCanUseTool` 调解工具调用（配置 → hooks → 分类器 → 交互式/CCR）。
5. **LLM 响应**：assistant 消息 + 工具结果进入 `Message[]` 状态。
6. **后处理**：
   - `useLogMessages` 记录转录。
   - `useTurnDiffs` 推导每轮次的文件差异。
   - `useReplBridge` 将对话转发到 CCR（并注入入站 CCR 消息）。
7. **UI**：组件渲染消息列表、通知、叠加层等。

**外部输入**：
- **队友消息**通过 `useInboxPoller` → 队列化或立即提交。
- **邮箱**通过 `useMailboxBridge` → 空闲时提交。
- **CCR 桥接**通过 `useReplBridge` → 将入站消息作为 prompt 输入入队。

---

## 8) Hook 组合模式

1. **外部 store 订阅**：大量使用 `useSyncExternalStore` 来避免 Ink 上下文传播延迟（如命令队列、app 状态、语音 store）。
2. **Effect + ref 守卫**：`useAssistantHistory`、`useLogMessages`、`useTaskListWatcher` 等 hooks 使用 ref 避免重新渲染抖动，并保持稳定的增量状态。
3. **竞速编排**：`handleInteractivePermission` 使用"一次性解析"守卫来竞速用户交互、hooks、分类器、桥接和通道响应。
4. **模块化权限流**：`useCanUseTool` 委托给 handler 模块（coordinator、swarm worker、interactive）实现清晰分离。
5. **单一数据源**：AppState 保持集中，hooks 读取选择器而非深层传递 props。
6. **缓存合并**：`useMergedTools/Commands/Clients` 使用 `useMemo` 防止下游工具池的抖动。

---

## 9) Hooks 如何连接到工具系统

- **工具池组装**：`useMergedTools` 为 REPL 构建可用工具集（内置 + MCP）。
- **权限执行**：`useCanUseTool` + `PermissionContext` 决定允许/拒绝并处理持久化。
- **遥测**：`permissionLogging` 记录决策和代码编辑工具使用情况。
- **Worker/leader 权限**：`useSwarmPermissionPoller` + `useInboxPoller` 协调队友之间的审批。
- **桥接权限**：`useReplBridge` 通过桥接回调将 CCR 控制消息接入权限流。

---

## 10) costHook.ts — 费用追踪

`useCostSummary` 挂载一个退出处理函数，具体行为：
- 打印格式化的总费用（如果存在控制台计费访问权限）。
- 持久化会话费用（可选附带 FPS 指标）。

---

## 11) 总结要点

- 本模块中的 hooks 是 CLI 的**执行骨架**：消息队列、权限和状态同步。
- **AppState store** 是一切的基础；hooks 主要是 store、服务和 Ink UI 之间的粘合层。
- **工具权限**是最复杂的系统，结合了 hooks、分类器、用户 UI、CCR 桥接和队友工作流。
- **远程/队友集成**（桥接 + 收件箱）将外部输入统一到同一个队列驱动管道中。
