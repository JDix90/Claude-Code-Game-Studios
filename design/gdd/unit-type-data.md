# Unit Type Data

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-04-29; Revised 2026-05-02 (real-time simultaneous model: `movement_range` → `movement_speed`)
> **Author**: game-designer (orchestrator) + specialist agents
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight) — unit type differences make the choice of which unit to commit meaningful; Pillar 4 (Legible Complexity) — players read unit type at a glance

## Overview

The Unit Type Data System is a read-only Foundation layer that defines the full roster of unit types available in Empire Globe — from the basic Infantry available at match start to the specialized types unlocked through settlement buildings and technology advancement. It is the single authoritative source for every piece of static, session-invariant unit type information: string IDs, display names, functional capabilities, movement range, combat strength, recruitment cost, unlock requirements, and token asset references. This data is loaded once at match start and remains immutable for the lifetime of the session — individual unit *instances* are mutable (they can move, be lost in combat, or be newly recruited), but the *definitions* of what each unit type is do not change during play.

The schema is **extensible without version bumps** — new unit types are added as new entries without modifying existing ones. This design supports the full vision's large bounded roster of specialized unit types, differentiated by role, technology tier, and cultural identity, while keeping the data contract stable across all tiers.

**In MVP (Tier 1)**, two unit types are active in play:
- **Infantry** — the player's starting and recruitable basic unit. Each player begins with 3 Infantry and may recruit additional Infantry by spending resources. Infantry is the multi-role foundation unit: capable of combat, basic resource gathering, basic settlement construction, and territorial exploration. All more capable and efficient variants of these roles are unlocked through specialization in later tiers.
- **Neutral Garrison** — a non-player unit type that defends capturable settlements. Not recruitable by players; placed by the map data at match start.

Specialized types — Cavalry, Artillery, Settlers, Workers, Scouts, and the broader tech-tier roster — are defined in the schema at their design time but gated by `unlock_requirement` fields pointing to building types and technology tiers that do not yet exist in MVP. Their schema definitions are stable; their *availability* in a given match is determined by downstream systems (Settlement System #15, and eventually Tech System). This separation between definition and availability is what keeps the Unit Type Data schema stable while the game's unit roster grows.

The system exposes a typed query API consumed by downstream systems: Unit Movement (#12) reads `movement_speed`; Combat (#14) reads `strength`; Territory Claiming (#13) and Settlement System (#15) read `capabilities` to determine what a unit may do upon entering a territory or encountering a settlement; the recruitment interface (UI Shell #21) reads `recruitment_cost` and `unlock_requirement` to show which unit types are currently buildable. Centralizing these definitions here prevents each downstream system from maintaining its own copy of unit type properties, where any mismatch would produce silent divergence between what a unit *is* and what it *does*.

## Player Fantasy

The fantasy is **indirect**. Players never open a unit stat sheet or inspect a recruitment cost table. What they feel is the consequence — and the consequence begins with three soldiers and a coin purse.

You are given three soldiers in plain cloth. They walk where you point them, fight when pressed, raise a beam for a settlement's foundation, gather what the land offers, and carry torches into territory the atlas has not yet colored. They are not specialists. They are what an empire has when an empire has nothing else — and tomorrow, when the granaries report their tally, there will be coin enough to call up another. Loss at this stage is arithmetic. A patrol does not return; you write the line in the ledger and recruit again.

What changes is what the empire chooses to *build*. The roster is not a sheet you study; it is a consequence you watch unfold. Somewhere in the middle of a long season you decide to commit stone and silver to a stables, and weeks later there are horsemen on your borders who were not there before — and you remember, with the small private satisfaction of a builder, *we built the stables, and now we ride*. Artillery arrives the same way: not requisitioned, but earned, the slow downstream of a foundry you laid when you could have laid something else. Every specialist on your map is a decision your earlier self made on your behalf. The military is the empire's autobiography, written in the verbs it can now perform.

This is why specialist loss carries a different weight. The infantry are an income line — costly to lose only in the way a bad week is costly. The cavalry, the surveyor, the engineer — these are the realized form of buildings still standing in your cities, of resources already spent, of turns that have already passed. The structures remain; the empire can produce another. But the production cost is not just gold and grain — it is the time it takes for the stables to remember their work, for the foundry to fire again, for a builder to walk the long road from the capital to the frontier where he was needed yesterday. The wall does not get built. The settlement is not founded. The map waits, and waiting has a price the ledger does not record.

## Detailed Design

### Core Rules

**Entity Inventory.** Unit Type Data owns one entity type — `UnitTypeData` — plus three supporting enumerations: `UnitCapability`, `TierAvailability`, and `UnlockRequirement`. The roster is extensible: new entries are added without modifying existing ones or bumping a schema version.

#### UnitCapability Enum (closed set)

| Value | Int | Meaning |
|---|---|---|
| `COMBAT` | `0` | Can participate in combat against other units or Neutral Garrison |
| `CLAIM` | `1` | Can participate in territory claiming (2+ units with CLAIM required) |
| `GATHER` | `2` | Can gather resources from a territory at the base gathering rate |
| `BUILD` | `3` | Can construct settlement foundations or initiate settlement upgrades |
| `SCOUT` | `4` | Enhanced exploration range; designed for future use — no MVP consumer reads this flag |

**Why CLAIM is separate from COMBAT**: Neutral Garrison fights but cannot claim. If CLAIM were inferred from COMBAT, every claiming check in Territory Claiming (#13) would need a hard-coded exclusion for garrison-type units. Separating them means the schema expresses the rule; the code does not need to know about Neutral Garrison specifically.

#### TierAvailability Enum

| Value | Int | Meaning |
|---|---|---|
| `MVP` | `0` | Available from Tier 1 (real-time 2P online prototype) |
| `TIER_1_5` | `1` | Available from Tier 1.5 (Polished MVP+) |
| `TIER_2` | `2` | Available from Vertical Slice |
| `TIER_3` | `3` | Available from Alpha |
| `TIER_4` | `4` | Full Vision only |

#### UnlockRequirement Struct

| Field | Type | Sentinel (no requirement) | Description |
|---|---|---|---|
| `building_type` | `String` | `""` (empty) | ID of the building that must exist in a player's territory to unlock this type (e.g., `"stables"`) |
| `tech_tier` | `int` | `0` | Minimum technology tier required. 0 = no tech requirement |

MVP-available types must have `building_type == ""` AND `tech_tier == 0` (enforced by invariant I-17). Downstream systems (Settlement System #15, UI Shell #21) are responsible for checking whether a player's current buildings satisfy a type's `unlock_requirement` — Unit Type Data only stores the requirement, it does not evaluate it.

#### UnitTypeData Entity

| Field | Type | Valid Values | Required | Authored / Derived | Description |
|---|---|---|---|---|---|
| `id` | `String` | snake_case, 1–32 chars | Yes | Authored | **Stable string identifier.** Never reused. Anchor for all cross-system references. |
| `name` | `String` | 1–64 UTF-8 chars | Yes | Authored | Human-readable display name. Shown in UI Shell recruitment panel and HUD. |
| `is_player_unit` | `bool` | `true` / `false` | Yes | Authored | `true` for all player-recruitable types. `false` for `neutral_garrison` only. **The canonical player-vs-non-player discriminator.** No downstream system should hard-code `"neutral_garrison"` as a special case — all checks use this flag. |
| `capabilities` | `Array[UnitCapability]` | Non-empty subset of {COMBAT, CLAIM, GATHER, BUILD, SCOUT} | Yes | Authored | What this unit type can do. Infantry has all 5. Neutral Garrison has only COMBAT. |
| `strength` | `int` | 1–10 | Yes | Authored | **Symmetric combat stat** used by Combat System (#14) for both attack and defense in MVP. A single value is sufficient because MVP combat is Infantry vs. Infantry and Infantry vs. Neutral Garrison — no asymmetric unit matchups exist at Tier 1. The split into separate `attack` / `defense` fields is a Tier 1.5 concern flagged in Open Questions. |
| `movement_speed` | `float` | 0.0–3.0 | Yes | Authored | Movement speed in grid cells per second, before traversal cost modifiers. `0.0` = stationary (Neutral Garrison only). Effective speed in a cell = `movement_speed / traversal_cost_modifier` (from Map Data). Ceiling of 3.0 ensures even the fastest unit cannot trivially cross the 5-territory MVP map. |
| `recruitment_cost` | `int` | ≥ 1 (player units); `-1` sentinel (non-recruitable) | Yes | Authored | Cost in Gold to recruit one unit of this type. `-1` = not recruitable by players (Neutral Garrison). Economy System (#9) owns the income rate that makes this cost meaningful; this GDD commits only to the cost value. |
| `unlock_requirement` | `UnlockRequirement` | See struct above | Yes | Authored | Building and tech tier required before this type can be recruited. Sentinel values `{"", 0}` = no requirement (always available). |
| `tier_availability` | `TierAvailability` | Enum (5 values) | Yes | Authored | Which game tier this type becomes active. Used by `get_mvp_unit_type_ids()` to filter the live roster per-tier. |
| `token_asset_path` | `String` | `res://` path, 1–128 chars | Yes | Authored | Path to unit token visual asset (3D mesh or sprite). Used by Globe View (#18) and Territory Entry View (#19). Format validated at load time; file existence validated at runtime by the consuming system. |

**Rejected fields**: `unit_instance_count` (runtime state, owned by Territory State #8), `player_assignment` (runtime state, owned by Game Session #1), `experience_level` (no progression system in MVP), `formation` (no formation mechanic designed), `supply_cost` (deferred to Economy System #9).

#### Authored Value Table (Full Roster — MVP Active + Pre-Defined Future Types)

| `id` | `name` | `is_player_unit` | `capabilities` | `strength` | `movement_speed` | `recruitment_cost` | `unlock_requirement` | `tier_availability` | `token_asset_path` |
|---|---|---|---|---|---|---|---|---|---|
| `infantry` | Infantry | `true` | All 5 | `3` | `1.0` | `10` | `{"", 0}` | `MVP` | `res://assets/art/tokens/infantry_token.png` |
| `neutral_garrison` | Neutral Garrison | `false` | `{COMBAT}` | `5` | `0.0` | `-1` | `{"", 0}` | `MVP` | `res://assets/art/tokens/neutral_garrison_token.png` |
| `cavalry` | Cavalry | `true` | `{COMBAT, CLAIM, SCOUT}` | `4` | `2.0` | `25` | `{"stables", 1}` | `TIER_1_5` | `res://assets/art/tokens/cavalry_token.png` |
| `artillery` | Artillery | `true` | `{COMBAT}` | `7` | `0.5` | `40` | `{"arsenal", 2}` | `TIER_2` | `res://assets/art/tokens/artillery_token.png` |
| `settler` | Settler | `true` | `{BUILD, CLAIM}` | `1` | `0.7` | `30` | `{"town_hall_tier_2", 1}` | `TIER_1_5` | `res://assets/art/tokens/settler_token.png` |
| `scout` | Scout | `true` | `{COMBAT, CLAIM, SCOUT}` | `2` | `1.5` | `20` | `{"barracks", 1}` | `TIER_1_5` | `res://assets/art/tokens/scout_token.png` |

**Recruitment cost note**: All cost values are provisional design targets. Economy System (#9) must validate that Infantry at 10 Gold represents a "recurring expense" (recruitble within a few turns of income) rather than a "strategic commitment" (requires sustained saving). Final values are a Tuning Knob — see Section G.

**Strength note**: Neutral Garrison strength = 5, Infantry strength = 3. A single Infantry cannot reliably defeat a Garrison alone — the intended design requires committing multiple Infantry to capture a capturable settlement. This ensures capturable settlements represent a real strategic commitment.

#### Schema Invariants (validated at load time; halt on first failure)

| # | Invariant |
|---|---|
| I-1 | `"infantry"` entry is present in the roster. |
| I-2 | `"neutral_garrison"` entry is present in the roster. |
| I-3 | All `id` values are unique — no two entries share the same `id`. |
| I-4 | All `id` values are non-empty snake_case strings of 1–32 characters. |
| I-5 | Exactly one entry has `is_player_unit = false`, and its `id` must equal `"neutral_garrison"`. |
| I-6 | All `capabilities` arrays are non-empty — every unit type has at least one capability. |
| I-7 | `neutral_garrison.capabilities` is exactly `{COMBAT}` — no other capabilities permitted. |
| I-8 | `neutral_garrison.movement_speed == 0.0` — stationary; cannot be ordered to move. |
| I-9 | `neutral_garrison.recruitment_cost == -1` — not recruitable by players. |
| I-10 | `infantry` must have all five capabilities: `{COMBAT, CLAIM, GATHER, BUILD, SCOUT}`. |
| I-11 | All `is_player_unit = true` entries have `recruitment_cost >= 1` — all player-recruitable types have a positive cost. |
| I-12 | All `movement_speed` values are in `[0.0, 3.0]`. |
| I-13 | All `strength` values are in `[1, 10]`. |
| I-14 | All `is_player_unit = true` entries have `movement_speed > 0.0` — only Neutral Garrison may be stationary. |
| I-15 | All `token_asset_path` values are non-empty strings beginning with `"res://"`. |
| I-16 | No two entries share the same `token_asset_path` — guards against copy-paste authoring errors. |
| I-17 | If `tier_availability == MVP`, then `unlock_requirement.building_type == ""` AND `unlock_requirement.tech_tier == 0` — MVP types must be unconditionally available with no building or tech prerequisites. |

### States and Transitions

Follows the same two-state model as Map Data (#4) and Faction Data (#2).

| State | Description |
|---|---|
| `NOT_LOADED` | No data in memory. All query methods return `null`, `false`, or `[]` (defensive; error logged). |
| `LOADED` | All 17 invariants passed. All entries resident in memory. Immutable. |

| From | Event | Condition | To | Side Effects |
|---|---|---|---|---|
| `NOT_LOADED` | `load_unit_types(source)` | Source found AND all 17 invariants pass | `LOADED` | Lookup dictionary built; MVP and player unit ID lists cached; dataset marked immutable |
| `NOT_LOADED` | `load_unit_types(source)` | Source missing OR any invariant fails | `NOT_LOADED` (unchanged) | Error emitted naming invariant ID and offending entry; match load aborted |
| `LOADED` | Match end / session reset | Always | `NOT_LOADED` | All unit type data cleared from memory |
| `LOADED` | Any write attempt | Always | `LOADED` (unchanged) | Write silently rejected; error logged |

**Loading sequence:**
1. Load raw unit type data from source (same format ADR as Map Data and Faction Data — share the format decision)
2. Run invariants I-1 through I-17 in order; halt on first failure
3. Build `Dictionary[String, UnitTypeData]` lookup keyed on `id`
4. Cache `get_mvp_unit_type_ids()` result as pre-built `Array[String]` (tier_availability == MVP, alphabetical)
5. Cache `get_all_player_unit_type_ids()` result as pre-built `Array[String]` (is_player_unit == true, alphabetical)
6. Mark dataset immutable

Unit type data is **never serialized into save games** — always reloaded from source at match start. Unit instance state (which player owns which units, unit positions, unit count) is serialized by Territory State (#8) and Game Session (#1).

### Interactions with Other Systems

| Consumer | Data Read | Query Method(s) | When |
|---|---|---|---|
| **Unit Movement (#12)** | `movement_speed` per unit type | `get_unit_type(type_id).movement_speed` | Each movement tick; continuously during real-time movement |
| **Combat System (#14)** | `strength` per unit type | `get_unit_type(type_id).strength` | Each combat resolution |
| **Territory Claiming (#13)** | `capabilities` (CLAIM flag) | `get_unit_type(type_id).capabilities` | When 2+ units are present in a neutral territory; determines claiming eligibility |
| **Settlement System (#15)** | `capabilities` (BUILD flag); `strength` (for Neutral Garrison combat resolution) | `get_unit_type(type_id).capabilities`, `get_unit_type(type_id).strength` | When a unit enters a settlement territory; when capturing a capturable settlement |
| **UI Shell (#21)** | `recruitment_cost`, `unlock_requirement`, `name`, `token_asset_path`, `tier_availability` | `get_unit_type(id)`, `get_mvp_unit_type_ids()` | Recruitment panel rendering; unit token display in HUD and Territory Entry View |

#### Query API Surface

| Method | Arguments | Returns | State |
|---|---|---|---|
| `get_unit_type(id)` | `String` | `UnitTypeData` or `null` | `LOADED` only |
| `get_all_unit_type_ids()` | none | `Array[String]` (all entries) | `LOADED` only |
| `get_all_player_unit_type_ids()` | none | `Array[String]` (is_player_unit == true, all tiers, alphabetical) | `LOADED` only |
| `get_mvp_unit_type_ids()` | none | `Array[String]` (tier_availability == MVP, alphabetical) | `LOADED` only |
| `is_player_unit(id)` | `String` | `bool` | `LOADED` only |
| `is_loaded()` | none | `bool` | both states |

All methods called in `NOT_LOADED` state (except `is_loaded()`) return `null` / `false` / `[]` and emit one error log entry. No crash.

**Unlock availability logic is NOT owned by this system.** `get_unit_type(id).unlock_requirement` exposes the raw requirement data; the logic of "does this player currently have the required building?" belongs to Settlement System (#15) or UI Shell (#21).

## Formulas

Unit Type Data is a structural data container with no runtime gameplay calculations. Three load-time validations are defined as formulas to anchor the schema invariants; combat resolution math using these values belongs to Combat System (#14).

---

### F1. MVP Roster Completeness (load-time validation)

Used by invariants I-1 and I-2:

`mvp_active_count = count(entries where tier_availability == MVP)`

**Variables:**

| Variable | Type | Range | Description |
|---|---|---|---|
| `entries` | `Array[UnitTypeData]` | length ≥ 2 for any valid roster | Full unit type roster |
| `mvp_active_count` | `int` | 0–N | Count of entries with tier_availability == MVP |

**Expected output**: ≥ 2 (Infantry + Neutral Garrison at minimum). Unlike Faction Data's exact-6 constraint, this system does not enforce an exact count — the roster grows across tiers. I-1 and I-2 enforce specific ID presence rather than a count.

**Example**: roster = [infantry(MVP), neutral_garrison(MVP), cavalry(TIER_1_5)] → `mvp_active_count = 2` ✓

---

### F2. Player Unit Presence (load-time validation)

Used to verify the roster contains at least one recruitable type:

`player_unit_count = count(entries where is_player_unit == true)`

**Variables:**

| Variable | Type | Range | Description |
|---|---|---|---|
| `player_unit_count` | `int` | 0–N theoretical; must be ≥ 1 | Count of player-recruitable unit types |

**Expected output**: ≥ 1. If `player_unit_count == 0`, no unit can ever be recruited by any player — the game cannot function. This is enforced by invariant I-1 (infantry must be present, and infantry has `is_player_unit = true`).

---

### F3. Settlement Capture Threshold (design reference — not enforced at load time)

Defines the minimum unit commitment to capture a settlement defended by a Neutral Garrison. This formula belongs to Combat System (#14) but is documented here because its inputs are defined in this GDD.

`capture_requires_units ≥ ceil(neutral_garrison.strength / infantry.strength)`

`= ceil(5 / 3) = ceil(1.67) = 2`

**Interpretation**: A minimum of 2 Infantry must engage a Neutral Garrison for a capture to be achievable. This is a design intent check — the actual combat resolution formula (how combat is resolved per unit, over turns, probabilistically or deterministically) is owned by Combat System (#14). If the Combat System changes the resolution formula, it must verify that `infantry.strength = 3` and `neutral_garrison.strength = 5` still produce the intended 2-unit minimum commitment.

**Impact of tuning strength values**: If `infantry.strength` is tuned up to 5 or higher, a single Infantry could capture a settlement alone — removing the multi-unit commitment design intent. Treat `neutral_garrison.strength = 5` and the `ceil(garrison/infantry)` ratio as a **design constraint**, not just a balance number, when tuning. See Section G (Tuning Knobs).

---

### Absent Formulas (intentional)

- **Combat resolution**: how strength values translate into unit elimination or territorial control — owned by Combat System (#14).
- **Movement cost calculation**: how `movement_speed` interacts with `traversal_cost_modifier` from Map Data (#4) to produce effective cell traversal time — owned by Unit Movement (#12).
- **Recruitment income rate**: what Gold income per turn makes `recruitment_cost = 10` feel like an expense vs. a commitment — owned by Economy System (#9).
- **Unlock availability evaluation**: whether a player's current buildings satisfy a unit type's `unlock_requirement` — owned by Settlement System (#15) / UI Shell (#21).

## Edge Cases

Edge cases grouped by failure category. All load-time errors name the invariant ID, the offending unit type ID, and the exact invalid value.

---

### Load-Time Data Errors (halt match initialization)

**E-1 — Missing "infantry" entry (I-1).** If `"infantry"` is absent from the source, invariant I-1 fires. Halt load naming the missing ID. No default entry is substituted — a match without Infantry cannot begin since each player's starting allocation depends on this type existing.

**E-2 — Missing "neutral_garrison" entry (I-2).** If `"neutral_garrison"` is absent, invariant I-2 fires. Halt load. Capturable settlements cannot be initialized without this type — the Settlement System would have no defender type to assign.

**E-3 — Duplicate ID (I-3).** If two entries share the same `id`, the second would silently overwrite the first in the lookup dictionary. Invariant I-3 fires before the dictionary is built. Halt load naming the duplicate ID.

**E-4 — Non-snake_case or out-of-length ID (I-4).** If any `id` contains uppercase letters, spaces, or hyphens, or exceeds 32 characters, invariant I-4 fires. Halt load naming the offending entry. Downstream systems that store unit type IDs in save files depend on ID format stability.

**E-5 — Multiple or mis-identified non-player entry (I-5).** If more than one entry has `is_player_unit = false`, or the false entry has `id != "neutral_garrison"`, invariant I-5 fires. Halt load. The non-player unit slot is fixed to the Neutral Garrison identity — no other non-player type is designed for MVP.

**E-6 — Empty capabilities set (I-6).** If any entry has an empty capabilities array, invariant I-6 fires. Halt load naming the entry. A unit type with no capabilities cannot legally do anything in the game — it would be permanently stuck in any territory it occupies.

**E-7 — Neutral Garrison capabilities not exactly {COMBAT} (I-7).** If `neutral_garrison.capabilities` contains any value other than `{COMBAT}` — even if COMBAT is included — invariant I-7 fires. Halt load. A Neutral Garrison with CLAIM capability could participate in territory claiming, breaking the settlement-capture mechanic.

**E-8 — Neutral Garrison movement_speed not 0.0 (I-8).** If `neutral_garrison.movement_speed != 0.0`, invariant I-8 fires. Halt load. The Settlement System places Neutral Garrisons as stationary defenders — a non-zero movement speed would require Unit Movement to handle an un-designed scenario.

**E-9 — Neutral Garrison recruitment_cost not -1 (I-9).** If `neutral_garrison.recruitment_cost` is any value other than `-1`, invariant I-9 fires. Halt load. A non-sentinel cost would allow UI Shell to display Neutral Garrison as a recruitable type in the recruitment panel.

**E-10 — Infantry missing a required capability (I-10).** If the `infantry` entry does not have all five capabilities `{COMBAT, CLAIM, GATHER, BUILD, SCOUT}`, invariant I-10 fires. Halt load naming the missing capability. Infantry is the multi-role foundation unit — missing any capability breaks a downstream system's assumption about what basic units can do.

**E-11 — Player unit with recruitment_cost < 1 (I-11).** If any `is_player_unit = true` entry has `recruitment_cost == 0` or `recruitment_cost == -1`, invariant I-11 fires. Halt load. A cost of 0 would allow free infinite recruitment, breaking the economy. The `-1` sentinel must only appear on Neutral Garrison.

**E-12 — movement_speed out of bounds (I-12).** If any `movement_speed` is < 0.0 or > 3.0, invariant I-12 fires. Halt load naming the entry. A value > 3.0 risks a unit traversing the MVP map at a tempo that makes territorial defense futile; negative values are nonsensical.

**E-13 — strength out of bounds (I-13).** If any `strength` is < 1 or > 10, invariant I-13 fires. Halt load. A strength of 0 would make a unit incapable of dealing damage in combat; > 10 is outside the designed balance ceiling.

**E-14 — Player unit with movement_speed == 0.0 (I-14).** If any `is_player_unit = true` entry has `movement_speed == 0.0`, invariant I-14 fires. Halt load. A stationary player unit cannot move, claim, or gather — it would be permanently stranded in its starting territory, making it unplayable.

**E-15 — Invalid token_asset_path format (I-15).** If any `token_asset_path` is empty or does not begin with `"res://"`, invariant I-15 fires. Halt load naming the entry. File existence is not validated here — the consuming systems (Globe View #18, Territory Entry View #19) handle missing-file errors at runtime.

**E-16 — Duplicate token_asset_path (I-16).** If two entries share the same token asset path, invariant I-16 fires. Halt load naming both entries. Two unit types sharing a visual token are indistinguishable on the map — the exact failure the token system was designed to prevent.

**E-17 — MVP type with non-zero unlock requirement (I-17).** If any entry with `tier_availability == MVP` has a non-empty `building_type` or non-zero `tech_tier`, invariant I-17 fires. Halt load. MVP types must always be available without prerequisites — a MVP type gated behind a building that doesn't exist in Tier 1 would make match initialization impossible.

---

### Load-Time Design Warnings (non-fatal, logged)

**E-18 — Token asset path valid format but file missing at runtime.** If `token_asset_path` passes invariant I-15 but the file does not exist in loaded assets, Unit Type Data loads successfully. The failure surfaces when Globe View (#18) or Territory Entry View (#19) attempts to render the token. Those systems must handle null asset gracefully and emit an error naming the unit type and path.

---

### Runtime Behavior Edges

**E-19 — `get_unit_type()` called with unknown ID.** Return `null` and emit one error log entry naming the unknown ID. Do not crash. This is a programming error in the caller — typically a unit instance referencing a type ID that was removed from the source file after a save game was created.

**E-20 — `is_player_unit()` called with unknown ID.** Return `false` (conservative safe default) and emit one error log entry. Returning `false` treats unknown types as non-player, preventing a phantom type from being granted claiming or recruitment rights.

**E-21 — Queries in NOT_LOADED state.** All query methods (except `is_loaded()`) return `null` / `false` / `[]` and emit one error log. No crash. A system querying unit type data before match initialization completes receives a safe default and an actionable error, not undefined behavior.

**E-22 — Capability absent for a type where absence is correct behavior.** If Territory Claiming (#13) checks `get_unit_type("neutral_garrison").capabilities` for CLAIM and finds it absent (correct by I-7), it must handle the false result gracefully — Neutral Garrison simply cannot claim, and no error should be emitted for this expected case. The distinction: an absent capability is valid designed behavior; a null unit type returned from `get_unit_type()` is a programming error that warrants an error log.

---

### Forward-Compatibility Edge Cases

**E-23 — New unit type defined before its required building exists.** If a Tier 1.5 type is added with `building_type = "stables"` but Settlement System (#15) does not yet define a "stables" building, the unit type loads successfully — Unit Type Data validates data format, not referential integrity with Settlement System. The type appears in `get_all_unit_type_ids()` but will never pass an unlock check until Settlement System is updated. Unit Type Data and Settlement System must be updated in tandem when introducing building-gated types.

**E-24 — attack / defense split introduced at Tier 1.5.** If Combat System GDD for Tier 1.5 requires separate `attack` and `defense` fields instead of the symmetric `strength` field, a schema version bump is required. Invariants I-13 and F3 must be revised. This dependency is flagged as an Open Question for the Combat System GDD (#14) author.

## Dependencies

### Upstream Dependencies

**None.** Unit Type Data is a Foundation-layer system with no runtime dependencies on other game systems. Its only input is the static source asset (format TBD in the same ADR as Map Data and Faction Data — all three Foundation data systems share this format decision).

---

### Downstream Dependents

Every system below must reference Unit Type Data (#3) in its own Dependencies section.

| # | System | What It Reads | Query Method(s) |
|---|---|---|---|
| #12 | Unit Movement System | `movement_speed` per unit type | `get_unit_type(type_id).movement_speed` |
| #13 | Territory Claiming | `capabilities` (CLAIM flag) to determine claiming eligibility | `get_unit_type(type_id).capabilities` |
| #14 | Combat System | `strength` per unit type for combat resolution | `get_unit_type(type_id).strength` |
| #15 | Settlement System | `capabilities` (BUILD flag); `strength` for Neutral Garrison combat | `get_unit_type(type_id).capabilities`, `.strength` |
| #21 | UI Shell | `recruitment_cost`, `unlock_requirement`, `name`, `token_asset_path`, `tier_availability` for recruitment panel and HUD | `get_unit_type(id)`, `get_mvp_unit_type_ids()` |

---

### External Dependencies

| Dependency | Type | Constraint |
|---|---|---|
| **Static unit type source asset** | Authoring artifact | Format TBD in same ADR as Map Data (#4) and Faction Data (#2). Authored by design team; committed to version control. |
| **Art Bible (`design/art/art-bible.md` §5)** | Design constraint | Token asset visual style (silhouette clarity at board scale, chunky 3D token form language) is governed by Art Bible §5. The `token_asset_path` field points to assets that must conform to these standards. |
| **Godot 4.6 core** | Engine API | `Array`, `Dictionary`, `String` types used for schema and lookup. No post-cutoff API risk — basic data structures unchanged since Godot 4.0. |
| **Economy System (#9)** | Design dependency | `recruitment_cost` values authored here are only meaningful in the context of the Gold income rate defined by Economy System (#9). The two systems must be designed in tandem during Economy System's Tier 2 GDD authoring. |
| **Settlement System (#15)** | Design dependency | `unlock_requirement.building_type` values here reference building IDs that must be defined in Settlement System (#15). The two systems must be updated in tandem when adding building-gated unit types. |

---

### Bidirectional Notation

Systems #12, #13, #14, #15, #21 must list Unit Type Data (#3) in their own Dependencies sections.

## Tuning Knobs

### Values That Are Tuning Knobs

**TK-1 — `strength` per unit type**
Default: Infantry = 3, Neutral Garrison = 5 | Safe range: 1–10

The strength values are the primary balance lever between unit types and settlement defense difficulty. The critical design constraint from F3 must be preserved when tuning: `neutral_garrison.strength / infantry.strength` must remain > 1 so that a single Infantry cannot capture a settlement alone (the intended 2-unit minimum commitment). If Infantry strength is raised to match or exceed Garrison strength, solo settlement capture becomes trivial and the strategic commitment design breaks. Tune both values together, not independently.

**TK-2 — `movement_speed` per unit type**
Default: Infantry = 1.0, Neutral Garrison = 0.0, Cavalry (future) = 2.0, Artillery (future) = 0.5, Settler (future) = 0.7, Scout (future) = 1.5 | Safe range: 0.0–3.0

Movement speed controls how fast units project force across the map in real time. Effective traversal time per cell = `1.0 / (movement_speed / traversal_cost_modifier)` seconds. Infantry at 1.0 cells/sec on a PLAINS cell (cost 1.0) crosses one cell in 1 second; on a FOREST cell (cost 2.0), 2 seconds. Across a territory of ~10–15 cells, Infantry takes 10–15 seconds on open terrain. **Hard ceiling: 3.0** — at 3.0 cells/sec, even the fastest unit takes ~5 seconds per PLAINS territory, preserving meaningful defensive windows. Values above 3.0 risk trivializing territorial defense. Values at or near 0.0 for player units halt load (I-14). All values are provisional — Unit Movement (#12) GDD must validate these against actual MVP map cell density during implementation.

**TK-3 — `recruitment_cost` per player unit type**
Default: Infantry = 10 Gold | Safe range: 5–50 (Infantry); higher ranges for specialized types

Recruitment cost determines how frequently players can add to their army and whether early unit loss is recoverable. The intent: Infantry at 10 Gold is a "recurring expense" — a few turns of income, not a full-session commitment. If Economy System (#9) sets Gold income too low relative to this cost, players cannot recover from early losses. If income is high relative to this cost, Infantry spam dominates. **Economy System (#9) must validate this value when its GDD is authored.**

**TK-4 — `token_asset_path` per unit type**
Default: `res://assets/art/tokens/[type_id]_token.png` | Safe range: any valid `res://` path to a conforming token asset

The token asset path can be updated without an art bible revision or schema version bump — swapping which file loads does not change the unit type's identity rules. The Art Bible (§5) governs what the token must look like; this field is the implementation pointer to the current asset.

---

### Values That Are NOT Tuning Knobs

- **`capabilities`** per unit type — locked to the unit type's designed role. Changing Infantry's capabilities changes what the game's foundation unit can do, with cascading effects on all downstream systems. Any capability change requires explicit design review and revisions to invariants I-6, I-7, and I-10.
- **`is_player_unit`** — the non-player sentinel for Neutral Garrison is a fixed schema constant.
- **`id`** — unit type IDs are stable cross-system anchors. Changing an `id` after any downstream system has stored it in a save file corrupts those saves.
- **`unlock_requirement` building IDs** — reference Settlement System building IDs. Changing a building ID here without updating Settlement System creates a unit type that can never be unlocked.
- **`tier_availability`** — moving a type's tier down (making it available earlier) may invalidate systems-index decisions and the MVP hypothesis. Changes require a producer review.

## Visual/Audio Requirements

Unit Type Data holds `token_asset_path` references — it defines *what file to load*, not *how to render it*. Visual implementation is owned by Globe View Rendering (#18) and Territory Entry View (#19). The constraints this system places on visual assets:

- **Token silhouette**: Each unit type must be identifiable at board scale (≈ 16–24px equivalent on globe view). Infantry, Cavalry, Artillery, and Neutral Garrison must be distinguishable by silhouette alone — not by color, which is used for faction identity. This constraint comes from Art Bible §5 and Pillar 4 (Legible Complexity).
- **Token form language**: Chunky, three-dimensional, physically weighted — consistent with the Carved Empire tactile aesthetic (Art Bible §2, shape language). Unit tokens should feel like game pieces placed on a physical board, not flat sprites.
- **Neutral Garrison distinctiveness**: The Neutral Garrison token must read as non-player-owned — visually neutral relative to all 6 faction color palettes. A greyed stone form or uncolored wood carving is the intended aesthetic direction.
- **Audio**: No direct audio output from this system. Audio Feedback (#23, Tier 1.5) will key off unit type IDs for movement, combat, and recruitment sound events. Unit type IDs authored here (`"infantry"`, `"cavalry"`, etc.) will become audio event keys — ID stability matters for audio implementation.

📌 **Asset Spec** — After the art bible is approved, run `/asset-spec system:unit-type-data` to produce per-token visual descriptions, dimensions, and generation prompts from this section.

## UI Requirements

Unit Type Data contributes data to two UI surfaces, both owned by UI Shell (#21):

**Recruitment Panel** (Tier 1 MVP):
- Displays Infantry as the sole recruitable type in Tier 1
- Shows `name` ("Infantry"), `recruitment_cost` (10 Gold), and `token_asset_path` (thumbnail)
- Grays out / hides types with `tier_availability != MVP` in Tier 1 — they are not shown, not shown as locked
- In Tier 1.5+: checks `unlock_requirement` against player's current buildings to show locked-but-visible types

**Unit HUD Token** (Tier 1 MVP):
- Displays the unit's type token in the selection panel when a unit is selected
- Shows `name` as a label
- No stat display in MVP (strength and movement_speed are not shown to players directly — they are felt through gameplay, not read from a panel)

📌 **UX Flag — Unit Type Data**: This system has UI requirements. In Phase 4 (Pre-Production), run `/ux-design` to create a UX spec for the Recruitment Panel and Unit HUD Token before writing epics. Stories that reference recruitment UI should cite `design/ux/recruitment-panel.md`, not this GDD directly.

## Acceptance Criteria

All criteria map to unit tests in `tests/unit/unit_type_data/`. Each criterion is independently verifiable without any other game system running.

---

### Load Path

**AC-1 — Valid roster loads successfully.**
Given: a valid source file with Infantry and Neutral Garrison (plus any non-MVP types), all invariants passing.
When: `load_unit_types(source)` is called.
Then: `is_loaded()` returns `true`; no error is logged; `get_all_unit_type_ids()` returns an array of length ≥ 2.

**AC-2 — Infantry data spot-check.**
Given: system is LOADED.
When: `get_unit_type("infantry")` is called.
Then: result is non-null; `result.is_player_unit == true`; `result.strength == 3`; `result.movement_speed == 1.0`; `result.recruitment_cost == 10`; result.capabilities contains all five values (COMBAT, CLAIM, GATHER, BUILD, SCOUT); `result.tier_availability == MVP`.

**AC-3 — Neutral Garrison data spot-check.**
Given: system is LOADED.
When: `get_unit_type("neutral_garrison")` is called.
Then: result is non-null; `result.is_player_unit == false`; `result.strength == 5`; `result.movement_speed == 0.0`; `result.recruitment_cost == -1`; result.capabilities contains only COMBAT (length == 1); `result.tier_availability == MVP`.

**AC-4 — MVP unit type list contains exactly Infantry and Neutral Garrison.**
Given: system is LOADED with the standard 6-entry roster.
When: `get_mvp_unit_type_ids()` is called.
Then: result contains exactly `["infantry", "neutral_garrison"]` (alphabetical); length == 2.

**AC-5 — Player unit list excludes Neutral Garrison.**
Given: system is LOADED.
When: `get_all_player_unit_type_ids()` is called.
Then: result does NOT contain `"neutral_garrison"`; all returned IDs have `is_player_unit == true`; result is alphabetically ordered.

---

### Invariant Failures

**AC-6 — I-1: Missing "infantry" halts load.**
Given: source file is missing the `"infantry"` entry.
When: `load_unit_types(source)` is called.
Then: returns `false`; `is_loaded()` returns `false`; error log contains `"I-1"` and `"infantry"`.

**AC-7 — I-2: Missing "neutral_garrison" halts load.**
Given: source file is missing the `"neutral_garrison"` entry.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-2"` and `"neutral_garrison"`.

**AC-8 — I-3: Duplicate ID halts load.**
Given: source has two entries with `id == "infantry"`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-3"` and `"infantry"`.

**AC-9 — I-5: Wrong non-player entry halts load.**
Given: source has `neutral_garrison.id` renamed to `"garrison"`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-5"`.

**AC-10 — I-7: Neutral Garrison with extra capability halts load.**
Given: `neutral_garrison.capabilities = {COMBAT, CLAIM}`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-7"` and `"neutral_garrison"`.

**AC-11 — I-8: Neutral Garrison with non-zero movement_speed halts load.**
Given: `neutral_garrison.movement_speed = 1.0`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-8"` and `"neutral_garrison"`.

**AC-12 — I-9: Neutral Garrison with non-sentinel recruitment_cost halts load.**
Given: `neutral_garrison.recruitment_cost = 0`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-9"` and `"neutral_garrison"`.

**AC-13 — I-10: Infantry missing a capability halts load.**
Given: `infantry.capabilities = {COMBAT, CLAIM, GATHER, BUILD}` (SCOUT missing).
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-10"`, `"infantry"`, and `"SCOUT"`.

**AC-14 — I-12: movement_speed > 3.0 halts load.**
Given: a unit type with `movement_speed = 4.0`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-12"` and the offending unit type ID.

**AC-15 — I-17: MVP type with non-empty unlock_requirement halts load.**
Given: `infantry.unlock_requirement = {"barracks", 1}`.
When: `load_unit_types(source)` is called.
Then: returns `false`; error log contains `"I-17"` and `"infantry"`.

---

### Query API Edge Cases

**AC-16 — NOT_LOADED queries return safe defaults without crashing.**
Given: system is in `NOT_LOADED` state.
When: `get_unit_type("infantry")`, `get_all_unit_type_ids()`, `get_mvp_unit_type_ids()`, `is_player_unit("infantry")` are each called.
Then: each returns `null` / `[]` / `[]` / `false` respectively; each emits exactly one error log entry; no crash.

**AC-17 — Unknown ID returns null with one error logged.**
Given: system is LOADED.
When: `get_unit_type("siege_engine")` is called.
Then: returns `null`; exactly one error log entry is emitted.

**AC-18 — `is_player_unit` with unknown ID returns false with one error logged.**
Given: system is LOADED.
When: `is_player_unit("siege_engine")` is called.
Then: returns `false`; exactly one error log entry is emitted; no crash.

---

### Formula Verification

**AC-19 — F3 settlement capture threshold holds.**
Given: system is LOADED with standard Infantry (strength=3) and Neutral Garrison (strength=5).
When: `ceil(get_unit_type("neutral_garrison").strength / get_unit_type("infantry").strength)` is computed.
Then: result == 2 — confirming the 2-unit minimum commitment design intent is preserved by the authored values.

---

### Immutability and State Machine

**AC-20 — Write attempt in LOADED state is rejected.**
Given: system is LOADED.
When: any mutation of a `UnitTypeData` field is attempted.
Then: write is silently rejected; error logged; the original value is unchanged when re-queried.

**AC-21 — Match end transitions system to NOT_LOADED.**
Given: system is LOADED.
When: the match-end / session-reset event is received.
Then: `is_loaded()` returns `false`; `get_unit_type("infantry")` returns `null`; `get_all_unit_type_ids()` returns `[]`.

---

### Extensibility

**AC-22 — Pre-defined future type is present in full list but absent from MVP list.**
Given: system is LOADED with standard 6-entry roster including Cavalry (TIER_1_5).
When: `get_all_unit_type_ids()` and `get_mvp_unit_type_ids()` are called.
Then: `get_all_unit_type_ids()` contains `"cavalry"`; `get_mvp_unit_type_ids()` does NOT contain `"cavalry"`.

## Cross-References

| Reference | Relevance |
|---|---|
| `design/gdd/map-data.md` — #4 Map Data System | Sibling Foundation system: same 2-state machine, same halt-on-failure invariant pattern, same "loaded once, immutable" contract. Storage format ADR will be shared across all three Foundation data systems. |
| `design/gdd/faction-data.md` — #2 Faction Data System | Sibling Foundation system: `is_player_unit` flag mirrors `is_player_faction` discriminator pattern. Non-player sentinel design (Neutral Garrison / neutral faction) are parallel patterns. |
| `design/art/art-bible.md` §5 (Character Design Direction) | Authority for unit token visual style: silhouette clarity, chunky 3D form language, Neutral Garrison aesthetic neutrality. |
| `design/gdd/game-concept.md` — Pillar 2 (Every Strategic Move Has Weight) | The multi-unit minimum for settlement capture (F3) is the direct implementation of this pillar for unit commitment decisions. |
| `design/gdd/game-concept.md` — Pillar 4 (Legible Complexity) | Token silhouette distinctiveness requirement and the `tier_availability` filtered API both serve this pillar — players see only what is available to them. |

## Open Questions

1. **Storage format (shared with Map Data and Faction Data):** What file format holds unit type data — JSON, GDScript Resource (`.tres`), or binary? This decision belongs in a shared ADR that covers all three Foundation data systems. All three will block implementation until it is resolved. Recommended: author this as the first ADR when implementation begins.

2. **MVP scope revision — Infantry recruitment requires a resource:** This GDD established that Infantry can be recruited by spending Gold (MVP scope). This directly contradicts the original CD-SYSTEMS gate decision: *"Economy depth — fixed-roster skirmish in MVP (no unit production, no resource economy)."* A minimal single-resource economy (Gold per territory per turn) is now implied by MVP. **Action required:** The Producer should revisit PR-SCOPE with this updated scope, and the systems index MVP hypothesis statement should be updated before Economy System (#9) GDD authoring begins. Economy System may need to move from Vertical Slice to a minimal MVP variant.

3. **attack / defense split at Tier 1.5:** The current schema uses a single symmetric `strength` field. Tier 1.5 introduces Cavalry and Scout — faster, flanking unit types — which may benefit from differentiated attack and defense values (e.g., Cavalry: high attack, low defense; Artillery: very high attack, very low defense; Scout: low attack, moderate defense). If the Combat System GDD for Tier 1.5 requires asymmetric combat, this GDD needs a schema version bump: `strength` splits into `attack` and `defense`, and invariants I-13 and F3 must be revised. Flag this in Combat System GDD (#14) as a known incoming requirement.

4. **Building ID registry:** `unlock_requirement.building_type` values (`"stables"`, `"arsenal"`, `"barracks"`, `"town_hall_tier_2"`) are provisional string IDs. These must be canonicalized against the Settlement System GDD (#15) when that GDD is authored. Until then, these are design-intent placeholders, not contractual IDs. Add a cross-reference check when authoring Settlement System GDD.

5. **SCOUT capability with no Tier 1 consumer:** The SCOUT capability is defined in the schema and assigned to Infantry, Cavalry, and Scout unit types — but no Tier 1 system reads this flag. It is defined for forward-compatibility with a future fog-of-war or exploration range system. If that system is not introduced by Tier 2, remove SCOUT from the capability enum to reduce schema complexity. Review at Tier 1.5 planning.
