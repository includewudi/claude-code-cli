# Claude Code CLI v2.1.88 — Module 10: Special Feature Modules

Scope: keybindings/, vim/, voice/, memdir/, migrations/, plugins/, query/, native-ts/, outputStyles/, schemas/, moreright/, coordinator/

## 1. Vim Mode — Terminal Vim Keybindings

**Where:** `src/vim/`

**Core design:** Vim mode is a typed state machine that interprets keystrokes in **INSERT** or **NORMAL** modes, with a detailed command-state sub‑machine in NORMAL mode. The state machine types are effectively the documentation.

### State machine anatomy
- `VimState`: `INSERT` (tracks insertedText for dot‑repeat) vs `NORMAL` (tracks command parsing state).
- `CommandState` covers: `idle`, `count`, `operator`, `operatorCount`, `operatorFind`, `operatorTextObj`, `find`, `g`, `operatorG`, `replace`, `indent`.
- Persistent state: last change (for `.` repeat), last find (`f/F/t/T`), register content + linewise flag.

### Motions and operators
- Motions are pure cursor calculations (`resolveMotion` + `applySingleMotion`) with inclusivity and linewise semantics (`isInclusiveMotion`, `isLinewiseMotion`).
- Operators (delete/change/yank/etc.) are pure transformations driven by an `OperatorContext` (text, cursor, register, insertion).
- Operator logic handles text objects, find motions, and linewise ops (`dd`, `cc`, `yy`), plus `x`, `~`, `J`, `p/P`, `>`/`<`, `o/O`.
- Range handling avoids partial “image reference chip” deletions (`snapOutOfImageRef`).

### Text objects
- Text object parsing supports **words**, **quotes**, and **brackets/paren/braces/angle**.
- Implements inner/around scopes with grapheme‑aware iteration to preserve unicode correctness.

### Command parsing behavior
- Numeric counts are accumulated and capped (`MAX_VIM_COUNT`).
- `.` replay uses recorded change data; `;`/`,` repeat last find; `u` calls undo callback.
- `g` and `gg` are multi‑step transitions; `G` is handled directly.
- `r<BS>` cancels replace to avoid accidental delete.

**Takeaway:** Vim mode is a self‑contained, pure‑function state machine + operator engine. It is deterministic, testable, and avoids side‑effects outside the supplied context.

---

## 2. Keybinding System — Registration & Customization

**Where:** `src/keybindings/`

### Architecture
- **Context provider**: `KeybindingProvider` stores all parsed bindings, active contexts, handler registry, and chord state.
- **Chord interception**: `ChordInterceptor` registers `useInput` *first* to consume multi‑key chord sequences before other handlers (prevents input leakage into prompt).
- **Resolution**: `resolveKeyWithChordState` returns `match`, `unbound`, `none`, `chord_started`, or `chord_cancelled`.
- **Action dispatch**: handlers are registered by action+context. Priority is driven by active contexts + explicit context + Global (deduplicated).

### Chord support
- Chords are sequences of keystrokes like `ctrl+x ctrl+k`.
- Chord timeout: 1s. If not completed, the pending chord is cleared.
- “Longer chord wins”: if a prefix could be part of a longer binding, the resolver starts a chord instead of firing a single key.
- “Null unbind” is supported: setting an action to `null` unbinds a default and suppresses it.

### Customization flow (`~/.claude/keybindings.json`)
- Defaults come from `defaultBindings.ts`; user bindings override defaults (later wins).
- File format: `{ "bindings": [ { context, bindings }, ... ] }`.
- Zod schema is published at `https://www.schemastore.org/claude-code-keybindings.json`.
- Validation catches parse errors, unknown contexts, invalid actions, duplicate JSON keys, and reserved shortcuts.
- **Reserved / non‑rebindable keys:** `ctrl+c`, `ctrl+d`, `ctrl+m` (enter), plus OS/terminal reserved combos.
- **Feature gating:** customization is gated via GrowthBook flag (`tengu_keybinding_customization_release`). External users get defaults only.
- **Hot‑reload:** `chokidar` watcher on `keybindings.json`; changes re‑parse and emit warnings to notifications.

### Display helpers
- React hook `useShortcutDisplay()` and non‑React `getShortcutDisplay()` retrieve the final binding for UI display, with analytics fallback logging if a binding is missing.

**Customization summary:** Users can override bindings per context, add commands, or set entries to `null` to unbind. A validator + reserved list prevents accidental non‑working shortcuts. Chord sequences are first‑class.

---

## 3. CLAUDE.md / Memdir — Memory Directory System

**Where:** `src/memdir/`

> This module implements the persistent memory system used by Claude Code. The entrypoint file is **MEMORY.md** (not CLAUDE.md) stored in a per‑project memory directory.

### Memory directory paths
- Default root: `~/.claude/projects/<sanitized-git-root>/memory/`
- Override options:
  - `CLAUDE_COWORK_MEMORY_PATH_OVERRIDE` (full path; used in Cowork)
  - `autoMemoryDirectory` in **trusted** settings sources (policy/local/user, not project settings)
  - `CLAUDE_CODE_REMOTE_MEMORY_DIR` for remote sessions
- Path normalization rejects dangerous values (relative, root, UNC, null bytes).

### Entrypoint & truncation
- `ENTRYPOINT_NAME = MEMORY.md`
- Hard caps to keep prompts small: **max 200 lines** and **max 25KB**.
- If truncated, a warning line is appended that explains which limit fired.
- Entrypoint is **index only**: one line per memory, with a pointer to a file.

### Prompt construction
- `buildMemoryLines()` builds guidance text + how‑to‑save instructions + access rules.
- `buildMemoryPrompt()` reads MEMORY.md and injects it into the system prompt.
- Extra guidelines can be injected via `CLAUDE_COWORK_MEMORY_EXTRA_GUIDELINES`.
- `buildSearchingPastContextSection()` provides grep commands for memory files + transcript logs if `tengu_coral_fern` gate is enabled.

### Typed memory taxonomy
- **Four types:** `user`, `feedback`, `project`, `reference`.
- Guidance explicitly excludes derivable information (code structure, git history, etc.).
- Separate combined (team + private) and individual‑only prose variants.
- Emphasizes staleness: memory is a snapshot; verify against current repo state.

### Team memory (TEAMMEM)
- Team memory is a **subdirectory** of auto memory: `<auto>/team/`.
- Enabled only when auto‑memory is enabled + GrowthBook gate `tengu_herring_clock`.
- Strong path‑validation: normalizes, resolves symlinks on deepest existing ancestors to prevent traversal.
- Combined prompt includes private + team directories, with scope rules for each memory type.

### Recall & scanning
- `scanMemoryFiles()` reads frontmatter for up to 200 md files (excludes MEMORY.md).
- `findRelevantMemories()` uses a **side‑query** (Sonnet) to select up to 5 relevant memories based on filename/description.
- Recency is surfaced using `memoryAge()` / `memoryFreshnessText()`.

### Special “assistant daily log” mode (KAIROS)
- When `feature('KAIROS') && getKairosActive()`, new memories are append‑only logs by date.
- `MEMORY.md` is treated as a distilled index updated by a nightly process, not by live edits.

**Takeaway:** Memdir is a secure, typed memory system with explicit save/recall rules, size caps, team/private scope, and recall selection via a small LLM side‑query.

---

## 4. Voice Mode — Audio Capture Integration

**Where:** `src/voice/voiceModeEnabled.ts`

- **Kill switch:** GrowthBook gate `tengu_amber_quartz_disabled` disables voice mode globally.
- **Feature flag:** `feature('VOICE_MODE')` must be present for external builds.
- **Auth requirement:** Voice requires Anthropic OAuth tokens; API keys/Bedrock/Vertex/Foundry are not supported.
- `isVoiceModeEnabled()` combines **Auth + GrowthBook** checks for runtime use.

**Takeaway:** Voice mode is strictly gated by feature flags and valid OAuth tokens, preventing the UI from appearing when the backend cannot support voice streams.

---

## 5. Query/Search Engine — Session/Conversation Search Hooks

**Where:** `src/query/`

### Query dependency injection
- `deps.ts` exposes a small set of injectable dependencies: model call, micro‑compact, auto‑compact, uuid.
- Tests can override dependencies without heavy module mocking.

### Query configuration snapshot
- `config.ts` builds a per‑query immutable config: sessionId + runtime gates (streaming tool execution, tool summaries, ant‑user flag, fast mode).
- Feature gates are intentionally not pulled in here (to preserve tree‑shaking).

### Stop hooks and turn‑end processing
- `stopHooks.ts` runs the stop‑hook pipeline, plus:
  - prompt suggestion
  - memory extraction (if EXTRACT_MEMORIES + extract mode)
  - auto‑dream
  - template job classification (if TEMPLATES)
- Handles hook summaries, blocking errors, and user notifications.
- Integrates keybinding display (`getShortcutDisplay`) to tell users how to open transcript on hook errors.

### Token budget management
- `tokenBudget.ts` tracks turn budget and can nudge or stop continuation based on diminishing returns.

**Takeaway:** The query layer focuses on turn lifecycle: feature gates, stop hooks, memory extraction, and safe continuation logic.

---

## 6. Native TypeScript — Pure‑TS Fallbacks for Native Features

**Where:** `src/native-ts/`

### file-index (fuzzy search)
- Pure‑TS port of Rust NAPI `file-index` (nucleo‑style fuzzy search).
- Supports async indexing for responsiveness; results scored with fzf‑style heuristics and a slight penalty for `test` paths.
- Implements top‑level path cache for empty query results.

### color-diff (syntax + word diff)
- Pure‑TS port of `color-diff` native module.
- Uses **highlight.js** for syntax highlighting and `diffArrays` for word diffs.
- Supports ANSI/truecolor modes, per‑theme palettes, and hljs lazy‑loading to avoid heavy startup cost.

### yoga-layout (layout engine)
- Pure‑TS, simplified Yoga flexbox engine compatible with Ink’s `yoga-layout/load` API.
- Implements row/column flex, align/justify, margins/padding/border/gap, wrapping, and measure functions.
- Provides cache optimizations and dirty‑node tracking for performance.

**Takeaway:** `native-ts` replaces native modules with API‑compatible TypeScript implementations to reduce build complexity while keeping behavior close to Rust/C++ originals.

---

## 7. Plugin Types — Built‑in Plugin Interfaces

**Where:** `src/plugins/`

- Built‑in plugin registry defines toggleable plugins that ship with the CLI.
- Plugin IDs are `{name}@builtin` (distinct from marketplace plugins).
- `getBuiltinPlugins()` returns enabled/disabled lists based on user settings and plugin defaults.
- Built‑in plugin skills can be converted to commands (`getBuiltinPluginSkillCommands()`).
- `plugins/bundled/index.ts` is the initialization scaffold (currently no built‑ins registered).

**Takeaway:** This is a lightweight registry for user‑toggleable built‑in features, distinct from bundled skills.

---

## 8. Migration System — Settings/Data Migrations

**Where:** `src/migrations/`

Migrations are small, **idempotent** functions run at startup to preserve user intent while evolving config and model defaults. Highlights:

- **Config → settings migration**:
  - `migrateAutoUpdatesToSettings`: moves `autoUpdates=false` into settings env var.
  - `migrateBypassPermissionsAcceptedToSettings`: moves bypass permission flag into settings.
  - `migrateEnableAllProjectMcpServersToSettings`: moves project MCP approval fields into local settings.
  - `migrateReplBridgeEnabledToRemoteControlAtStartup`: renames a leaked config key.

- **Model alias migrations**:
  - `migrateFennecToOpus`: remap removed `fennec-*` aliases to `opus` or `opus[1m]`.
  - `migrateLegacyOpusToCurrent`: remap explicit old Opus 4.0/4.1 strings to `opus`.
  - `migrateOpusToOpus1m`: migrate eligible Opus users to merged Opus 1M.
  - `migrateSonnet1mToSonnet45`: pin `sonnet[1m]` to 4.5 to preserve intent.
  - `migrateSonnet45ToSonnet46`: upgrade 4.5 pins to `sonnet` alias (4.6).
  - `resetProToOpusDefault`: reset defaults for Pro subscribers (tracked by global config).
  - `resetAutoModeOptInForDefaultOffer`: re‑surface auto‑mode dialog for new default option.

**Takeaway:** Migrations are conservative, scoped to user settings, and designed to run once without breaking older configs.

---

## 9. Output Styles — Output Formatting Options

**Where:** `src/outputStyles/`

- Loads markdown files from `.claude/output-styles/` (project) and `~/.claude/output-styles/` (user).
- Project styles override user styles.
- Frontmatter fields: `name`, `description`, optional `keep-coding-instructions`.
- `force-for-plugin` is ignored for non‑plugin styles (warns).
- Memoized loader with cache clear helpers for plugins.

**Takeaway:** Output styles are user/project‑defined prompts that tune how Claude formats responses, with simple markdown‑based configuration.

---

## 10. Feature Summary Table

| Module | Purpose | Size (files) | Maturity | Notes |
|---|---|---:|---|---|
| keybindings/ | Keybinding registration, chords, contexts, customization | 14 | Mature | Hot‑reload, validation, schema, reserved keys, ant‑only customization gate |
| vim/ | Vim‑style input parsing + operators | 5 | Mature | Typed state machine, text objects, dot‑repeat, unicode‑safe |
| voice/ | Voice mode gating | 1 | Small/stable | Feature flag + OAuth token requirement |
| memdir/ | Persistent memory system (MEMORY.md + typed memories) | 8 | Mature | Secure paths, team memory, prompt guidance, recall selector |
| migrations/ | Config and model migrations | 11 | Mature | Idempotent, conservative config moves + model alias updates |
| plugins/ | Built‑in plugin registry | 2 | Early | Scaffolding for toggleable built‑in plugins |
| query/ | Query lifecycle + stop hooks | 4 | Mature | Stop hooks, memory extraction, token budget, dependency injection |
| native-ts/ | TS ports of native modules | 4 | Mature | file‑index, color‑diff, yoga layout engine |
| outputStyles/ | Custom output style loading | 1 | Stable | Markdown‑driven style prompts, cached loader |
| schemas/ | Hook schemas for settings/plugins | 1 | Stable | Zod schema extraction to break cycles |
| moreright/ | External stub hook | 1 | Stub | No‑op in external builds |
| coordinator/ | Coordinator mode context | 1 | Stable | Worker tool context + scratchpad guidance |

---

## Appendix: Notable Implementation Details

- **Keybinding warnings** are surfaced as UI notifications with `/doctor` guidance.
- **Chord matching** explicitly handles unbinds so prefix keys don’t swallow single‑key actions.
- **Memory recall** uses an LLM to select relevant memory files by filename/description rather than brute‑reading files.
- **Team memory path validation** resolves symlinks to prevent traversal (defense‑in‑depth).
- **Yoga TS port** optimizes caching to keep scroll performance acceptable without native code.
