# ANALYSIS-03 — Slash Commands System (Claude Code CLI v2.1.88)

Source scope: `src/commands.ts`, `src/types/command.ts`, and sampled command implementations in `src/commands/`.

---

## 1. Command Interface & Registration

### Core Command Types (from `src/types/command.ts`)

A **Command** is `CommandBase` + one of three variants:

- **PromptCommand** (`type: 'prompt'`)
  - Expands to prompt content sent to the model.
  - Fields: `progressMessage`, `contentLength`, `source`, `getPromptForCommand(...)`.
  - Optional: `allowedTools`, `model`, `disableNonInteractive`, `hooks`, `context` (`inline|fork`), `agent`, `effort`, `paths`.
- **LocalCommand** (`type: 'local'`)
  - Non-UI command executed locally.
  - Fields: `supportsNonInteractive`, `load()` returning `{ call(...) }`.
- **LocalJSXCommand** (`type: 'local-jsx'`)
  - UI command rendered in Ink/React.
  - `load()` returns `{ call(...) }` which yields a React node.

**CommandBase** key fields:
- `name`, `description`, `aliases` (optional)
- `isEnabled?()`, `isHidden?`
- `availability?: ['claude-ai'|'console']`
- `argumentHint?`, `whenToUse?`, `version?`
- `immediate?` (execute immediately without queue)
- `disableModelInvocation?`, `userInvocable?`
- `loadedFrom?` (`skills`, `plugin`, `bundled`, `mcp`, `commands_DEPRECATED`)
- `isSensitive?` (redact args)

### Registration & Composition (from `src/commands.ts`)

Registration happens in layers:

1. **Static built-ins** via `COMMANDS()` (memoized)
   - Imports from `src/commands/*` plus feature-flagged commands.
   - For `USER_TYPE === 'ant'` the list appends `INTERNAL_ONLY_COMMANDS`.
2. **Skills and plugins** loaded dynamically:
   - Skill dirs → `getSkillDirCommands()`
   - Plugin skills → `getPluginSkills()`
   - Bundled skills → `getBundledSkills()`
   - Built-in plugin skills → `getBuiltinPluginSkillCommands()`
   - Plugin commands → `getPluginCommands()`
   - Workflow scripts → `getWorkflowCommands()` (feature-gated)
3. **Final command set** via `getCommands(cwd)`:
   - Filters by `availability` (`meetsAvailabilityRequirement`) and `isEnabled()`.
   - Injects **dynamic skills** discovered during file operations, deduped by name.

Other key behaviors:
- `builtInCommandNames()` exposes set of built-in command names + aliases.
- `getSkillToolCommands()` returns prompt-type commands that models can invoke.
- `getSlashCommandToolSkills()` returns skills available in `/skills` UI.
- `clearCommandsCache()` resets command and skill caches.
- `REMOTE_SAFE_COMMANDS` and `BRIDGE_SAFE_COMMANDS` gate remote/bridge execution.

---

## 2. Command Categories (86 commands)

> Classification requested by scope. Some commands may logically overlap; listed once for clarity.

### Session Management
- `session` (remote session URL/QR)
- `resume`
- `export`
- `share` (internal-only)
- `rename`
- `rewind`

### Configuration
- `config`
- `model`
- `effort`
- `fast`
- `theme`
- `color`
- `output-style`
- `permissions`
- `privacy-settings`

### MCP / Plugins
- `mcp`
- `plugin`
- `reload-plugins`

### Memory / Context
- `memory`
- `compact`
- `context`
- `add-dir`
- `files`

### Auth
- `login`
- `logout`
- `oauth-refresh` (internal-only)

### Git / Code
- `branch`
- `diff`
- `pr_comments`
- `review`
- `autofix-pr` (internal-only)
- `tag`

### Development / Debug
- `debug-tool-call` (internal-only)
- `doctor`
- `heapdump`
- `perf-issue` (internal-only)
- `stats`
- `status`
- `cost`
- `usage`

### Agent / Tasks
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

### Remote
- `bridge`
- `remote-env`
- `remote-setup` (registered as `web-setup`)
- `teleport` (internal-only)

### Other
- `help`
- `exit`
- `upgrade`
- `feedback`
- `issue` (internal-only)
- `release-notes`
- `install-github-app`
- `install-slack-app`
- `btw`
- `clear`
- `copy`
- `summary` (internal-only)
- `passes`
- `hooks`
- `rate-limit-options`
- `sandbox-toggle`
- `reset-limits` (internal-only)
- `mock-limits` (internal-only)
- `break-cache` (internal-only)
- `backfill-sessions` (internal-only)
- `ant-trace` (internal-only)
- `bughunter` (internal-only)
- `good-claude` (internal-only)
- `ctx_viz` (internal-only)
- `onboarding` (internal-only)
- `env` (internal-only)
- `extra-usage`
- `thinkback`
- `thinkback-play`

---

## 3. Key Commands Deep Dive

### /memory (local-jsx)
- **Purpose**: edit Claude memory files.
- UI dialog prompts for a memory file, creates if missing, opens in editor.
- Uses `MemoryFileSelector`, `editFileInEditor`, and `getClaudeConfigHomeDir()`.
- Adds a system message describing editor source (`$EDITOR`/`$VISUAL`) and path.

### /compact (local)
- **Purpose**: clear transcript but retain summary.
- Supports custom summarization instructions (`argumentHint`).
- Flow:
  1. Filters messages after compact boundary.
  2. Tries **session memory compaction** first (if no custom instructions).
  3. If reactive compaction-only mode enabled, routes to reactive path.
  4. Otherwise runs micro-compact + full compaction.
  5. Resets compact state, clears caches, runs post-compact cleanup.
- Returns a `LocalCommandResult` of type `compact` with display text.

### /mcp (local-jsx)
- **Purpose**: manage MCP servers.
- Supports argument forms:
  - `/mcp enable [server|all]`
  - `/mcp disable [server|all]`
  - `/mcp reconnect <server>`
  - `/mcp no-redirect` (bypass plugin redirect)
- Base invocation shows MCP settings UI; ant users redirect to plugin settings.

### /plan (local-jsx)
- **Purpose**: enable plan mode or show plan file.
- If **not in plan mode**:
  - Switches permission mode to `plan`, updates tool permissions.
  - If args provided (and not `open`), sets `shouldQuery` to prompt model.
- If already in plan mode:
  - `open` → open plan file in editor.
  - Otherwise renders current plan content to text output.

### /skills (local-jsx)
- **Purpose**: list available skills.
- Renders `SkillsMenu` using `context.options.commands`.

### /tasks (local-jsx)
- **Purpose**: list/manage background tasks.
- Renders `BackgroundTasksDialog` with tool context.

### /review (prompt)
- Prompt-based command that instructs the model to:
  1. List or view PRs via `gh`.
  2. Diff PR.
  3. Produce a structured review.
- Separate `/ultrareview` is `local-jsx` and runs in Claude Code on the web.

---

## 4. Command Execution Flow

1. **User types** `/command ...`
2. **Command lookup**
   - `getCommands(cwd)` builds command list: built-ins + skills + plugins + workflows.
   - Filters by `availability` and `isEnabled()`.
3. **Resolve command**
   - `findCommand` matches `name`, `aliases`, or `userFacingName()`.
4. **Execute by type**
   - `local` → `load().call(args, context)` returns `LocalCommandResult`.
   - `local-jsx` → `load().call(onDone, context, args)` returns React node.
   - `prompt` → `getPromptForCommand(args, context)` returns prompt blocks.
5. **Post-execution**
   - Results may be displayed as `system` or `user` message.
   - For prompt commands, model receives expanded prompt content.

Additional gates:
- `REMOTE_SAFE_COMMANDS` limits commands in `--remote` mode.
- `BRIDGE_SAFE_COMMANDS` allowlist for remote control bridge.

---

## 5. Hidden / Internal (ANT-only) Commands

These are registered in `INTERNAL_ONLY_COMMANDS` and only appended for
`USER_TYPE === 'ant'` (non-demo). Many are stubbed in OSS build.

Representative internal commands:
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

Notes:
- Several internal commands are **stubbed** to `isEnabled: false` in the restored source (`ant-trace`, `bughunter`, `perf-issue`, `ctx_viz`, etc.).
- Internal commands are still part of `INTERNAL_ONLY_COMMANDS` and only visible to ant users.

---

## Sampled Command Implementations (evidence)

Sampled for depth across categories:
- `memory`, `compact`, `mcp`, `plan`, `skills`, `tasks`, `review`
- `session`, `resume`, `export`, `rename`
- `config`, `model`, `effort`, `fast`, `theme`, `color`, `permissions`, `privacy-settings`
- `branch`, `diff`, `pr_comments`
- `plugin`, `reload-plugins`
- `usage`, `stats`, `status`, `doctor`, `cost`
- `context`, `add-dir`, `files`

---

## Notes / Observations

- Command availability is **gated twice**: static `availability` + dynamic `isEnabled()`.
- Skills are treated as prompt commands; the system merges skills, plugins, and workflows into a single command registry.
- `/mcp` supports direct enable/disable actions without full UI navigation.
- `/plan` modifies permission mode and uses `shouldQuery` to trigger immediate model follow-up when relevant.
- Remote and bridge contexts have explicit allowlists to avoid unsafe command execution.
