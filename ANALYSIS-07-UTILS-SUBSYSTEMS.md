# Claude Code CLI v2.1.88 — Module 7: Utils Core Subsystems

## Scope
This report covers the most architecturally significant subsystems in `src/utils/` with emphasis on settings and permissions. Source root: `/Users/wudi/data/code/ai_tools/research/claude-code-cli/src-restored/src/utils`.

## 1) Utils Directory Map (Functional Areas)
**Legend:** key subsystems in **bold**, most relevant to scope in _italics_.

- **Settings & Policy**
  - _settings/_ (settings.json layering, validation, MDM, change detection)
  - managedEnv.ts (settings.env application and trust gating)
  - settingsCache.ts, internalWrites.ts, validation.ts, permissionValidation.ts, schemaOutput.ts
- **Permissions & Safety**
  - _permissions/_ (rules, modes, classifiers, denial tracking, sync)
  - autoModeDenials.ts, classifierApprovals.ts, sandbox/, path validation
- **Authentication & Credentials**
  - _auth.ts_, authFileDescriptor.ts, authPortable.ts
  - secureStorage/, keychainPrefetch.ts, aws.ts/gcp auth refresh, billing.ts
- **Configuration & State**
  - _config.ts_ (global + per-project config)
  - configConstants.ts, env.ts, envUtils.ts, envValidation.ts
- **Messaging & Transcript**
  - _messages.ts_, messages/ (message utilities)
  - attachments.ts, messagePredicates.ts, displayTags.ts
- **Thinking / Reasoning**
  - _thinking.ts_, effort.ts, planModeV2.ts
- **Agent / Swarm / Teams**
  - _swarm/_ (teammate spawning, backends, permission sync)
  - agentContext.ts, agentId.ts, agentSwarmsEnabled.ts, teammate*.ts
- **Performance & Profiling**
  - _fastMode.ts_, effort.ts, startupProfiler.ts, headlessProfiler.ts
- **Platform & Environment**
  - _platform.ts_, windowsPaths.ts, xdg.ts, systemDirectories.ts
- **Git / Worktrees**
  - _worktree.ts_, worktreeModeEnabled.ts, getWorktreePaths.ts
- **Skills & Commands**
  - _skills/skillChangeDetector.ts_ (dynamic skills reload)
- **Input & UI Glue**
  - _earlyInput.ts_, promptEditor.ts, keyboardShortcuts.ts, terminal.ts

> Note: The directory contains 564 files; this map groups them by primary subsystem.

---

## 2) Settings System (Loading, Sources, MDM, Change Detection)

### 2.1 Source Types & Paths
Settings are represented as `SettingsJson` (Zod schema in `utils/settings/types.ts`). Sources are enumerated by `SettingSource` and include:
- `userSettings` → `~/.claude/settings.json` (or `cowork_settings.json` if cowork mode)
- `projectSettings` → `<project>/.claude/settings.json`
- `localSettings` → `<project>/.claude/settings.local.json` (gitignored)
- `flagSettings` → CLI flag `--settings` path + inline SDK settings
- `policySettings` → managed/admin settings (remote/MDM/file/HKCU)

### 2.2 Managed Settings Resolution (Policy Settings)
Policy settings use **first-source-wins** semantics (not merge-all):
1. **Remote managed settings** (cache) — highest priority
2. **MDM / admin registry / macOS plist** (`HKLM` on Windows or `/Library/Managed Preferences/` on macOS)
3. **Managed file**: `/etc/claude-code/managed-settings.json` + drop-ins in `/etc/claude-code/managed-settings.d/*.json`
4. **HKCU** (user-writable policy) — lowest priority

**Key file logic:** `utils/settings/settings.ts`
- `getSettingsForSource('policySettings')` returns the first non-empty source above.
- `getPolicySettingsOrigin()` reports which source won.

**Managed file drop-ins:**
- `managed-settings.json` is base (lowest precedence).
- `managed-settings.d/*.json` are merged **alphabetically** and override base (systemd-style drop-in semantics).

### 2.3 Non-policy Settings Merge Order
Settings from file-based sources are merged **low → high** priority using `lodash.mergeWith` with array concatenation + dedupe:
1. **Plugin settings base** (lowest)
2. `userSettings`
3. `projectSettings`
4. `localSettings`
5. `flagSettings` (+ inline SDK settings)
6. `policySettings` (winner from the policy chain above)

Arrays merge with `settingsMergeCustomizer()` to **concatenate + dedupe**. Explicit `undefined` in `updateSettingsForSource()` deletes keys.

### 2.4 Validation & Tolerance
- `parseSettingsFile()` loads JSON, filters invalid permission rules **before** schema validation to avoid rejecting entire file due to one bad rule.
- Invalid files yield `ValidationError[]` but do not crash the load.
- Schema is deliberately **backward compatible** with `.optional()`, `.passthrough()` on `permissions`, and safe `.catch()` in select fields.

### 2.5 Caching & Change Detection
- `getSettingsWithErrors()` uses **session cache** (`settingsCache`) to avoid repeated disk I/O.
- `changeDetector.ts` uses **chokidar** to watch settings files and managed drop-in directory with stability thresholds.
- MDM sources cannot be watched; a **30-minute poll** (`refreshMdmSettings`) updates caches and triggers a reset.
- Internal writes are tagged by `markInternalWrite()` to avoid infinite change loops.

### 2.6 Settings Security & Trust Implications
- Some fields are excluded from project settings for safety (e.g., skip dangerous/auto mode prompts are read only from trusted sources).
- `allowManagedPermissionRulesOnly` enforces use of **policy rules only** (see permissions).
- `strictPluginOnlyCustomization` in policy settings locks customization surfaces (`skills`, `agents`, `hooks`, `mcp`).

---

## 3) Permission System (Rules, Modes, Denials, Auto Mode)

### 3.1 Rule Sources
Permission rules flow from: `userSettings`, `projectSettings`, `localSettings`, `policySettings`, `flagSettings`, plus **runtime** sources: `cliArg`, `command`, `session`.

`permissionsLoader.ts` loads rules per source by parsing `settings.permissions.{allow|deny|ask}` with `permissionRuleParser`.
- If `allowManagedPermissionRulesOnly` is set in policy settings, **only** policy rules are loaded.

### 3.2 Core Decision Pipeline (`permissions.ts`)
**Order of checks:**
1. **Rule-based checks**
   - Deny rule (tool-level) → deny
   - Ask rule (tool-level) → ask (except sandbox-auto-allow for Bash)
   - Tool-specific `checkPermissions()` (e.g., Bash subcommand rules) → may deny/ask
   - Safety checks (`.git`, `.claude`, `.vscode`, shell configs) are **bypass-immune**
2. **Mode overrides**
   - `bypassPermissions` / `plan` (if bypass allowed) → allow
   - Always-allow rule → allow
3. **Default outcome**: `passthrough` → `ask` (with synthesized prompt)
4. **Headless/Auto logic**
   - `dontAsk` mode converts ask→deny
   - `auto` (TRANSCRIPT_CLASSIFIER) uses classifier; tracks denials and can fall back to prompt after limits
   - Headless agents run PermissionRequest hooks; otherwise auto-deny

### 3.3 Permission Modes (`PermissionMode.ts`, `getNextPermissionMode.ts`)
- Modes include `default`, `acceptEdits`, `plan`, `bypassPermissions`, `dontAsk`, and `auto` (classifier enabled).
- Cycling logic respects environment and auto-mode availability; `auto` is ant-only and gated by feature flags.

### 3.4 Denial Tracking (Auto Mode)
- `denialTracking.ts` tracks consecutive and total denials.
- Thresholds: `maxConsecutive=3`, `maxTotal=20`.
- When thresholds hit, the system **falls back to prompting** or aborts headless sessions.

### 3.5 Swarm Permission Sync
- `swarm/permissionSync.ts` provides leader-worker permission coordination via mailbox and/or filesystem.
- Workers send permission requests to leader; leader responds with approval/denial + optional permission updates.

---

## 4) Authentication (OAuth, API Keys, Subscription)

### 4.1 Auth Sources & Precedence
`auth.ts` handles both OAuth and API-key auth. Key decisions:
- **Bare mode** (`--bare`) → API-key only, no OAuth, no keychain.
- **Managed OAuth contexts** (CCR/desktop) avoid picking up user API key from settings.
- Token sources (in order):
  1. `ANTHROPIC_AUTH_TOKEN` (non-managed)
  2. `CLAUDE_CODE_OAUTH_TOKEN` / OAuth FD (CCR)
  3. `apiKeyHelper` (settings)
  4. Keychain / config (`/login` managed key)

### 4.2 API Key Helper
- `apiKeyHelper` is a command in settings; cached with TTL (default 5 min).
- Guarded by workspace trust when set in project/local settings.
- Stale-while-revalidate semantics: return stale key while refreshing.

### 4.3 OAuth Token Storage
- Tokens stored in **secure storage** (`secureStorage/`).
- `saveOAuthTokensIfNeeded()` writes `claudeAiOauth` with access/refresh/expiry + subscription type.
- `clearOAuthTokenCache()` invalidates memoized tokens and keychain caches on 401.
- Handles cross-process staleness by checking `.credentials.json` mtime.

### 4.4 Subscription / Billing
- `getOauthProfileFromOauthToken` populates subscription metadata (type/rate limit tier).
- Fast Mode and other features consult subscription state (`isProSubscriber`, etc.).

---

## 5) Configuration Architecture (Global + Project + Settings Layering)

### 5.1 Global Config (`~/.claude.json`)
- `config.ts` defines `GlobalConfig` and `ProjectConfig` stored in `~/.claude.json`.
- Uses **write-through cache** with `fs.watchFile` to keep in-memory state fresh.
- Writes are guarded by lockfiles and an **auth-loss guard** to prevent clobbering corrupted partial reads.
- Backups are stored in `~/.claude/backups/` with rotation.

### 5.2 Project Config
- `projects` map keyed by normalized path; used for trust, onboarding flags, worktree sessions, and MCP approvals.
- Trust is inherited from parent directories (accepting trust at a parent applies to children).

### 5.3 Config vs Settings
- **Global config** (state/history/preferences) lives in `~/.claude.json`.
- **Settings** (behavior and policy) live in `settings.json` (user/project/local/managed).
- Settings are layered (see section 2) and can be updated at runtime via change detector.

---

## 6) Message System (Creation + Manipulation)

### 6.1 Core Message Builders
`messages.ts` provides constructors and helpers for:
- `createAssistantMessage`, `createUserMessage`, `createProgressMessage`
- Synthetic rejection/interrupt/denial messages with guidance (`DENIAL_WORKAROUND_GUIDANCE`)
- Tool result pairing utilities and synthetic placeholders for missing tool results

### 6.2 Normalization & Reordering
- `normalizeMessages()` splits multi-block messages into single-block entries with deterministic UUIDs.
- `reorderMessagesInUI()` groups tool_use + pre/post hook attachments + tool_results together.
- Lookups (O(1) message graph) built via `buildMessageLookups()`.

### 6.3 Denial Messaging
- Auto-mode classifier denials are formatted with a prefix so UI can render concise summaries.
- `buildClassifierUnavailableMessage()` directs retry and safe fallback operations.

---

## 7) Thinking / Reasoning Configuration

### 7.1 Thinking Support
`thinking.ts` determines model thinking support and default behavior:
- `modelSupportsThinking()` gated by provider and model family (Claude 4+).
- `modelSupportsAdaptiveThinking()` allowlist (Opus/Sonnet 4.6) with safe defaults for 1P/Foundry.
- `shouldEnableThinkingByDefault()` consults `settings.alwaysThinkingEnabled` and `MAX_THINKING_TOKENS`.

### 7.2 Effort Levels (`effort.ts`)
- `effortLevel` in settings controls token budget/quality level (`low|medium|high|max`).
- Model capability checks for effort and `max` (Opus 4.6 only).
- Precedence: env override → appState effort → model default.
- `getDefaultEffortForModel()` sets default medium for Opus 4.6 in Pro/Max/Team (with GB gate).

---

## 8) Swarm / Team Utilities

### 8.1 Team Files & Lifecycle
`swarm/teamHelpers.ts` manages `~/.claude/teams/<team>/config.json`:
- Stores members, panes, modes, allowed paths, and session metadata.
- Supports cleanup of team dirs and worktrees on shutdown.

### 8.2 Teammate Initialization
`swarm/teammateInit.ts` registers hooks for teammates:
- Applies team-wide allowed paths as session permission rules.
- Sends idle notifications to leader via mailbox on stop events.

### 8.3 Backend Selection
`swarm/backends/registry.ts` chooses execution backend:
- Priorities: tmux (if inside tmux), iTerm2 with it2, fallback tmux, else error.
- `isInProcessEnabled()` selects in-process for non-interactive sessions or when no pane backend available.

### 8.4 Permission Sync
`swarm/permissionSync.ts` provides leader-mediated approvals for worker tool use, via mailbox and persistent files.

---

## 9) Performance Features (Fast Mode, Effort, Startup Profiling)

### 9.1 Fast Mode (`fastMode.ts`)
- Gated by feature flags and org-level policy endpoint `/api/claude_code_penguin_mode`.
- Requires first-party provider; disabled for Bedrock/Vertex/Foundry.
- Uses cached org status in global config to reduce startup calls.
- Runtime state includes cooldown after rate limits with event signals.

### 9.2 Effort Levels
See section 7.2. Effort levels integrate with thinking defaults and model capabilities.

### 9.3 Startup Profiler (`startupProfiler.ts`)
- Sampled timing logging (100% ant, 0.5% external).
- Detailed profiling when `CLAUDE_CODE_PROFILE_STARTUP=1` writes per-session report to `~/.claude/startup-perf/<session>.txt`.

---

## 10) Platform Abstraction

### 10.1 Platform Detection (`platform.ts`)
- Detects `macos`, `windows`, `wsl`, `linux`, `unknown`.
- Uses `/proc/version` to identify WSL.
- `getLinuxDistroInfo()` reads `/etc/os-release`.
- `detectVcs()` scans for VCS markers (`.git`, `.hg`, `.svn`, `.jj`, `.sl`, etc.).

### 10.2 Secure Storage (macOS Keychain)
- macOS uses keychain storage with caching and fallback to plaintext storage.
- Plaintext storage writes `~/.claude/.credentials.json` with `0600` permissions.
- Fallback storage deletes stale primary entries to avoid stale-shadowing fresh secondary data.

---

## Appendix: Notes on Config Layering vs Managed Env
- `managedEnv.ts` applies `settings.env` in two phases: **trusted sources before trust** and project/local **safe vars after trust**.
- This ensures enterprise/CLI settings can set routing or auth vars early, while untrusted project settings cannot hijack provider routing.
- Policy settings still win (highest priority) but are filtered to prevent host-managed provider overrides when `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` is set.
