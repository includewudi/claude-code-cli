# Claude Code CLI v2.1.88 — Module 6: Hooks & State Management

Scope: `src/hooks/`, `src/state/`, `src/costHook.ts`, `src/context.ts`, `src/context/*`

---

## 1) Hooks Architecture Overview (How hooks drive the CLI)

Claude Code’s React+Ink CLI is driven by a dense layer of hooks that:
- Bind **AppState** (custom store) to UI via `useSyncExternalStore` selectors.
- Bridge **message sources** (user input, teammate inbox, CCR bridge) into a unified queue.
- Orchestrate **tool permissioning** (config allow/deny, classifier checks, hooks, remote approvals).
- Manage **background tasks** (swarm teammates, task lists, session backgrounding).
- Provide **UX behaviors** (text input editing, overlay focus, notifications, suggestion UI).

Key architectural traits:
- **Central store** (`state/AppStateStore.ts` + `state/store.ts`) is the single source of truth; hooks read/write slices.
- **Queue-driven execution**: `useCommandQueue` + `useQueueProcessor` connect queued inputs to execution once guards allow.
- **Permission pipeline**: `useCanUseTool` + PermissionContext + handlers coordinate allow/deny across local, classifier, CCR bridge, and teammate leader approvals.
- **Async sync bridges**: `useReplBridge`, `useInboxPoller`, `useMailboxBridge` move messages between local UI, CCR web sessions, and teammate processes.

---

## 2) ALL Hooks/Hook-Adjacent Modules (Complete list first)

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
- useCostSummary (cost tracking hook)

---

## 3) Hook Categories (All hooks classified)

> Note: a few modules are hook-adjacent utilities in `hooks/` (e.g., `fileSuggestions.ts`, `renderPlaceholder.ts`, `unifiedSuggestions.ts`). They’re listed in their closest category for completeness.

### A) Message / Conversation Hooks
- useAssistantHistory (lazy-load remote history into message list)
- useDeferredHookMessages (inject SessionStart hook messages without blocking REPL)
- useLogMessages (append-only transcript logging + compaction handling)
- useInboxPoller (teammate inbox → turns or queued inbox)
- useMailboxBridge (mailbox → submit message when idle)
- useQueueProcessor (process unified command queue when guards allow)
- useCommandQueue (subscribe to unified command queue)
- useSessionBackgrounding (foreground/background a running task, sync its messages)
- usePromptSuggestion (prompt suggestion lifecycle + analytics)
- useTurnDiffs (derive per-turn file diffs from tool results)
- useHistorySearch (history UI search)
- useInputBuffer / useArrowKeyHistory (input history editing)
- useVimInput (vim-like input mode behaviors)
- useTypeahead (suggestion UI mechanics)
- unifiedSuggestions / fileSuggestions (suggestion data sources)

### B) Tool Execution & Permission Hooks
- useCanUseTool (central permission decision pipeline)
- toolPermission/PermissionContext (permission context + hooks + persistence)
- toolPermission/handlers/interactiveHandler (UI prompt + bridge/channel race)
- toolPermission/handlers/coordinatorHandler (automated checks first, then dialog)
- toolPermission/handlers/swarmWorkerHandler (swarm worker → leader permission)
- toolPermission/permissionLogging (analytics + OTel + decision recording)
- useMergedTools (assemble tool pool with MCP + deny rules)
- useMergedCommands (merge CLI & MCP commands)
- useMergedClients (merge MCP client lists)
- useQueueProcessor (executes queued inputs) — also message flow
- useTaskListWatcher (tasks mode → submit task prompts)
- useSwarmPermissionPoller (poll leader responses for worker permissions)
- useDynamicConfig (feature/config values impacting tool behavior)

### C) Permission / Safety / Policy Hooks
- useCanUseTool (permission core)
- useSwarmPermissionPoller (worker approvals)
- useCancelRequest (escape/ctrl+c handling, agent kill)
- useExitOnCtrlCD / useExitOnCtrlCDWithKeybindings
- useApiKeyVerification
- useSettingsChange (settings change detection)
- useSettings (settings access)

### D) State Management Hooks
- useAppState / useSetAppState / useAppStateStore (from `state/AppState.tsx`)
- useMainLoopModel (model resolution + GrowthBook refresh)
- useTasksV2 (+ useTasksV2WithCollapseEffect)
- useSwarmInitialization (init swarm context + hooks)
- useSessionBackgrounding
- useIdeSelection / useIdeConnectionStatus / useIdeLogging
- useSkillsChange
- useManagePlugins
- useDynamicConfig

### E) UI / Input / Interaction Hooks
- useTextInput (core input editing + key handling)
- usePasteHandler (paste batching + image paste)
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

### F) Analytics / Notifications Hooks
- useLogMessages (transcript logging)
- usePromptSuggestion (analytics on prompt suggestion)
- useManagePlugins (plugin telemetry)
- useCostSummary (cost logging on exit)
- notifs/* (all notification hooks)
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

## 4) Key Hooks Deep Dive

### 4.1 useCanUseTool — tool permission checking
**File**: `hooks/useCanUseTool.tsx` + `hooks/toolPermission/*`

**Purpose**: Central gatekeeper for tool execution. Given a tool + input + context, returns a `PermissionDecision`.

**Pipeline**:
1. **Create PermissionContext** (`createPermissionContext`):
   - Tracks tool/input/message/toolUseId, queue operations, abort handling.
   - Encapsulates permission updates persistence and hook execution.
2. **Config allow/deny** (`hasPermissionsToUseTool`):
   - If allow → immediately resolve allow.
   - If deny → resolve deny (and auto-mode denial tracking).
3. **Ask flow** (interactive):
   - Optionally **coordinator checks first** (hooks, classifier) via `handleCoordinatorPermission`.
   - Optionally **swarm worker** resolution via `handleSwarmWorkerPermission`.
   - Optional **classifier speculative** approval for bash.
   - Fallback to **interactive dialog** (`handleInteractivePermission`) with UI queue entry.
4. **Cleanup**: classifier flags cleared even on error/abort.

**Notable integrations**:
- **Classifier**: bash tool classifier auto-approves on high confidence.
- **Auto-mode**: denials recorded + notification.
- **Bridge/Channels**: interactive handler can race CCR responses and channel approvals.

### 4.2 Message processing hooks (LLM message flow)
**Key hooks**: `useQueueProcessor`, `useCommandQueue`, `useDeferredHookMessages`, `useLogMessages`, `useAssistantHistory`, `useInboxPoller`, `useMailboxBridge`, `useReplBridge`

**Flow sketch**:
1. **User input** enters prompt components and becomes a queued command (`messageQueueManager`).
2. **useQueueProcessor** subscribes to queue + query guard and calls `executeQueuedInput` when idle.
3. **useDeferredHookMessages** inserts SessionStart hook messages before the first API call (without blocking UI).
4. **LLM responses** become `Message[]` (assistant + tool results), then:
   - `useLogMessages` appends them to transcript with compaction-safe logic.
   - `useTurnDiffs` extracts file diff summaries from tool results.
5. **Remote + teammate inputs**:
   - `useInboxPoller` reads teammate inbox, routes permissions, and queues/dispatches messages.
   - `useMailboxBridge` polls mailbox and auto-submits when idle.
   - `useReplBridge` syncs conversation to CCR remote session and injects inbound CCR messages into queue.
6. **History**:
   - `useAssistantHistory` pages remote history into message list (viewer-only).

### 4.3 Tool execution hooks (tool call processing)
**Key hooks**: `useMergedTools`, `useCanUseTool`, `useQueueProcessor`, `useSwarmPermissionPoller`, `useTaskListWatcher`

- `useMergedTools` builds the active tool pool (built-ins + MCP tools) with deny rules.
- `useCanUseTool` determines allow/deny for each tool call.
- `useQueueProcessor` feeds queued inputs into the execution pipeline once guard conditions allow.
- `useSwarmPermissionPoller` resolves permissions from team leader when running as a worker.
- `useTaskListWatcher` watches task list directories and submits tasks as prompts.

### 4.4 useAppState — main application state hook
**File**: `state/AppState.tsx`

- Wraps a custom store (`createStore`) with `useSyncExternalStore` for selector-based subscriptions.
- `AppStateProvider` enforces single provider instance and applies settings changes.
- `useSetAppState` returns stable setter for non-reactive updates.
- `useAppStateMaybeOutsideOfProvider` allows safe access in contexts where provider may be absent.

This hook is the backbone of all reactive state: settings, permissions, tasks, notifications, plugins, MCP, etc.

---

## 5) State Management (state/ directory)

**Files**:
- `AppStateStore.ts` — defines the full AppState schema (deep immutable data + mutable task maps), defaults, and types.
- `store.ts` — minimal pub/sub store with `getState`, `setState`, `subscribe`.
- `AppState.tsx` — React provider + hooks (`useAppState`, `useSetAppState`, `useAppStateStore`).
- `selectors.ts` — pure selectors (e.g., route input to viewed agent).
- `onChangeAppState.ts` — centralized side effects when AppState mutates (sync permission mode, settings persistence, etc.).
- `teammateViewHelpers.ts` — view state transitions + task release behavior.

**Design points**:
- **DeepImmutable** used for most state to enforce immutability, except task maps containing function types.
- **Single chokepoint** for permission mode sync: `onChangeAppState` emits external metadata updates.
- **State slices** include: permissions, tasks, MCP, plugins, notifications, inbox, swarm contexts, prompt suggestions, speculation, etc.

---

## 6) React Context Providers (context.ts + context/)

### Providers in `context/`
- **MailboxProvider** (`context/mailbox.tsx`): provides a mailbox for cross-component message passing.
- **VoiceProvider** (`context/voice.tsx`): independent store for voice state.
- **Notifications** (`context/notifications.tsx`): hook uses AppState for queue/current notification flow.
- **PromptOverlayProvider** (`context/promptOverlayContext.tsx`): floating overlay data + dialog for prompt UI.
- **QueuedMessageProvider** (`context/QueuedMessageContext.tsx`): supplies queued message rendering context.
- **ModalContext** (`context/modalContext.tsx`): modal sizing + scroll ref for full-screen modal layouts.
- **Overlay tracking** (`context/overlayContext.tsx`): uses AppState `activeOverlays` to coordinate Escape key behavior.
- **StatsProvider** (`context/stats.tsx`): metrics counters + histograms persisted to project config.
- **FpsMetricsProvider** (`context/fpsMetrics.tsx`): exposes a getter for FPS metrics.

### context.ts (non-React prompt context)
- **getSystemContext**: memoized system context (git status, cache breaker injection).
- **getUserContext**: memoized user context (CLAUDE.md aggregation, current date).

These are injected into model prompts rather than UI.

---

## 7) Data Flow (LLM API → hooks → components → user)

**High-level chain**:
1. **Input**: `useTextInput` → messageQueueManager enqueue.
2. **Queue**: `useCommandQueue` + `useQueueProcessor` release queued input when query guard is idle.
3. **Pre-hook context**: `useDeferredHookMessages` inserts SessionStart hook messages before first API call.
4. **Permission checks**: `useCanUseTool` mediates tool calls (config → hooks → classifier → interactive/CCR).
5. **LLM response**: assistant messages + tool results go into `Message[]` state.
6. **Post-processing**:
   - `useLogMessages` records transcript.
   - `useTurnDiffs` derives per-turn file diffs.
   - `useReplBridge` forwards conversation to CCR (and injects inbound CCR messages).
7. **UI**: components render message list, notifications, overlays, etc.

**External inputs**:
- **Teammate messages** via `useInboxPoller` → queued or immediate submit.
- **Mailbox** via `useMailboxBridge` → submit when idle.
- **CCR bridge** via `useReplBridge` → enqueue inbound as prompt inputs.

---

## 8) Hook Composition Patterns

1. **External store subscription**: `useSyncExternalStore` is used heavily to avoid Ink context propagation delays (e.g., command queue, app state, voice store).
2. **Effect + ref guards**: hooks like `useAssistantHistory`, `useLogMessages`, `useTaskListWatcher` use refs to avoid re-render churn and to keep stable incremental state.
3. **Race orchestration**: `handleInteractivePermission` uses a “resolve-once” guard to race user interaction, hooks, classifier, bridge, and channel responses.
4. **Modular permission flow**: `useCanUseTool` delegates to handler modules (coordinator, swarm worker, interactive) for clean separation.
5. **Single source of truth**: AppState remains centralized, with hooks reading selectors rather than passing props deep.
6. **Memoized merges**: `useMergedTools/Commands/Clients` use `useMemo` to prevent churn in downstream tool pools.

---

## 9) How Hooks Connect to the Tools System

- **Tool pool assembly**: `useMergedTools` builds the usable tool set (built-ins + MCP) for REPL.
- **Permission enforcement**: `useCanUseTool` + `PermissionContext` decide allow/deny and handle persistence.
- **Telemetry**: `permissionLogging` logs decisions and code-edit tool usage.
- **Worker/leader permissions**: `useSwarmPermissionPoller` + `useInboxPoller` coordinate approvals across teammates.
- **Bridge permissions**: `useReplBridge` wires CCR control messages into permission flow via bridge callbacks.

---

## 10) costHook.ts — Cost Tracking

`useCostSummary` attaches an exit handler that:
- Prints formatted total cost (if console billing access is present).
- Persists session costs (optionally with FPS metrics).

---

## 11) Summary Takeaways

- Hooks in this module are the **execution fabric** of the CLI: message queues, permissions, and state synchronization.
- The **AppState store** underpins everything; hooks are mostly glue between store, services, and Ink UI.
- **Tool permissioning** is the most complex system, combining hooks, classifiers, user UI, CCR bridge, and teammate workflows.
- **Remote/teammate integrations** (bridge + inbox) unify external inputs into the same queue-driven pipeline.
