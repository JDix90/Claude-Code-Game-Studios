# Save/Load Serialization

> **Status**: Complete
> **Author**: User + Agents (systems-designer, gameplay-programmer, creative-director, qa-lead)
> **Last Updated**: 2026-04-30
> **Implements Pillar**: Infrastructure only — no direct pillar. Enables session continuity and settings persistence.
> **CD-GDD-ALIGN**: APPROVED 2026-04-30

## Overview

The Save/Load Serialization system is the persistence infrastructure for Empire Globe. It provides a unified, path-safe read/write layer that other systems use to persist and restore state between sessions. The system itself owns no game state — it is a write/read framework that receives data from other systems and manages file path resolution, format, and versioning.

**MVP scope**: Settings persistence only. Empire Globe's MVP is a hot-seat prototype with short play sessions — there is no match state to save between browser visits, no replay system, and no checkpoint save. The MVP implementation handles lightweight key-value settings (e.g., player display names, future audio preferences) via Godot's `ConfigFile` class, writing to `user://empire_globe.cfg`. On the Web platform, `user://` maps to browser IndexedDB storage — functionally transparent to the game code, but subject to browser storage limits (~5 MB) and cleared on private browsing or storage wipe.

**Deferred scope**:
- **Tier 1.5**: Audio settings (master/SFX/music volume) when Audio Feedback (#23) ships
- **Alpha**: Full settings suite when Settings System (#24) ships
- **Post-MVP (TBD)**: Match state save/resume, replay recording — not in scope until a design requirement exists

**Design invariant**: All file paths use `user://` exclusively. The `res://` prefix is read-only in exported builds and is never used for save data. Every system that writes persistent data does so through this GDD's defined keys and paths — no system writes to `user://` independently.

The GDD is the single source of truth for what is persisted at each tier: which keys are written, in which file, at which version, and with what migration strategy when the schema changes.

## Player Fantasy

*Type: Indirect — players experience the effects, not the system*

Before a player can commit to the long game, they need to trust that the game itself is committed. Persisted settings are the smallest, earliest signal that this software respects the player's time and intentions. It's a handshake — quiet, unglamorous, expected. When it works, no one notices. When it fails, the player learns not to trust the game with anything bigger.

The patient architect (Pillar 3: Patience Is Rewarded) asks something of the player: invest, plan, and return. That investment only makes sense if the game can hold its side of the contract — remembering who you are across sessions, without ever asking you to think about how it does so.

The design test for this system: **when a player closes the browser, reopens Empire Globe a week later, and finds their preferences exactly as they left them — without ever consciously thinking about save files — the system has succeeded.** The moment a player has to ask "wait, did I have to set that again?" is the moment this system has broken the trust that the long game requires.

This system has no fantasy of its own. It exists to protect the fantasy that does: that Empire Globe is a game worth returning to.

*Pillars served*: Pillar 3 (Patience Is Rewarded — patient play requires a foundation of trust between player and software).

## Detailed Design

### Core Rules

#### C.1 — MVP Settings Schema

**Rule C.1.1 — MVP persists exactly four keys.** The MVP `empire_globe.cfg` file contains one `[meta]` section and one `[players]` section with four keys. No other sections or keys are written at MVP tier.

```
[meta]
schema_version = 1

[players]
p1_display_name = "Player 1"
p2_display_name = "Player 2"
p1_last_faction_id = ""
p2_last_faction_id = ""
```

**Rule C.1.2 — Display names.** `players/p1_display_name` and `players/p2_display_name` store the player-entered name strings from the Match Setup screen. Type: `String`. Valid range: 1–24 characters (UTF-8, printable). If the stored value is empty after whitespace trimming, the system returns the default ("Player 1" / "Player 2") rather than the raw empty string. The 24-character ceiling matches the UI display field maximum.

**Rule C.1.3 — Last-used faction IDs.** `players/p1_last_faction_id` and `players/p2_last_faction_id` store the `id` string of the most recently selected faction for each player slot (as defined in Faction Data GDD #2). Type: `String`. Default when absent: `""` (no preference). Callers treat `""` as "no preference" and fall back to game default. The system does NOT validate faction IDs at write time. At load time, if the stored value is not a recognized faction ID and is not `""`, one warning is logged and `""` is returned.

**Rule C.1.4 — Reserved keys (deferred, not written at MVP).** These section/key names are reserved and must not be used for any other purpose:

| Reserved key | Deferred to | Reason |
|---|---|---|
| `audio/master_volume` | Tier 1.5 | Audio system ships Tier 1.5 |
| `audio/sfx_volume` | Tier 1.5 | Audio system ships Tier 1.5 |
| `audio/music_volume` | Tier 1.5 | Audio system ships Tier 1.5 |
| `display/fullscreen` | Alpha | Settings screen ships Alpha |

**Rule C.1.5 — No match state in the config file.** Turn number, unit positions, Gold balances, and any mid-match state are never written to `empire_globe.cfg` at any tier. If a future tier requires match saves, they use a separate file (path TBD — not this GDD's scope).

---

#### C.2 — Save Trigger Rules

**Rule C.2.1 — Write on change, immediately.** Any call to `set_setting(key, value)` writes to `user://empire_globe.cfg` synchronously before the function returns. No deferred or batched writes.

> **Web platform rationale**: `NOTIFICATION_WM_CLOSE_REQUEST` is not reliably fired on tab-close in Web export. Save-on-close is not a reliable architecture for Web. Write-on-change eliminates the exposure window entirely. For the MVP settings schema (~200 bytes total), the performance cost is negligible.

**Rule C.2.2 — No dirty-flag optimization at MVP.** The MVP implementation does not compare incoming values before writing. If `set_setting()` is called with the same value already stored, the write still happens. A dirty-flag optimization may be added post-MVP if profiling shows repeated writes are measurable.

**Rule C.2.3 — No explicit "Save" button is exposed to players.** Settings are saved automatically. No UI save affordance is needed or allowed at MVP.

**Rule C.2.4 — `flush()` exists but is a defensive primitive.** The `flush()` method (see C.6) forces a write of the current in-memory state. At MVP its body calls `ConfigFile.save()` unconditionally. It exists for future callers that need an "ensure persisted" guarantee without changing MVP behavior.

---

#### C.3 — Load Sequence

**Rule C.3.1 — Load occurs once, at application start, before any scene is presented.** The `SaveLoadManager` autoload calls `_load_from_disk()` in its `_ready()` function. Since Godot processes autoloads before the main scene, settings are available before any UI or game scene runs.

**Rule C.3.2 — Load is attempted exactly once per session.** A second `_load_from_disk()` call is a no-op — the already-loaded in-memory state is retained and an error is logged. Re-loading mid-session is prohibited.

**Rule C.3.3 — Startup sequence:**

1. Godot engine initializes.
2. `SaveLoadManager` autoload initializes first among game autoloads.
3. `SaveLoadManager._ready()` calls `_load_from_disk()`.
4. `ConfigFile.load("user://empire_globe.cfg")` is called. Result handled per C.5.
5. In-memory store populated (from disk or from defaults). Migration handler called if version differs.
6. `settings_loaded` signal emitted.
7. All other autoloads and main scene initialize. Any system that queries settings may now do so safely.

**Rule C.3.4 — On-demand lazy loading is prohibited.** The system never defers loading to the first `get_setting()` call. Load-at-startup is absolute.

---

#### C.4 — Schema Versioning

**Rule C.4.1 — Every config file contains `[meta] schema_version`.** Written as the first section on every save. MVP ships at version 1. Never absent in a file written by this system.

**Rule C.4.2 — Version increment policy:**

| Change type | Version bump? |
|---|---|
| Add new key with sensible default | No |
| Rename existing key | Yes |
| Remove existing key | Yes |
| Change value type (e.g. String → int) | Yes |
| Expand valid value domain | No |
| Restrict valid value domain | Yes |

**Rule C.4.3 — At MVP, the migration handler contains no migration logic:**

```gdscript
func _migrate(stored_version: int, current_version: int) -> void:
    if stored_version == current_version:
        return
    # v0 → v1: no keys existed in v0. No migration needed.
    push_warning("SaveLoadManager: no migration path from v%d to v%d — applying defaults." % [stored_version, current_version])
```

Future migrations add `if/elif` blocks before incrementing the schema version.

**Rule C.4.4 — When no migration path exists, all defaults are applied.** Partial file content is not used. The warning log (C.4.3) makes the event visible.

**Rule C.4.5 — `schema_version` is never exposed via `get_setting()`.** Internal implementation key only. Callers who attempt to query it receive an error log and their passed default.

---

#### C.5 — Error Handling Contract

| Condition | Action | Log Level |
|---|---|---|
| File not found (first launch or private browsing) | Apply all defaults. No write yet. Emit `settings_loaded`. | INFO — "no config file found, using defaults" |
| File parse error (corrupt or truncated) | Apply all defaults. File preserved (not deleted). Overwritten on next `set_setting()`. | ERROR — "config file corrupt (error %d) — using defaults. File preserved." |
| Write fails (quota, I/O error) | In-memory state retained (current session unaffected). No retry. | ERROR — "write failed (error %d) — settings NOT persisted." |
| Key missing from loaded file | Return `default_value`. Expected; not an error. | DEBUG (gated off in production) |
| `get_setting()` called before `settings_loaded` | Return `default_value`. | ERROR — "called before settings_loaded" |
| Invalid key format (no `/`, unknown section) | Reject write. No disk write, no in-memory update. | ERROR — "invalid key rejected" |

> **Web/private-browsing note**: A missing file on Web is indistinguishable from a private-browsing session (IndexedDB blocked in some browsers). The system must not surface an error to the player in either case — silent default fallback is the correct behavior. Reserve error UI for corrupt-file detection only.

---

#### C.6 — Interface Contract

```gdscript
## Returns the stored value for [param key] (format: "section/key").
## If not found, [param default_value] is returned. Never raises an error.
func get_setting(key: String, default_value: Variant) -> Variant

## Stores [param value] for [param key] and immediately writes to disk.
## Write failures are logged, not raised. No return value by design.
func set_setting(key: String, value: Variant) -> void

## Forces a write of current in-memory state. Returns true if write succeeded.
func flush() -> bool

## Returns true if settings have been loaded (or defaults applied).
func is_ready() -> bool

## Emitted once in _ready(), after load completes (success or default fallback).
signal settings_loaded
```

Key format is `"section/key"` string (e.g., `"players/p1_display_name"`). The system splits on the first `/`. Unknown sections are rejected (see C.5). The autoload name is exactly `SaveLoadManager`.

---

### States and Transitions

The Save/Load system has two internal states, managed by `SaveLoadManager`:

| State | Entry Condition | Behavior |
|---|---|---|
| `UNINITIALIZED` | Before `_ready()` completes | `get_setting()` returns defaults + ERROR log; `set_setting()` is a no-op |
| `READY` | After `settings_loaded` emitted | Normal operation; all methods functional |

There is no `UNINITIALIZED → READY` failure path — the system always reaches `READY` (via disk data or via defaults). A load failure never leaves the system stuck in `UNINITIALIZED`.

---

### Interactions with Other Systems

| System | What Save/Load Provides | What They Provide | Interface Owner |
|---|---|---|---|
| **Match Setup UI** (part of UI Shell #21) | `get_setting("players/p1_display_name", "Player 1")` at screen open; `set_setting(...)` on player name/faction commit | Player name input, faction picker UI | Save/Load defines the keys; UI Shell reads/writes them |
| **Settings System (#24)** | Full `get_setting()` / `set_setting()` API; schema versioning; migration handler | Settings screen UI, full settings key spec | Alpha-tier; Settings System will expand the schema; this GDD owns the framework |
| **Audio Feedback (#23)** | `get_setting("audio/master_volume", 1.0)` etc. at Tier 1.5 | Audio mixer values to persist | Tier 1.5; keys are reserved (C.1.4) |
| **All other MVP systems** | Nothing directly — no other MVP system reads or writes settings | — | Not applicable at MVP |

## Formulas

This system performs no arithmetic calculations. It is a key-value read/write layer — values are stored and retrieved unchanged. There are no formulas to define.

### Constants

**DISPLAY_NAME_MAX_CHARS**

| Symbol | Type | Value | Unit | Description |
|---|---|---|---|---|
| `DISPLAY_NAME_MAX_CHARS` | int | 24 | characters | Maximum character length for a player display name. Values stored beyond this length are truncated before write. The Match Setup UI enforces this ceiling at input; the Save/Load layer enforces it again as a safety constraint at write time. |

- **Scope**: Internal to `SaveLoadManager`. The Match Setup UI reads this constant from the system (or has it hardcoded as a matching value — implementation boundary TBD in ADR).
- **Safe tuning range**: 8–64 characters. Below 8 truncates common first names; above 64 risks UI overflow in the Turn Indicator HUD.

---

**SCHEMA_VERSION_CURRENT**

| Symbol | Type | Value | Unit | Description |
|---|---|---|---|---|
| `SCHEMA_VERSION_CURRENT` | int | 1 | version number | Current schema version written to `[meta] schema_version`. Increment when a breaking schema change is made (per C.4.2). |

- **Scope**: Internal to `SaveLoadManager`. Not exposed via the public interface.

## Edge Cases

### Value Edge Cases (E-1 through E-7)

- **E-1 — If `display_name` is an empty string (`""`) or whitespace-only (e.g., `"   "`) via direct API call:** The UI enforces a 1-character minimum, but `set_setting()` can be called directly. After trimming, if the name is empty, the write is rejected with an ERROR log and no disk write occurs. The in-memory value is not updated. Do not silently substitute the default — reject and require the caller to provide a valid value.

- **E-2 — If `display_name` is exactly 24 characters:** Written verbatim with no truncation. This is the valid upper boundary. The truncation guard uses `> 24` (length 24 passes; length 25 is truncated). Implementation must confirm `>` semantics, not `>=`.

- **E-3 — If `display_name` is exactly 25 characters:** Truncated to 24 characters before writing. The 25th character is silently discarded. No return value indicates truncation — the caller has no detection path for this.

- **E-4 — If `display_name` contains emoji or multi-byte Unicode (e.g., `"Player🌍"):** GDScript `String.length()` counts Unicode codepoints. A single emoji is 1 codepoint and passes the 24-char check. `ConfigFile` stores UTF-8 correctly — the file is valid. Any downstream system that measures the name in bytes will see a larger value; this is a caller concern, not a `SaveLoadManager` concern. The truncation guard must use codepoint counting (`String.length()`), not byte counting.

- **E-5 — If `last_faction_id` is `""` (empty string):** This is the defined default and a valid stored value. There is no distinction between "never set" and "explicitly reset to none." Callers that use `""` to detect "no faction chosen" correctly handle both cases — intended behavior.

- **E-6 — If `last_faction_id` is a faction ID string that no longer exists in Faction Data (#2):** The value is stored and returned verbatim. No cross-validation occurs. The caller receives a stale string and is responsible for detecting that the ID is unknown. `SaveLoadManager` does not import faction data — this is intentional.

- **E-7 — If `null` is passed as `default_value` to `get_setting()`:** `ConfigFile` accepts `null` as a default and returns `null` when the key is missing. `null` defaults are permitted by the interface contract, but callers must handle a possible `null` return. This is a caller responsibility, not a system guard.

---

### File System / Web Edge Cases (E-8 through E-12)

- **E-8 — If `user://empire_globe.cfg` exists but is zero bytes:** `ConfigFile.load()` returns `OK` (Godot parses an empty file as an empty config). All keys fall through to defaults. The system behaves identically to a first-run state. No error is logged. This is correct behavior.

- **E-9 — If `user://empire_globe.cfg` is a directory instead of a file:** `ConfigFile.load()` returns an error code. Defaults are applied and an ERROR is logged. The subsequent `set_setting()` write also fails (cannot create a file at a path occupied by a directory). The system is permanently unable to persist settings in the current session — only the log indicates this. No user-facing error is surfaced. This is a known irrecoverable state requiring manual filesystem intervention.

- **E-10 — If IndexedDB quota is hit on Web during `set_setting()` write:** `ConfigFile.save()` returns a non-OK error code. In-memory state holds the updated value (current session behaves correctly). On page reload, the old (pre-quota) file is loaded and the update is silently lost. For a settings-only schema (~200 bytes), quota exhaustion should be impossible in practice — flag for verification in a web export smoke test. The ERROR log (C.5, write-fail row) is the only notification.

- **E-11 — If two browser tabs run the game simultaneously (same IndexedDB origin):** Both tabs load from the same file at startup. Writes from Tab A do not propagate to Tab B's in-memory config. Tab B's next write overwrites Tab A's changes. Last writer wins; no merge or conflict detection. This is a known, accepted limitation of the single-file approach on Web. Not an error condition — documented limitation only.

- **E-12 — If IndexedDB is blocked in private/incognito browsing mode:** `ConfigFile.load()` returns `ERR_FILE_NOT_FOUND` or similar. Silent default fallback applies. No error is surfaced to the player. `set_setting()` write attempts also fail silently (logged only). The session functions normally; settings simply do not persist across page loads. This is correct and documented behavior.

---

### Timing / Ordering Edge Cases (E-13 through E-14)

- **E-13 — If a system queries `get_setting()` before `settings_loaded` is emitted:** Returns the default value and logs an ERROR. Root cause: another autoload ordered before `SaveLoadManager` in Godot's autoload list queries settings in its own `_ready()`. Resolution: `SaveLoadManager` must be the first autoload in the project's autoload list. This ordering requirement is an implementation constraint, not an edge case to "handle" — it must be enforced by autoload configuration.

- **E-14 — If two callers call `set_setting()` for the same key in the same frame:** Both calls execute synchronously; the second write is canonical. Two `ConfigFile.save()` calls hit IndexedDB in the same frame — redundant but not corrupting. No optimization required at MVP scale.

---

### Schema Versioning Edge Cases (E-15 through E-18)

- **E-15 — If the file contains `schema_version = 0` (pre-versioned file from before Tier 1 implementation):** The migration handler receives `(stored_version=0, current_version=1)`. No v0→v1 logic exists. Handler logs a warning and applies defaults. Correct behavior — a pre-versioned file has no known key schema to migrate from.

- **E-16 — If `schema_version` is stored as String `"1"` rather than int `1` (hand-edited file):** A strict int comparison fails. Resolution: the load path coerces the value with `int()` before comparison. If coercion fails or the value is non-numeric, treat as version 0 and apply defaults.

- **E-17 — If `schema_version` is greater than `SCHEMA_VERSION_CURRENT` (file written by a future game version):** Treat as a "future file" condition — apply defaults, log WARNING ("file version %d newer than current game v%d — using defaults"). Do not log ERROR (the file may be valid; it is simply unreadable by this version of the game).

- **E-18 — If the `[meta]` section is entirely absent from the file:** `get_value("meta", "schema_version", -1)` returns `-1`. The migration handler receives sentinel value `-1`, which falls into the "no migration path" branch and applies defaults with a warning. Treated as version 0.

---

### API Misuse Edge Cases (E-19 through E-21)

- **E-19 — If a caller passes a key with no `/` separator (e.g., `"display_name"`):** `set_setting()` validates that the key contains at least one `/`. If not found, log ERROR and reject the write. `get_setting()` logs ERROR and returns `default_value`. Do not silently write to section `""`.

- **E-20 — If a caller passes a key with multiple `/` separators (e.g., `"players/p1/display_name"`):** Split on the FIRST `/` only (GDScript: `key.split("/", false, 1)` or equivalent). Result: section = `"players"`, key = `"p1/display_name"`. The key `"p1/display_name"` is then rejected as not matching any known key in the section (C.5.6 — unknown key). Predictable, non-corrupt behavior.

- **E-21 — If a caller passes the key `"/"` exactly (empty section and empty key after split):** After split: section = `""`, key = `""`. Both are empty strings. The section whitelist check (C.5.6) rejects section `""`. Write is rejected with an ERROR log. No write to disk, no in-memory update.

## Dependencies

### Upstream Dependencies

The Save/Load Serialization system has **no upstream gameplay dependencies**. It is the first link in the persistence chain — a pure Foundation system.

**Hard engine dependencies (Godot 4.6):**

| Dependency | Type | Why |
|---|---|---|
| Godot `ConfigFile` | Hard — engine API | The serialization mechanism for `user://empire_globe.cfg`. Wraps IndexedDB on Web export. Preferred over raw `FileAccess` to avoid the `store_*` return-value handling changes introduced in Godot 4.4. |
| `user://` path prefix | Hard — platform abstraction | Maps to filesystem on desktop; maps to IndexedDB on Web export. Must never be replaced with `res://` (read-only in exports). |
| Godot Autoload system | Hard — engine mechanism | `SaveLoadManager` loads as an autoload singleton to guarantee settings are available before any scene tree node initializes. Must be declared first in the project's autoload list. |

---

### Downstream Dependents

| Dependent System | Dependency Type | What They Take From This GDD |
|---|---|---|
| **Match Setup UI** (part of UI Shell #21) | Hard — MVP | `get_setting("players/p1_display_name", "Player 1")` at screen open; `set_setting(...)` on player name/faction commit. Key names and schema from C.1. |
| **Settings System (#24)** | Hard — Alpha | Full `get_setting()` / `set_setting()` API; schema versioning and migration framework; `empire_globe.cfg` file path ownership. Settings System expands the key schema; it does not own the file or the framework. |
| **Audio Feedback (#23)** | Soft — Tier 1.5 | Audio volume keys (`audio/master_volume`, etc.) reserved in C.1.4. Dependency activates when Audio Feedback ships. |

**Bidirectionality compliance**: UI Shell (#21), Settings System (#24), and Audio Feedback (#23) must reference Save/Load Serialization in their own Dependencies sections when authored.

---

### External Dependencies

| Dependency | Why |
|---|---|
| **Browser IndexedDB (Web export)** | `user://` maps to IndexedDB on Web. Size limits (~5 MB per origin on most browsers), private-browsing restrictions (IndexedDB blocked in some browsers), and two-tab last-writer-wins behavior (E-11) are browser-imposed constraints outside Godot's control. |
| **GdUnit4 (test framework)** | Testing `SaveLoadManager` requires controlling the file path during tests (use a temp file instead of `user://empire_globe.cfg`). GdUnit4 test lifecycle must support file-path injection or a mock file layer. If path injection is not available, acceptance criteria tests must use a dedicated test-only config path constant. |

## Tuning Knobs

### TK-1 — DISPLAY_NAME_MAX_CHARS (Display Name Length Ceiling)

| Knob | Current Value | Safe Range | Unit |
|---|---|---|---|
| `DISPLAY_NAME_MAX_CHARS` | 24 | 8 – 64 | characters (Unicode codepoints) |

**What it controls:** The maximum length of a player display name that can be stored. Values exceeding this are silently truncated at write time.

**Effect of increasing (toward 64):** Longer names are persisted. Risk: overflow in HUD turn indicator and other name-display surfaces. Any UI that renders player names must be validated against the new ceiling before increasing.

**Effect of decreasing (toward 8):** Only shorter names are accepted. Common given names (e.g., "Alexander", 9 chars) would be truncated at lower values. Values below 8 are likely to frustrate players with longer names.

**Tuning guidance:** 24 was chosen to fit display name contexts in the Turn Indicator / HUD. Changing this value requires a UI audit of every surface that renders player names. The value in `SaveLoadManager` must match any UI input-field character limit that enforces it.

---

### TK-2 — SCHEMA_VERSION_CURRENT (Schema Migration Marker)

| Knob | Current Value | Safe Range | Unit |
|---|---|---|---|
| `SCHEMA_VERSION_CURRENT` | 1 | N/A (monotonically increasing) | version number |

**What it controls:** The schema version stamped into every written config file. This is a migration marker, not a design-balance knob — it must be incremented exactly when a breaking schema change is made (per C.4.2).

**Tuning guidance:** Do not increment this value without implementing the corresponding migration handler branch in `_migrate()`. Do not skip version numbers. Incrementing without a migration handler is a breaking change with no recovery path.

## Visual/Audio Requirements

The Save/Load Serialization system is a pure data infrastructure layer. It has no visual output, no audio events, and no onscreen affordances.

- **No sprites, textures, or animations** — `SaveLoadManager` has no visible presence in the scene tree.
- **No audio cues** — settings persistence is silent. No "save success" chime or "load complete" tone. Silent persistence is the design intent; audible feedback would draw attention to infrastructure that should be invisible.
- **Error states are never surfaced visually** — write failures are logged to the Godot console only. No error toast, no alert dialog. The system's error contract is with the developer, not the player.

*If Tier 1.5 or later requires a "settings saved" confirmation UI, that surface is owned by the Settings System GDD (#24), not this GDD.*

## UI Requirements

The Save/Load Serialization system owns no UI elements. It is queried by and written to by UI systems — it does not drive them.

**What UI Shell (#21) / Match Setup UI must provide to this system:**
- A caller that invokes `get_setting("players/p1_display_name", "Player 1")` when the name input field is first populated
- A caller that invokes `set_setting("players/p1_display_name", value)` when the player commits a display name
- A caller that invokes `get_setting("players/p1_last_faction_id", "")` to pre-select the previously used faction
- A caller that invokes `set_setting("players/p1_last_faction_id", faction_id)` when a faction is confirmed

**What this system does NOT own:**
- The name input field (owned by Match Setup UI)
- The faction picker (owned by Match Setup UI)
- Any "saved" indicator or feedback label
- Any error display — failures are logged, not shown to players

*Tier 1.5 keybinding remapping UI and Alpha settings screen UI are entirely owned by Settings System (#24). This GDD's UI surface at MVP is zero.*

## Acceptance Criteria

### AC-LOAD — Startup Load Sequence

| ID | Criterion | Severity |
|----|-----------|----------|
| H-1 | On first launch, `SaveLoadManager._ready()` calls `load_settings()`; after `_ready()` completes, `is_ready()` returns `true` and `settings_loaded` has been emitted exactly once | S1 |
| H-2 | `settings_loaded` fires exactly once per session even if `load_settings()` is called multiple times (idempotent guard) | S1 |
| H-3 | `is_ready()` returns `false` before `_ready()` completes and `true` after | S1 |
| H-4 | `get_setting()` called before `is_ready()` is `true` → returns supplied default and logs WARNING; no lazy load; no crash | S1 |

### AC-READ — get_setting() Behavior

| ID | Criterion | Severity |
|----|-----------|----------|
| H-5 | `get_setting("players/p1_display_name", "Player 1")` with key absent → returns `"Player 1"` | S1 |
| H-6 | `get_setting("players/p1_display_name", "Player 1")` with key present → returns stored value | S1 |
| H-7 | `get_setting("players/p1_last_faction_id", "")` → empty string `""` is a valid stored and returned value | S1 |
| H-8 | `get_setting("players/p1_last_faction_id", "")` with a stale faction ID stored → returns stored verbatim; no warning at read time (validation is caller's responsibility) | S2 |
| H-9 | `get_setting("[meta]/schema_version", -1)` → rejected with assertion error; schema_version is not accessible via public API | S1 |
| H-10 | `get_setting("noslash", "")` → rejected with assertion error (no section separator present) | S1 |
| H-11 | `get_setting("a/b/c", "")` → rejected with assertion error (multiple slashes not allowed) | S1 |
| H-12 | `get_setting("/", "")` → rejected with assertion error | S1 |
| H-13 | `get_setting()` called before `is_ready()` → returns supplied default; logs WARNING; no crash | S1 |

### AC-WRITE — set_setting() Behavior

| ID | Criterion | Severity |
|----|-----------|----------|
| H-14 | `set_setting("players/p1_display_name", "Alice")` → file written synchronously before `set_setting()` returns | S1 |
| H-15 | `set_setting()` called twice in the same frame with different values → file written twice; no dirty-flag batching | S1 |
| H-16 | `schema_version = 1` written to `[meta]` section on every write; verifiable via `ConfigFile.get_value("[meta]", "schema_version")` on the written file | S1 |
| H-17 | `flush()` returns `true` on success, `false` on failure; never raises | S1 |
| H-18 | `set_setting("players/p1_display_name", "")` → rejected; empty string not valid for display_name; ERROR logged; no disk write | S1 |
| H-19 | `set_setting("players/p1_display_name", "   ")` → rejected; whitespace-only string not valid for display_name | S2 |
| H-20 | `set_setting("players/p1_display_name", "A".repeat(24))` → accepted; 24 chars is at ceiling | S1 |
| H-21 | `set_setting("players/p1_display_name", "A".repeat(25))` → truncated to 24 chars; no error raised; truncated value is written | S1 |
| H-22 | Emoji handling: `String.length()` counts Unicode codepoints; a single-codepoint emoji counts as 1 toward the 24-char ceiling; a 2-codepoint emoji sequence counts as 2 | S2 |
| H-23 | `set_setting("players/p1_last_faction_id", "")` → accepted; empty string is valid faction sentinel | S1 |
| H-24 | `set_setting("players/p1_last_faction_id", "stale_faction_xyz")` → stored verbatim; no validation at write time | S2 |

### AC-SCHEMA — Schema Version Handling

| ID | Criterion | Severity |
|----|-----------|----------|
| H-25 | A freshly written file contains a `[meta]` section with `schema_version = 1` | S1 |
| H-26 | File with `schema_version = 0` → migration applies defaults for all 4 keys and logs `WARNING` | S1 |
| H-27 | File with `schema_version` stored as `String "1"` → coerced to `int 1`; no migration triggered; normal load proceeds | S2 |
| H-28 | File with `schema_version = "corrupt"` (non-numeric, coercion fails) → migration failure logged; defaults applied | S2 |
| H-29 | File with `schema_version = 99` (future, > `SCHEMA_VERSION_CURRENT`) → logs `WARNING`; does not log `ERROR`; loads what it can from known keys | S2 |
| H-30 | File with missing `[meta]` section entirely → `get_value("meta", "schema_version", -1)` returns sentinel `-1` → migration applies defaults with `WARNING` | S1 |

### AC-ERROR — Error Handling

| ID | Criterion | Severity |
|----|-----------|----------|
| H-31 | First launch (no file on disk) → all 4 keys return their defaults; no error logged; `settings_loaded` fires | S1 |
| H-32 | Corrupt file (not valid ConfigFile syntax) → original file preserved (not deleted or overwritten until next `set_setting()`); defaults applied; `settings_loaded` fires | S1 |
| H-33 | Write failure (disk full / quota exceeded simulation) → error logged; no crash; subsequent `get_setting()` returns last-good in-memory values | S2 |
| H-34 | `user://empire_globe.cfg` path exists as a directory instead of a file → permanent failure; logs `ERROR`; `is_ready()` returns `false` *(HIGH RISK — exact platform behavior may vary across export targets)* | S1 |
| H-35 | Zero-byte file → treated as corrupt (falls through to H-32 handling path); no error beyond INFO | S2 |

### AC-VAL — Validation and Constants

| ID | Criterion | Severity |
|----|-----------|----------|
| H-36 | `set_setting()` with an unknown key (not in the 4 MVP keys) → rejected with assertion error; no disk write | S1 |
| H-37 | `set_setting()` with `null` as the value → no crash; error logged | S2 |
| H-38 | `DISPLAY_NAME_MAX_CHARS` and `SCHEMA_VERSION_CURRENT` are accessible as class constants in GdUnit4 tests without instantiating a live scene or any scene tree dependency | S1 |
| H-39 | GdUnit4 tests inject a custom file path (not `user://empire_globe.cfg`) via constructor parameter or dedicated setter; live user data is never touched during test runs | S1 |

### AC-WEB — Web Platform

| ID | Criterion | Severity |
|----|-----------|----------|
| H-40 | Web export: settings written in Session A survive a full page reload; Session B reads Session A's values correctly from IndexedDB | S1 |
| H-41 | Two browser tabs open simultaneously: whichever tab writes last wins; no crash in either tab *(ADVISORY — IndexedDB concurrency behavior; not a blocking failure if tabs diverge)* | ADVISORY |
| H-42 | Private browsing / IndexedDB blocked / storage quota exceeded → write silently fails; error logged; no crash; player is not shown an error message | S2 |
| H-43 | Total ConfigFile size with all 4 MVP keys fully populated remains under 1 KB | S2 |

### Deferred Criteria

| ID | Deferred To | Description |
|----|-------------|-------------|
| DEF-1 | Tier 1.5 | Audio volume keys (`audio/master_volume`, `audio/sfx_volume`, `audio/music_volume`) reserved in schema but acceptance criteria not active until Audio Feedback (#23) ships |
| DEF-2 | Alpha | Unknown-key rejection hardened beyond assertion to runtime guard for release builds (currently assertion-only) |
| DEF-3 | Alpha | Expand to full settings surface (keybindings, graphics quality, language selection) when Settings System (#24) ships |
| DEF-4 | Post-MVP | Breaking schema change migration test (`schema_version = 2` with field rename) |
| DEF-5 | Post-MVP | Match state persistence is explicitly absent from `empire_globe.cfg`; dedicated match-state GDD owns that contract |
| DEF-6 | Tier 1.5 | Reserved-key list (`[meta]/schema_version` block, `audio/*` block) hardened beyond assertion to runtime guard for release builds |

## Open Questions

The following questions are resolved at the **architecture decision** level before implementation begins. Each becomes an ADR in `docs/architecture/`.

**ADR candidate 1 — SaveLoadManager Autoload Order**
Godot processes autoloads in the declared order. This GDD requires `SaveLoadManager` to be the **first** project autoload so that `settings_loaded` fires before any game scene or other autoload queries settings. Implication: if the Session Manager (from Game Session Lifecycle GDD #1) also requires early initialization, there is a priority conflict. Resolve: define a formal autoload initialization order for all project autoloads, with `SaveLoadManager` at position 1 and rationale documented.

**ADR candidate 2 — File Path Injection Strategy for Testing**
GdUnit4 tests must not read or write to `user://empire_globe.cfg`. Two patterns are viable: (a) constructor parameter injection (`SaveLoadManager.new("user://test.cfg")`), or (b) a `set_save_path(path: String)` method callable before `_ready()`. Decision affects whether `SaveLoadManager` is instantiated directly in tests or accessed via its autoload singleton. Resolve before writing the first GdUnit4 test for this system.

**ADR candidate 3 — DISPLAY_NAME_MAX_CHARS Ownership**
C.1.2 states the 24-character ceiling is defined in `SaveLoadManager` as a class constant (`DISPLAY_NAME_MAX_CHARS`). The Match Setup UI input field must enforce the same limit. Two options: (a) UI reads `SaveLoadManager.DISPLAY_NAME_MAX_CHARS` directly (creates a dependency on the autoload from UI code), or (b) the constant is duplicated in a shared constants file (risks drift). Resolve: pick one approach and document in the Match Setup UI ADR or a shared-constants ADR.

**ADR candidate 4 — ConfigFile vs. Custom Serializer (Post-MVP Gate)**
At MVP, `ConfigFile` is appropriate: small schema, human-readable, well-supported in Godot. If match state persistence is added post-MVP (large or binary data, complex object graphs), a custom binary or JSON serializer may be warranted. The gating condition: if a future GDD requires saving more than ~10 keys, or any non-primitive types (Array, Dictionary, Resource), revisit this decision before extending this system.
