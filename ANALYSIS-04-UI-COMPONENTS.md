# Module 4 — UI Components Layer (Claude Code CLI v2.1.88)

> Scope: `src/components/`, `src/ink/`, `src/ink.ts`, `src/screens/`, `replLauncher.tsx`, `dialogLaunchers.tsx`, `interactiveHelpers.tsx`.

## 1) UI Architecture Overview

Claude Code CLI renders a React-based TUI using a customized Ink layer. The root `src/ink.ts` wraps all renders in a `ThemeProvider`, so components can rely on theme-aware `ThemedBox`/`ThemedText` without manual wrapping at call sites. The UI architecture is composed of:

- **Ink runtime layer (`src/ink/`)**: custom renderer, layout, DOM, input events, and terminal IO.
- **Design system (`components/design-system/`)**: theme + UI primitives (Dialog, Pane, Byline, Ratchet, etc.).
- **REPL screen (`screens/REPL.tsx`)**: main interactive workspace combining message list, prompt input, task list, overlays, dialogs, and notifications.
- **Message pipeline**: messages are normalized, grouped, collapsed, and rendered into rows with streaming-aware memoization and virtualization.
- **Dialogs & setup flows**: `interactiveHelpers.tsx` and `dialogLaunchers.tsx` provide consistent mounting for modal-like UIs.

Key runtime flows:

- **`ink.ts`** exports `render`/`createRoot` and re-exports core Ink primitives/hooks. Every render is wrapped by `ThemeProvider` (ensures theme-aware components work everywhere).
- **`replLauncher.tsx`** dynamically imports App + REPL, then mounts with a passed renderer.
- **`interactiveHelpers.tsx`** orchestrates setup/flow dialogs (onboarding, trust, permission, approvals) before REPL.

## 2) Component Directory Map (Categorized)

**Top-level components (selection of key folders):**

```
components/
  App.tsx
  Messages.tsx / MessageRow.tsx / Message.tsx / MessageResponse.tsx
  PromptInput/
  permissions/
  design-system/
  diff/
  StructuredDiff*/
  messages/
  tasks/
  teams/
  hooks/
  mcp/
  sandbox/
  settings/
  shell/
  skills/
  ui/
  wizard/
```

**Design System**
- `design-system/ThemeProvider.tsx` — theme setting + preview + auto theme watcher.
- `design-system/ThemedBox.tsx` — theme-aware Box border/background resolution.
- `design-system/ThemedText.tsx` — theme-aware Text colors, dimming, hover cascade.
- `design-system/color.ts` — theme-aware colorize helper.
- `design-system/Dialog.tsx`, `Pane.tsx`, `Byline.tsx`, `KeyboardShortcutHint.tsx`, `Ratchet.tsx`, etc.

**Message Rendering**
- `Messages.tsx` — message normalization, grouping, collapsing, truncation, streaming, and virtualization.
- `MessageRow.tsx` — per-message rendering with static/dynamic heuristics + metadata.
- `Message.tsx` — dispatches to specialized message components.
- `messages/` — message subtype components (assistant/user/tool/system/attachments).
- `Markdown.tsx`, `MarkdownTable.tsx` — markdown rendering + streaming optimization.

**Prompt & Input**
- `PromptInput/PromptInput.tsx` — main input, suggestions, history, paste handling, agent routing.
- `TextInput.tsx`, `BaseTextInput.tsx`, `VimTextInput.tsx` — low-level text input.
- `PromptInput/*` — footer, suggestions, indicators, history search, help, status hints.

**Permissions & Dialogs**
- `permissions/PermissionRequest.tsx` — tool→dialog component routing.
- `permissions/*PermissionRequest` — tool-specific UIs (Bash, FileEdit, WebFetch, etc).
- `permissions/PermissionDialog.tsx`, `PermissionPrompt.tsx`, `PermissionExplanation.tsx` — shared shell.
- `dialogLaunchers.tsx` — thin launchers for modal dialogs.

**Diff & Tool Output**
- `StructuredDiff.tsx`, `StructuredDiffList.tsx` — syntax-highlighted structured patch rendering.
- `diff/*` — diff dialog, file list/detail views.
- `FileEditToolDiff.tsx` — file edit diff view for FileEditTool.

**Other UI Layers**
- `FullscreenLayout.tsx` — alternate screen layout + scroll chrome.
- `VirtualMessageList.tsx` — virtualized message list + transcript search.
- `TaskListV2.tsx`, `CoordinatorAgentStatus.tsx` — task panels.
- `LogSelector.tsx`, `ResumeConversation.tsx` — resume picker.
- `Doctor.tsx` — diagnostics view.

## 3) Ink Framework Layer (Custom Ink Extensions)

The project ships a custom Ink runtime in `src/ink/` (not a vanilla dependency), including:

- **Renderer pipeline**: `renderer.ts` builds a `Screen` buffer per frame, uses `render-node-to-output` with diff/blit optimizations, and handles alt-screen invariants.
- **Root lifecycle**: `root.ts` implements `renderSync`, async `render`, and `createRoot` (React 18-ish API), with a microtask boundary to avoid sync render race.
- **Input & events**: `events/` (input, click, focus), `parse-keypress.ts`, `use-input.ts`.
- **Layout & DOM**: `layout/`, `dom.ts`, `measure-element.ts`, `measure-text.ts`, `render-to-screen.ts`.
- **Terminal IO**: `termio/`, `terminal.ts`, `osc` helpers, `terminal-focus-state.ts`.
- **UX helpers**: `SearchHighlight`, selection, focus manager, alternate screen support, scrollbox.

Key behaviors:

- **Alt-screen safety**: renderer clamps screen height and logs if any UI renders outside `<AlternateScreen>` (prevents cursor/scroll desync).
- **Frame metrics**: `interactiveHelpers.getRenderContext` hooks `onFrame` to gather fps, flicker, and phase timing.
- **Selection/search**: `VirtualMessageList` integrates transcript search via screen scanning and match highlighting.

`src/ink.ts` re-exports Ink components/hooks and wraps renders with `ThemeProvider` so themed components render correctly in all entry points.

## 4) Screen System (Main Screens & Navigation)

`src/screens/` defines high-level top-level screens:

- **`REPL.tsx`** — main interactive TUI. Manages:
  - Prompt/transcript modes
  - message list + streaming tool output
  - permission prompts and tool use approvals
  - task panels, notifications, callouts
  - fullscreen layout / scrollback behaviors
- **`ResumeConversation.tsx`** — log picker + session resume flow, then mounts REPL.
- **`Doctor.tsx`** — diagnostics UI with status, warnings, settings validation.

REPL UI layout contains:

- **FullscreenLayout** (in fullscreen mode) with scroll chrome, sticky prompt, and virtual message list.
- **Message list**: `Messages` → `VirtualMessageList` (fullscreen) or plain list.
- **Prompt input**: `PromptInput` (includes TextInput, suggestions, footer, status).
- **Dialogs**: confirmation, permission prompts, and setup flows.

Navigation / modes:

- **Prompt vs Transcript**: REPL uses `screen` state to toggle transcript mode; transcript adds search bar and different rendering filters.
- **Virtualization**: large message histories render through `VirtualMessageList` to bound memory.

## 5) Key Components Deep Dive

### 5.1 Message Rendering (Assistant/User/Markdown/Code)

Pipeline (high-level):

1. **Normalize & reorder**: `Messages.tsx` uses `normalizeMessages`, `reorderMessagesInUI`, and `applyGrouping` to build renderable messages.
2. **Collapse & group**: collapses read/search groups, teammate shutdowns, and background bash notifications.
3. **Streaming-aware**: injects synthetic tool-use messages for streaming tool calls.
4. **Virtualization**: in fullscreen, `VirtualMessageList` virtualizes messages and enables transcript search.
5. **Row rendering**: `MessageRow.tsx` renders each message with static/dynamic heuristics (streaming tool results or unresolved hooks remain dynamic).
6. **Subtype dispatch**: `Message.tsx` delegates to message subtype components (assistant/user/system/attachments, tool uses, grouped tool uses, etc.).

Key message components:

- **`Message.tsx`**: dispatch for assistant/user/system/grouped messages.
- **`messages/AssistantTextMessage.tsx`**: uses `Markdown` for rich rendering.
- **`Markdown.tsx`**: token caching and streaming optimization; tables use custom layout.
- **`messages/AssistantToolUseMessage.tsx`**: renders tool calls.
- **`messages/UserToolResultMessage`**: renders tool results using tool-provided renderers.

Performance notes:

- `Messages.tsx` avoids re-parsing on scroll by memoizing heavy transforms and splits renderRange from transform steps.
- `VirtualMessageList` performs search indexing, scroll-to-match, and sticky prompt tracking with a non-intrusive side component (`StickyTracker`).

### 5.2 Permission Dialogs (Tool Permission Requests)

Permission system uses a generic permission dispatch:

- **`PermissionRequest.tsx`** chooses a specialized request component based on tool class (Bash, FileEdit, WebFetch, Skill, etc.).
- **Tool-specific dialogs** (example: `BashPermissionRequest.tsx`) implement classifier warnings, auto-approval hints, option selection and feedback input.
- **`PermissionDialog.tsx`** provides a common UI shell (border + title, optional subtitle and worker badge).
- **`PermissionPrompt.tsx`** provides the underlying selection UI with optional feedback text input and keybindings.
- **`PermissionExplanation.tsx`** supports on-demand explanation (Ctrl+E), lazy-loaded to avoid token costs unless requested.

### 5.3 Tool Output Rendering (Bash, Diffs, Tool Results)

- **Structured diffs**: `StructuredDiff.tsx` uses a Rust NAPI diff renderer (colorized) and caches gutter + content columns. It falls back to `StructuredDiffFallback` when highlighting disabled.
- **File edit diffs**: `FileEditToolDiff.tsx` builds diff data and uses `StructuredDiffList` to render per-hunk diff views; optimized to scan only context for large edits.
- **Diff dialog**: `diff/DiffDialog.tsx`, `DiffFileList.tsx`, `DiffDetailView.tsx` provide interactive diff inspection.
- **Tool results**: `UserToolResultMessage.tsx` selects between success/reject/error rendering, then `UserToolSuccessMessage` delegates to `tool.renderToolResultMessage` with theme and display options.

### 5.4 Input Handling (Text Input, Autocomplete, Multi-line)

- **`PromptInput.tsx`** is the primary orchestrator: mode switching (`prompt`/`bash`/etc), history search, suggestions, paste logic, image/text attachments, teammate routing, and footer navigation.
- **`TextInput.tsx`** wraps a custom input hook with cursor rendering, voice waveform cursor, and clipboard image hints.
- **`useTextInput.ts`** handles key mapping, multi-line editing, history navigation, kill ring, yank/pop, and Ctrl+Esc double-press behaviors.
- **`BaseTextInput.tsx`** renders text and cursor, supports highlights and inline ghost text.
- **`VimTextInput.tsx`** provides Vim-style input behavior for users who enable it.

Autocomplete / suggestions:

- Typeahead and suggestions integrate into the prompt footer, with modes for slash commands and file/path hints.

## 6) REPL Interface (replLauncher.tsx + Prompt)

- `replLauncher.tsx` dynamically imports App + REPL and mounts them with a provided renderer.
- `REPL.tsx` is the heart of the terminal interface: it coordinates state, tool permissions, streaming, message list, prompt input, overlays, and task views.
- `REPL.tsx` uses `FullscreenLayout` to render an alternate-screen layout, and toggles to transcript mode with additional UI (search bar, transcript footer).

## 7) Dialog System

Dialogs are mounted through a consistent setup path:

- **`interactiveHelpers.tsx`** provides `showDialog`, `showSetupDialog` (AppStateProvider + KeybindingSetup), and `showSetupScreens` for onboarding/trust/permission flows.
- **`dialogLaunchers.tsx`** defines thin dynamic-import wrappers to mount specific dialogs without duplicating wiring in main.
- **`design-system/Dialog.tsx`** and `PermissionDialog.tsx` are reusable shells with standardized keyboard guidance.

This architecture keeps modal-like UI consistent and safely isolated, even when different entry points (setup, resume, REPL) render dialogs.

## 8) Theming & Styling

Theming is centralized in `ThemeProvider` and themed components:

- **`ThemeProvider.tsx`** handles theme setting, preview, and `auto` mode (system theme detection and change watch via OSC 11 polling).
- **`ThemedBox.tsx` / `ThemedText.tsx`** resolve theme keys to raw colors (supports raw ANSI colors and theme keys).
- **`color.ts`** provides a curried theme-aware `color()` helper used in low-level rendering (e.g. TextInput).

Ink’s core components are theme-agnostic; theme resolution is handled in these wrappers.

## 9) Accessibility & Keyboard Navigation

Accessibility features are mostly keyboard-driven (consistent with terminal UI norms). Key elements:

- **`CLAUDE_CODE_ACCESSIBILITY`** environment toggle disables cursor inversion (TextInput cursor becomes a normal character).
- **Keybinding system** (`useKeybinding`, `useKeybindings`) governs navigation across dialogs, lists, and views.
- **Double-press safety** for destructive exit actions (Ctrl+C/Ctrl+D or Esc) implemented in `useTextInput` and Dialog helpers.
- **`NoSelect`** components are used to suppress selection in UI chrome (gutter, status, prompt guides).
- **Virtual list navigation**: `VirtualMessageList` supports keyboard navigation across messages via `MessageActionsNav` and `ScrollKeybindingHandler`.

While there are no explicit “screen reader” hooks, the text-based interface, focus handling (`useTerminalFocus`), and consistent keyboard semantics are designed to be accessible in terminal environments.

## 10) Component–Hook Integration (hooks/)

The UI layer heavily relies on custom hooks to encapsulate behavior and state:

- **Terminal hooks**: `useTerminalSize`, `useTerminalFocus`, `useTerminalTitle`, `useTerminalNotification`, `useTabStatus`.
- **Input hooks**: `useTextInput`, `useInput`, `useInputBuffer`, `useArrowKeyHistory`, `useHistorySearch`, `useTypeahead`.
- **State/notifications**: `useNotifications`, `useAppState`, `useSetAppState`.
- **Permissions**: `usePermissionExplainerUI`, permission feedback hooks (`useShellPermissionFeedback`).
- **Rendering/scroll**: `useVirtualScroll`, `useSearchInput`, `useSearchHighlight`.

This hook-driven model keeps complex UI logic modular and enables shared behavior between screens, dialogs, and components.

---

## File Index (Referenced)

- `src/ink.ts`
- `src/ink/*` (renderer, screen, root, components, hooks)
- `src/screens/REPL.tsx`, `ResumeConversation.tsx`, `Doctor.tsx`
- `src/replLauncher.tsx`
- `src/dialogLaunchers.tsx`
- `src/interactiveHelpers.tsx`
- `src/components/Messages.tsx`
- `src/components/MessageRow.tsx`
- `src/components/Message.tsx`
- `src/components/VirtualMessageList.tsx`
- `src/components/Markdown.tsx`
- `src/components/permissions/*`
- `src/components/PromptInput/PromptInput.tsx`
- `src/components/TextInput.tsx`
- `src/hooks/useTextInput.ts`
- `src/components/StructuredDiff.tsx`
- `src/components/FileEditToolDiff.tsx`
- `src/components/diff/*`

