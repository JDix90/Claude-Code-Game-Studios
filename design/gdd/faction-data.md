# Faction Data System

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-04-28
> **Author**: game-designer (orchestrator) + specialist agents
> **Last Updated**: 2026-04-28
> **Implements Pillar**: Pillar 4 (Legible Complexity) — 6 memorizable factions with unambiguous visual identity; supports Pillar 5 (Ownership Feels Real)

## Overview

The Faction Data System is a read-only Foundation layer that defines all six player factions and the neutral-garrison identity. It is the single authoritative source for every piece of static, session-invariant faction information: string IDs, display names, the secured and contested color hex values, colorblind pattern overlay indices, sigil asset references, and token brushstroke directions. This data is loaded once at match start and remains immutable for the lifetime of the session — it does not change when territories are claimed, when factions are eliminated, or when a match ends. The system exposes a small typed query API (get faction by ID; get all faction IDs) consumed by nine or more downstream systems, including Territory State (#8), Globe View Rendering (#18), and UI Shell (#21). Centralizing faction identity here prevents the alternative: nine or more systems independently maintaining their own copies of faction color values, where any single mismatch produces a visual inconsistency that is hard to trace.

The schema is **forward-compatible with future scope expansions**: faction IDs are stable string identifiers that will not change when additional factions, localization strings, or audio themes are added in later tiers. The six player factions (`vermilion`, `cobalt`, `viridian`, `ochre_gold`, `burgundy`, `slate`) and the non-player neutral identity (`neutral`) are a **closed set for MVP and Tier 1.5** — new factions cannot be added without a schema version bump and an art bible revision. All color values, sigil references, and pattern indices in this system are locked to the Art Bible (§4–5) and must not be authored differently here. This GDD defines the data contract; the Art Bible owns the design rationale for each value.

## Player Fantasy

Every faction in Empire Globe was painted by a different hand — vermilion presses harder into the surface, viridian sweeps in nested arcs, ochre is laid down in patient stippled circles. The player chooses one of those hands and, for the duration of the campaign, the world is marked in their stroke. Holding a territory is not a database flag; it is a coat of pigment, and a coat of pigment can be scraped, faded, or covered by another.

The fantasy is **indirect** — the player never opens a faction data screen or configures a color. What they feel is the trace: the satisfaction of a cartographer watching their own ink dry across another province, the ache when that pigment drains toward grey-brown and the world shows what is being lost. When a rival's notched-diamond sigil appears on a border territory, the player reads it the way they might recognize a rival's handwriting on a document — and feels the same territorial instinct. When the player's pigment finally crosses the threshold, the feeling is not "I won" — it is "I made this." The faction's identity is the proof that a human, not a system, did the conquering.

This system is the invisible hand behind that proof. It holds the pigments steady so every territory, every token, every UI moment shows the same unambiguous mark — the mark of whoever earned it.

## Detailed Design

### Core Rules

**Entity Inventory.** Faction Data owns one entity type — `FactionData` — plus the `BrushstrokeDirection` enumeration. A closed roster of **7 entries** is loaded at match start: 6 player factions + 1 neutral identity.

#### FactionData Entity

| Field | Type | Valid Values | Required | Authored / Derived | Description |
|---|---|---|---|---|---|
| `id` | `String` | snake_case, 1–32 chars | Yes | Authored | **Stable string identifier.** Never reused. Anchor for all cross-system references. Matches Art Bible §4 exactly: `"vermilion"`, `"cobalt"`, `"viridian"`, `"ochre_gold"`, `"burgundy"`, `"slate"`, `"neutral"`. |
| `name` | `String` | 1–64 UTF-8 chars | Yes | Authored | Human-readable display name (e.g., `"Ochre Gold"`). Shown by UI Shell in HUD turn indicator. |
| `is_player_faction` | `bool` | `true` / `false` | Yes | Authored | `true` for the 6 playable factions; `false` for `neutral` only. **The canonical player-vs-neutral discriminator.** No downstream system should hard-code the string `"neutral"` as a special case — all checks use this flag. |
| `color_secured` | `Color` | sRGB hex, alpha = 1.0 | Yes | Authored | Color for a fully secured territory. Locked by Art Bible §4. |
| `color_contested` | `Color` | sRGB hex, alpha = 1.0 (player factions); `Color(0,0,0,0)` sentinel (neutral) | Yes | Authored | Color for a contested territory. Neutral has no contested state — its value is a transparent sentinel (`#00000000`). Globe View must check `is_player_faction` before sampling this field. |
| `pattern_index` | `int` | 0–5 (player factions); `-1` (neutral) | Yes | Authored | Index into the global shader's colorblind pattern overlay array. `-1` = "no pattern" for neutral. See Pattern Index Assignment table below. |
| `sigil_asset_path` | `String` | `res://` path, 1–128 chars | Yes | Authored | Path to faction sigil texture (PNG). Used by UI Shell for HUD and by Globe View for Capital marker face sigil. |
| `brushstroke_direction` | `BrushstrokeDirection` | Enum (7 values) | Yes | Authored | **Visual-only field.** Drives the Globe shader's per-territory painted-coat direction. No gameplay meaning. Neutral = `NONE`. |

**Rejected fields** (considered and excluded): `starting_territories` (runtime state, owned by Territory State #8), `player_index` (turn order, owned by Game Session #1), `ai_difficulty_profile` (AI ships at Tier 3, #27), `description`/`lore_blurb` (Campaign System #28).

#### BrushstrokeDirection Enum (closed set)

| Value | Int | Faction |
|---|---|---|
| `NONE` | `0` | Neutral only |
| `HORIZONTAL` | `1` | Vermilion |
| `VERTICAL` | `2` | Cobalt |
| `DIAGONAL_CROSS_HATCH` | `3` | Viridian |
| `STIPPLE` | `4` | Ochre Gold |
| `CIRCULAR_SWIRL` | `5` | Burgundy |
| `FLAT_MATTE` | `6` | Slate |

The shader receives `brushstroke_direction` as a per-territory uniform integer. Adding new values requires an art bible update, an ADR, and a shader revision.

#### Authored Value Table (Complete Roster)

| `id` | `name` | `is_player_faction` | `color_secured` | `color_contested` | `pattern_index` | `brushstroke_direction` | `sigil_asset_path` |
|---|---|---|---|---|---|---|---|
| `vermilion` | Vermilion | `true` | `#C0392B` | `#7A6A65` | `0` | `HORIZONTAL` | `res://assets/art/sigils/vermilion_sigil.png` |
| `cobalt` | Cobalt | `true` | `#2C5F8A` | `#6B7278` | `1` | `VERTICAL` | `res://assets/art/sigils/cobalt_sigil.png` |
| `viridian` | Viridian | `true` | `#2D6E5E` | `#6A7470` | `2` | `DIAGONAL_CROSS_HATCH` | `res://assets/art/sigils/viridian_sigil.png` |
| `ochre_gold` | Ochre Gold | `true` | `#C48B2F` | `#7D7060` | `3` | `STIPPLE` | `res://assets/art/sigils/ochre_gold_sigil.png` |
| `burgundy` | Burgundy | `true` | `#7B2D42` | `#6E5F62` | `4` | `CIRCULAR_SWIRL` | `res://assets/art/sigils/burgundy_sigil.png` |
| `slate` | Slate | `true` | `#4A5C6B` | `#636A6E` | `5` | `FLAT_MATTE` | `res://assets/art/sigils/slate_sigil.png` |
| `neutral` | Neutral | `false` | `#7A7570` | `#00000000` | `-1` | `NONE` | `res://assets/art/sigils/neutral_sigil.png` |

#### Pattern Index Assignment

| Index | Faction | Pattern Type | Rationale |
|---|---|---|---|
| `0` | Vermilion | Hachure (horizontal strokes) | Warm anchor; index 0 = primary faction signal |
| `1` | Cobalt | Vertical strokes | Cool complement; orthogonal direction from index 0 |
| `2` | Viridian | Diagonal cross-hatch | Diagonal differentiates from 0 (horizontal) and 1 (vertical) |
| `3` | Ochre Gold | Stipple | Dot-based — maximally distinct from all stroke-based patterns |
| `4` | Burgundy | Circular swirl | Curved/organic — distinct from all rectilinear patterns |
| `5` | Slate | Flat matte | Absence of pattern is itself a distinguisher for the sixth faction |
| `6` | *(Contested)* | Cross-hatch (shared) | **Not a FactionData entry.** Shader-level constant for contested-state overlay |

`neutral` receives `pattern_index = -1`. The shader interprets `-1` as "no overlay."

#### Neutral Identity Handling

**`neutral` is a full `FactionData` entry in the roster, not a singleton.** Every consumer that iterates `get_all_faction_ids()` (Diplomacy, Accessibility) must not need a special branch to inject neutral. A singleton would require every consumer to merge two sources.

The player-vs-neutral distinction is expressed entirely via `is_player_faction`. No system should hard-code the string `"neutral"` as a special case.

Behavioral constraints on neutral enforced by the schema:
- `color_contested` = transparent sentinel. Neutral territories cannot be contested. An incorrect sample is visually obvious (invisible) rather than silently wrong.
- `pattern_index = -1`. Shader must handle `-1` as "no pattern."
- `brushstroke_direction = NONE`. No directional stroke pass.
- Neutral's `sigil_asset_path` points to the quartered-cross shield (Art Bible §5).

#### Schema Invariants (validated at load time; halt-on-failure)

| # | Invariant |
|---|---|
| I-1 | All 7 faction IDs (`vermilion`, `cobalt`, `viridian`, `ochre_gold`, `burgundy`, `slate`, `neutral`) are present. No entry may be absent. |
| I-2 | All `id` values are unique. No two `FactionData` entries share the same `id`. |
| I-3 | Exactly one entry has `is_player_faction = false` and `id == "neutral"`. |
| I-4 | Exactly 6 entries have `is_player_faction = true`. |
| I-5 | All `color_secured` values on player factions are fully opaque (alpha = 1.0). |
| I-6 | All `sigil_asset_path` values are non-empty strings beginning with `"res://"`. |
| I-7 | All player faction `pattern_index` values are in `[0, 5]`. No two player factions share the same value. (Must be a permutation of `{0, 1, 2, 3, 4, 5}`.) |
| I-8 | `neutral.pattern_index == -1`. |
| I-9 | `neutral.color_contested` is the transparent sentinel (`Color(0, 0, 0, 0)`). No player faction's `color_contested` is the transparent sentinel. |
| I-10 | All player faction `color_secured` values are mutually distinct (exact hex equality — guards against copy-paste authoring errors). |
| I-11 | `neutral.brushstroke_direction == BrushstrokeDirection.NONE`. |

### States and Transitions

Faction Data follows the same two-state model as Map Data (#4). A failed load is unrecoverable; no intermediate state is meaningful for a read-only container.

| State | Description |
|---|---|
| `NOT_LOADED` | No data in memory. All query methods return `null` or `false` (defensive returns; error logged). |
| `LOADED` | All 11 invariants passed. 7 entries resident in memory. All query methods available. Immutable. |

| From | Event | Condition | To | Side Effects |
|---|---|---|---|---|
| `NOT_LOADED` | `load_factions(source)` | Source found AND all 11 invariants pass | `LOADED` | Lookup dictionary built; player faction sub-list cached (alphabetical); dataset marked immutable |
| `NOT_LOADED` | `load_factions(source)` | Source missing OR any invariant fails | `NOT_LOADED` (unchanged) | Error emitted naming invariant ID and offending faction; match load aborted |
| `LOADED` | Match end / session reset | Always | `NOT_LOADED` | All faction data cleared from memory |
| `LOADED` | Any write attempt | Always | `LOADED` (unchanged) | Write silently rejected; error logged |

**Loading sequence:**
1. Load raw faction data from source (format TBD in same ADR as Map Data — share the format decision)
2. Run invariants I-1 through I-11 in order; halt on first failure
3. Build `Dictionary[String, FactionData]` lookup keyed on `id`
4. Cache `get_all_player_faction_ids()` result as pre-built `Array[String]` in deterministic alphabetical order
5. Mark dataset immutable

Faction data is **never serialized into save games** — always reloaded from source at match start. Territory ownership (which faction ID is stored per territory) is serialized by Territory State (#8).

### Interactions with Other Systems

| Consumer | Data Read | Query Method(s) | When |
|---|---|---|---|
| **Territory State (#8)** | `id` for all player factions | `get_all_player_faction_ids()` | Once at match start (allocates one ownership slot per player faction; neutral is not in this list) |
| **Globe View Rendering (#18)** | `color_secured`, `color_contested`, `pattern_index`, `brushstroke_direction` per owning faction | `get_faction(owner_id)` | Per-territory on ownership change (event-driven); once at init to build LUT. Must check `is_player_faction` before sampling `color_contested`. |
| **UI Shell (#21)** | `name`, `sigil_asset_path`, `color_secured` for both factions | `get_faction(faction_id)` | Once at match start (HUD faction color indicators per UI Shell GUS-2 / V-GUS-2). The "active faction" framing predates the real-time revision (turns are removed); both factions are now displayed simultaneously. |
| **Victory Screen (#33)** | `name` for winner + loser factions; optional `color_secured` for header treatment; optional `sigil_asset_path` if parchment uses heraldic emblems | `get_faction_name(faction_id)` (winner + loser); `get_faction(faction_id)` for color/sigil if needed | At `victory_achieved` reception (per Victory Screen VS-13). |
| **Multiplayer Networking (#26)** | `id` validation — verify a `faction_id` from an intent RPC is one of the participating factions | `get_all_player_faction_ids()` once at room initialization; `is_player_faction(id)` per intent RPC validation | Per intent RPC on relay (MN-10 sender-identity validation). |
| **Diplomacy (#17, T2)** | All faction IDs for treaty-relationship matrix init | `get_all_faction_ids()` | Once at match start |
| **Accessibility System (#25, T2)** | `pattern_index` per faction | `get_all_faction_ids()` + `get_faction(id).pattern_index` | On colorblind mode toggle; once at init |

#### Query API Surface

| Method | Arguments | Returns | State |
|---|---|---|---|
| `get_faction(id)` | `String` | `FactionData` or `null` | `LOADED` only |
| `get_all_faction_ids()` | none | `Array[String]` (7 entries) | `LOADED` only |
| `get_all_player_faction_ids()` | none | `Array[String]` (6 entries, alphabetical) | `LOADED` only |
| `is_player_faction(id)` | `String` | `bool` | `LOADED` only |
| `is_loaded()` | none | `bool` | both states |

All methods called in `NOT_LOADED` state (except `is_loaded()`) return `null` or `false` and emit one error log entry. No crash.

**Deliberately excluded**: `get_factions_by_color()` (no consumer needs reverse lookup), `get_faction_count()` (always 7), any write methods.

## Formulas

The Faction Data System is a structural data container. It performs no gameplay calculations at runtime. Two trivial count validations are defined here to anchor the schema invariants; all other absent formulas are documented explicitly.

---

### F1. Player Faction Count (load-time validation)

Used by invariant I-4:

`player_faction_count = count(entries where is_player_faction == true)`

**Variables:**

| Variable | Type | Range | Description |
|---|---|---|---|
| `entries` | `Array[FactionData]` | length = 7 (fixed) | Full faction roster including neutral |
| `player_faction_count` | `int` | 0–7 theoretical; must equal 6 for any valid roster | Count of player factions |

**Expected output**: exactly `6`. If `player_faction_count != 6`, invariant I-4 fires and load halts.

**Example**: roster = [vermilion, cobalt, viridian, ochre_gold, burgundy, slate, neutral] → `player_faction_count = 6` ✓

---

### F2. Pattern Index Permutation (load-time validation)

Used by invariant I-7:

`pattern_set = {pattern_index for each entry where is_player_faction == true}`

**Validation**: `pattern_set == {0, 1, 2, 3, 4, 5}` (exact set equality — no duplicates, no gaps)

**Variables:**

| Variable | Type | Range | Description |
|---|---|---|---|
| `pattern_set` | `Set[int]` | subset of [-1, 6] | Collected pattern indices from all player factions |
| Expected | — | `{0, 1, 2, 3, 4, 5}` | The required permutation; any deviation is an authoring error |

**Example**: if two factions both have `pattern_index = 2`, the set becomes `{0, 1, 2, 3, 4}` (size 5, missing one index). Invariant I-7 fires.

---

### Absent Formulas (intentional)

- **Contested color derivation**: `color_contested` is **authored**, not computed. The exact grey-brown drift values are locked by the Art Bible (§4) and stored explicitly. No desaturation formula is defined here — that prevents silent drift if the Art Director revises the contested palette.
- **Color distinctiveness check**: Invariant I-10 uses exact hex equality, not a perceptual-distance formula. The Art Bible guarantees visual distinctiveness; the invariant only catches copy-paste authoring errors.
- **Pattern overlay rendering**: the shader consumes `pattern_index` as a direct uniform integer. The rendering math (tiling, opacity, blend mode) lives in the Globe View shader, not here.
- **Sigil rendering**: sigil asset paths are string references. Rendering size, atlas layout, and UV math belong to the Globe View GDD (#18) and the shader specialist.

## Edge Cases

Edge cases grouped by failure category. All load-time errors name the invariant ID, the offending faction ID, and the exact invalid value.

---

### Load-Time Data Errors (halt match initialization)

**E-1 — Missing required faction entry (I-1).**
If one of the 7 required faction IDs is absent from the source (e.g., `"burgundy"` missing), invariant I-1 fires. Halt load naming the missing ID. The system will not substitute a default entry — a partially-loaded faction roster would silently corrupt every downstream system that expects the full set.

**E-2 — Duplicate faction ID (I-2).**
If two entries share the same `id`, invariant I-2 fires. Halt load naming the duplicate. Without this check, the second entry would silently overwrite the first in the lookup dictionary — a bug that is invisible until a specific faction is queried and returns unexpected values.

**E-3 — Multiple neutral entries or wrong neutral ID (I-3).**
If more than one entry has `is_player_faction = false`, or if the entry with `is_player_faction = false` has `id != "neutral"`, invariant I-3 fires. Halt load naming the offending entry. The neutral identity has a fixed ID contract — renaming it would break every downstream system that stores territory owner as the string `"neutral"`.

**E-4 — Wrong player faction count (I-4).**
If fewer or more than 6 entries have `is_player_faction = true`, invariant I-4 fires. Halt load naming the count found vs. expected (6). Covers both under-count (a faction accidentally marked `false`) and over-count (neutral accidentally marked `true`). Also serves as the primary guard against adding a 7th player faction without a schema version bump — see E-18.

**E-5 — Semi-transparent or transparent `color_secured` on a player faction (I-5).**
If any player faction's `color_secured` has alpha < 1.0 (e.g., `#C0392B80`), invariant I-5 fires. Halt load naming the faction and its alpha value. The territory shader assumes all secured colors are fully opaque signals; a semi-transparent secured color creates alpha-blending artifacts that are difficult to trace back to the data source.

**E-6 — Invalid `sigil_asset_path` format (I-6).**
If `sigil_asset_path` is empty or does not begin with `"res://"`, invariant I-6 fires. Halt load naming the faction. File existence is NOT validated here — that is the asset pipeline's responsibility. A valid-format path pointing to a missing file surfaces as a runtime error in Globe View. Distinguishing format errors (caught here) from missing-file errors (caught at runtime) helps authors debug.

**E-7 — Duplicate or out-of-range `pattern_index` on a player faction (I-7).**
If two player factions share the same `pattern_index` (e.g., both cobalt and viridian assigned `1`), or if any player faction's `pattern_index` is outside `[0, 5]`, invariant I-7 fires. Halt load naming the offending entries and the conflicting value. A duplicate index causes two factions to render identically in colorblind mode — the exact failure the pattern system was designed to prevent.

**E-8 — `neutral.pattern_index` not `-1` (I-8).**
If `neutral.pattern_index` is any value other than `-1` (e.g., `0` from a copy-paste error), invariant I-8 fires. Halt load. The shader treats `-1` as "no overlay"; a non-negative value would render a faction pattern on neutral territories, making neutral visually indistinguishable from a player faction in colorblind mode.

**E-9 — `neutral.color_contested` not transparent sentinel, or player faction `color_contested` is transparent sentinel (I-9).**
Two failure modes under one invariant: (a) if `neutral.color_contested` is any non-transparent color, Globe View could sample it and render a faction color on a territory that should show as unowned linen. (b) If any player faction's `color_contested` is `Color(0,0,0,0)`, contested territories for that faction render as invisible. Invariant I-9 fires for either case; halt load naming the offending faction.

**E-10 — Duplicate `color_secured` between player factions (I-10).**
If two player factions share the same secured hex value, invariant I-10 fires. Halt load naming both factions and the shared value. Catches the most likely copy-paste authoring error that would make two factions visually indistinguishable in standard (non-colorblind) mode.

**E-11 — `neutral.brushstroke_direction` not `NONE` (I-11).**
If `neutral.brushstroke_direction` is any value other than `BrushstrokeDirection.NONE` (enum value 0), invariant I-11 fires. Halt load. Neutral territories do not carry a brushstroke layer — applying one would impose a painted-coat visual on unowned linen ground, contradicting the Art Bible's linen treatment for unclaimed territories.

**E-12 — Source file found but empty.**
If the source file exists but contains no entries (empty array or null body), invariant I-1 fires immediately (0 of 7 required IDs present). Halt load with an error distinguishing "file not found" from "file found but empty" — a missing file is a deployment issue; an empty file is an authoring issue. Both abort match load; the distinction saves debugging time.

---

### Load-Time Design Warnings (non-fatal, logged)

**E-13 — Sigil asset path valid format but file missing at runtime.**
If `sigil_asset_path` passes invariant I-6 (correct `res://` format) but the file does not exist in the loaded assets, Faction Data loads successfully. The failure surfaces when Globe View (#18) attempts to load the sigil texture at runtime. Faction Data does NOT validate file existence. Globe View must handle null texture gracefully and emit an error naming the faction and path. Document this in the Globe View GDD (#18) as a required defensive check.

---

### Runtime Behavior Edges

**E-14 — `get_faction()` called with unknown ID.**
If `get_faction("unknown_id")` is called in LOADED state, return `null` and emit one error log entry naming the unknown ID. Do not crash. This is a programming error in the caller (e.g., Territory State looking up a faction ID stored in a save file from an older schema version). Make it loud but recoverable.

**E-15 — `is_player_faction()` called with unknown ID.**
If `is_player_faction("unknown_id")` is called in LOADED state, return `false` (safe default) and emit one error log entry. Returning `false` rather than `null` is intentional: callers use this result in a boolean branch and a `false` default treats unknown IDs as non-player (conservative), preventing downstream systems from accidentally assigning ownership to a phantom faction.

**E-16 — `color_contested` sampled for neutral without guard.**
If Globe View calls `get_faction("neutral").color_contested` without first checking `is_player_faction`, it receives `Color(0, 0, 0, 0)` (the transparent sentinel). The neutral territory renders invisible rather than as linen ground. This is not a Faction Data error — the system returns the authored value correctly. The failure is in the caller. Document in Globe View GDD (#18): **always check `is_player_faction` before sampling `color_contested`**. The transparent sentinel is the designed signal for this miscall.

**E-17 — Stale FactionData object reference after match end.**
If a downstream system holds a direct object reference to a `FactionData` obtained during a match, and the match ends (`NOT_LOADED` transition), the reference may point to freed data. Systems must store the faction `id` string and re-query via `get_faction(id)` per event rather than holding object references across the match lifecycle. Enforce by setting an `_is_valid` flag on all `FactionData` objects during `NOT_LOADED` transition; every property access checks the flag.

---

### Forward-Compatibility Edge Cases

**E-18 — New player faction added without schema version bump.**
If a future tier introduces a 7th player faction in the source file without an art bible revision, invariant I-4 fires (7 `is_player_faction = true` entries > expected 6). Halt load naming the excess count. This is intentional — the closed-set rule exists because the shader's pattern overlay atlas was compiled for exactly 6 patterns (indices 0–5), and adding a 7th without rebuilding it would produce an index-out-of-bounds shader error. Any faction addition requires: art bible update → pattern atlas rebuild → invariant I-4 revision → schema version bump → new GDD section.

## Dependencies

### Upstream Dependencies

**None.** Faction Data is a Foundation-layer system with no runtime dependencies on other game systems. Its only input is the static source asset (format TBD in the same ADR as Map Data — share the format decision).

---

### Downstream Dependents

Every system below must reference Faction Data in its own Dependencies section.

| # | System | What It Reads | Query Method(s) |
|---|---|---|---|
| #1 | Game Session Lifecycle | Faction IDs to initialize per-player faction assignment at match start | `get_all_player_faction_ids()` |
| #8 | Territory State | Player faction IDs to allocate ownership tracking slots | `get_all_player_faction_ids()` |
| #17 | Diplomacy / Treaty (T2) | All faction IDs for treaty-relationship matrix initialization | `get_all_faction_ids()` |
| #18 | Globe View Rendering | `color_secured`, `color_contested`, `pattern_index`, `brushstroke_direction` per owner faction | `get_faction(owner_id)` |
| #21 | UI Shell | `name`, `sigil_asset_path` for HUD turn indicator + territory count | `get_faction(active_faction_id)` |
| #23 | Audio Feedback (T1.5) | Faction identity for potential faction-specific audio themes | `get_faction(id)` (indirect — via Game Session) |
| #25 | Accessibility System (T2) | `pattern_index` per faction to configure colorblind mode shader uniform | `get_all_faction_ids()` + `get_faction(id).pattern_index` |

---

### External Dependencies

| Dependency | Type | Constraint |
|---|---|---|
| **Art Bible** (`design/art/art-bible.md` §4–5) | Design constraint | All 7 color pairs, 7 brushstroke directions, 7 sigil descriptions, and 6 pattern types are locked to Art Bible §4–5. Changing any value requires an art bible update AND a schema version bump. This GDD must never author different values. |
| **Static faction source asset** | Authoring artifact | Format TBD in same ADR as Map Data — share the storage format decision. Authored by design team; committed to version control. |
| **Godot 4.6 Color type** | Engine API | `Color.html()` / hex constructor used for `color_secured` / `color_contested`. Behavior is well-established; no post-cutoff API changes affect it. |
| **Globe View shader** | Technical dependency | The `pattern_index` integer and `brushstroke_direction` enum value are consumed as global shader uniforms. If the shader changes how it reads these (e.g., index range expands), this schema must also be updated. |

---

### Bidirectional Notation

Systems #1, #8, #17, #18, #21, #23, #25 must list Faction Data (#2) in their own Dependencies sections.

## Tuning Knobs

Faction Data is one of the most constrained systems in the project: all color values, sigil references, pattern indices, and brushstroke directions are locked to Art Bible §4–5. The meaningful tuning surface is deliberately narrow.

---

### Values That Are Tuning Knobs

**TK-1 — `sigil_asset_path` per faction**
Default: `res://assets/art/sigils/[faction_id]_sigil.png` | Safe range: any valid `res://` path to a conforming PNG sigil asset

The sigil asset path can be updated without an art bible revision — swapping which file is loaded does not change the faction's identity rules. For example, `vermilion_sigil.png` can be replaced with `vermilion_sigil_v2.png` during iteration without triggering a schema version bump. The sigil shape constraints are defined by Art Bible §5 (single closed symmetrical shape, reads at 16px and 48px); the path field is the implementation pointer to the current asset. Invariant I-6 validates format only; the asset pipeline is responsible for ensuring the pointed-to file conforms to art bible sigil specs.

**TK-2 — `name` display string per faction**
Default: `"Vermilion"`, `"Cobalt"`, `"Viridian"`, `"Ochre Gold"`, `"Burgundy"`, `"Slate"`, `"Neutral"` | Safe range: 1–64 UTF-8 chars

The display name is the only field that will need to change for localization (Tier 2+ scope) without any gameplay, schema, or art bible implications. The `id` field is the stable internal anchor; `name` is a human-facing label. Changing `name` without changing `id` is always safe.

---

### Values That Are NOT Tuning Knobs

The following fields are **locked to the Art Bible** and cannot be changed without an art bible update, a schema version bump, and an ADR:

- **`color_secured` / `color_contested`** — hex values are authored directly from Art Bible §4. A mismatch between this GDD's colors and the Art Bible's colors is a design inconsistency, not a tuning decision.
- **`pattern_index`** — faction-to-index assignment is locked. Swapping indices invalidates the compiled pattern atlas and breaks colorblind mode. Requires atlas rebuild + art bible update.
- **`brushstroke_direction`** — baked into the token production pipeline. Changing it requires re-rendering all token assets for the affected faction.
- **`is_player_faction`** — neutral identity is a fixed schema constant, not a configurable option. Changing it requires redesigning the player-vs-neutral discriminator across 7 downstream systems.
- **`id`** — faction IDs are the stable cross-system anchor. They must never change after any downstream system has referenced them.
- **Faction roster size (7 entries)** — the closed-set rule is enforced by invariants I-1, I-3, I-4. See E-18 for the full chain of required changes if a faction is added.

## Visual/Audio Requirements

**N/A for this system.** Faction Data is a read-only data container with no visual or audio output of its own. The color values, pattern indices, brushstroke directions, and sigil paths it holds are consumed by Globe View Rendering (#18) and UI Shell (#21), which own the visual implementation. Audio identity for factions (if any) is owned by Audio Feedback (#23) in Tier 1.5, which will reference faction IDs from this system.

## UI Requirements

**N/A for this system.** Faction Data has no UI surface. The `name` and `sigil_asset_path` fields are consumed by UI Shell (#21) to populate the HUD turn indicator and territory count panel. All UI implementation decisions are owned by UI Shell (#21).

## Acceptance Criteria

All criteria map to unit tests in `tests/unit/faction_data/`. Each criterion is independently verifiable without any other game system running.

---

### Load Path

**AC-1 — Valid full roster loads successfully.**
Given: a valid source file containing all 7 faction entries with all invariants passing.
When: `load_factions(source)` is called.
Then: `is_loaded()` returns `true`; no error is logged; `get_all_faction_ids()` returns an array of length 7.

**AC-2 — Vermilion data spot-check.**
Given: system is LOADED.
When: `get_faction("vermilion")` is called.
Then: result is non-null; `result.color_secured == Color.html("C0392B")`; `result.pattern_index == 0`; `result.brushstroke_direction == BrushstrokeDirection.HORIZONTAL`; `result.is_player_faction == true`.

**AC-3 — Neutral data spot-check.**
Given: system is LOADED.
When: `get_faction("neutral")` is called.
Then: result is non-null; `result.is_player_faction == false`; `result.pattern_index == -1`; `result.color_contested == Color(0, 0, 0, 0)`; `result.brushstroke_direction == BrushstrokeDirection.NONE`.

**AC-4 — Player faction list is exactly 6 entries, "neutral" absent.**
Given: system is LOADED.
When: `get_all_player_faction_ids()` is called.
Then: result has exactly 6 entries; `"neutral"` is not in the array; all 6 expected IDs are present; array is in alphabetical order.

---

### Invariant Failures

**AC-5 — I-1: Missing required faction halts load.**
Given: source file is missing the `"burgundy"` entry.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-1"` and `"burgundy"`.

**AC-6 — I-2: Duplicate ID halts load.**
Given: source file contains two entries with `id == "cobalt"`.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-2"` and `"cobalt"`.

**AC-7 — I-3: No valid "neutral" entry halts load.**
Given: source file has the neutral entry renamed to `"unowned"`.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-3"`.

**AC-8 — I-4: Wrong player faction count halts load.**
Given: source file has only 5 entries with `is_player_faction = true` (one faction marked `false`).
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-4"`.

**AC-9 — I-5: Semi-transparent `color_secured` on player faction halts load.**
Given: vermilion's `color_secured` has alpha = 0.5.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-5"` and `"vermilion"`.

**AC-10 — I-6: Empty `sigil_asset_path` halts load.**
Given: cobalt's `sigil_asset_path` is an empty string.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-6"` and `"cobalt"`.

**AC-11 — I-7: Duplicate `pattern_index` halts load.**
Given: both cobalt and viridian have `pattern_index = 1`.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-7"`.

**AC-12 — I-8: `neutral.pattern_index` not `-1` halts load.**
Given: neutral's `pattern_index` is `0`.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-8"` and `"neutral"`.

**AC-13 — I-9: `neutral.color_contested` not transparent halts load.**
Given: neutral's `color_contested` is `Color.html("7A7570")` (non-transparent).
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-9"` and `"neutral"`.

**AC-14 — I-10: Duplicate `color_secured` between player factions halts load.**
Given: burgundy's `color_secured` hex value equals slate's `color_secured` hex value.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-10"`, `"burgundy"`, and `"slate"`.

**AC-15 — I-11: `neutral.brushstroke_direction` not `NONE` halts load.**
Given: neutral's `brushstroke_direction` is `BrushstrokeDirection.HORIZONTAL`.
When: `load_factions(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-11"` and `"neutral"`.

---

### Query API Edge Cases

**AC-16 — NOT_LOADED queries return safe defaults without crashing.**
Given: system is in `NOT_LOADED` state (no load attempted).
When: `get_faction("vermilion")`, `get_all_faction_ids()`, `get_all_player_faction_ids()`, `is_player_faction("vermilion")` are each called.
Then: each returns `null` / `[]` / `[]` / `false` respectively; each emits exactly one error log entry; no crash or exception.

**AC-17 — Unknown ID returns null with one error logged.**
Given: system is LOADED.
When: `get_faction("not_a_real_faction")` is called.
Then: returns `null`; exactly one error log entry is emitted naming `"not_a_real_faction"`.

**AC-18 — `is_player_faction` with unknown ID returns false with one error logged.**
Given: system is LOADED.
When: `is_player_faction("not_a_real_faction")` is called.
Then: returns `false`; exactly one error log entry is emitted; no crash.

---

### Immutability and State Machine

**AC-19 — Write attempt in LOADED state is rejected without state change.**
Given: system is LOADED.
When: any write or mutation operation is attempted (via public or internal interface).
Then: operation is silently rejected; error is logged; `get_faction("vermilion").color_secured` returns the original authored value unchanged.

**AC-20 — Match end transitions system to NOT_LOADED.**
Given: system is LOADED.
When: the match-end / session-reset event is received.
Then: `is_loaded()` returns `false`; `get_faction("vermilion")` returns `null`; `get_all_faction_ids()` returns `[]`.

---

### Neutral Discrimination

**AC-21 — `get_all_player_faction_ids()` excludes neutral; `get_all_faction_ids()` includes it.**
Given: system is LOADED.
When: both methods are called.
Then: `get_all_player_faction_ids()` has 6 entries and does NOT contain `"neutral"`; `get_all_faction_ids()` has 7 entries and DOES contain `"neutral"`.

## Cross-References

| Reference | Relevance |
|---|---|
| `design/gdd/map-data.md` — #4 Map Data System | Parallel system: same 2-state machine, same halt-on-failure invariant pattern, same "loaded once, immutable" contract. Storage format ADR will be shared. |
| `design/art/art-bible.md` §4 (Color Palette) | Authority for all 7 `color_secured` and `color_contested` hex values. This GDD must not author different values. |
| `design/art/art-bible.md` §5 (Character/Sigil Design Direction) | Authority for sigil shape constraints and the quartered-cross shield for neutral. |
| `design/gdd/game-concept.md` — Pillar 4 (Legible Complexity) | Faction Data's closed 6-faction roster with distinct patterns and brushstrokes is the primary implementation of "6 factions, each memorizable." |
| `design/gdd/game-concept.md` — Pillar 5 (Ownership Feels Real) | The per-faction brushstroke direction and `color_contested` grey-brown values are the data layer behind the "painted coat fading" ownership fantasy. |

## Open Questions

1. **Storage format (shared with Map Data):** What file format holds both faction and map data — JSON, GDScript Resource (`tres`), or binary? This decision belongs in a shared ADR. Both systems will block implementation until it is resolved. Recommended: address this as the first ADR when implementation begins.

2. **`color_contested` exact values:** The Art Bible defines the grey-brown drift direction; the exact hex values for each faction's contested state are specified in the authored value table above (e.g., vermilion contested = `#7A6A65`). If the Art Director revises these during visual development, this GDD's value table and the source asset must both be updated simultaneously. Add a note to the Art Bible revision checklist.

3. **Sigil assets blocking Globe View:** The sigil PNGs referenced by `sigil_asset_path` are not yet created. Globe View (#18) must handle null textures gracefully until they exist. This should be documented as an explicit early-milestone blocker in the production backlog.

4. **Localization hooks for `name` field (Tier 2):** When localization is added, the `name` field will need to route through a localization key rather than a raw string. The current string-direct approach is intentional for MVP; add a flag in the Tier 2 localization GDD to replace this field with a locale key.
