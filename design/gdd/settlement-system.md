# Settlement System

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-05-02
> **Author**: User + Agents (game-designer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight), Pillar 3 (Patience Is Rewarded, Aggression Is Viable), Pillar 5 (Ownership Feels Real)
>
> **CD Watch Items (advisory):**
> 1. `dissolve_garrison()` ordering must be enforced before `resolve_contest()` — correctness of inheritance fantasy; unit test this call order
> 2. Rendering GDD must differentiate Town Hall vs. Capturable Settlement on globe, show garrison-present indicator, and distinguish NEUTRAL_NO_GARRISON from never-settled neutral (Pillar 1 + 4 obligation)
> 3. Permanent garrison dissolution rule needs tutorialization/first-conquest tooltip — the rule is fair; the surprise would be unfair (belongs in UX/onboarding GDD)
> 4. Capital Marker as flag on TOWN_HALL (not separate object) — protect this decision; any future multi-capital proposal requires Creative Director review
> 5. Three-variant closed set — protect against fourth building type; future building type proposals must clear Creative Director gate

## Overview

The Settlement System manages the three building types that occupy territories with `settlement_present=true` in Empire Globe: the **Town Hall** (a player's starting building, `capturable=false`), the **Capital Marker** (the `is_capital=true` overlay property that marks a territory as a capital, consumed by Win Condition Tracker), and the **Capturable Settlement** (a neutral-held building defended by a garrison, conquerable through combat). These three variants are a closed set — no other settlement types exist in MVP.

At match initialization, Settlement System reads the territory roster from Map Data and assigns each territory with a settlement its variant, registers garrison units for every Capturable Settlement via Game Session Lifecycle, and populates the internal `SettlementRecord` table that downstream systems query. It subscribes to `ownership_changed` from Territory State to keep settlement ownership current. It does not call write methods on Territory State or Combat System — it is a data owner and read API provider, updated reactively.

From the player's perspective: settlements are the strategic objectives that make some territories worth fighting for and others worth holding at cost. A neutral territory without a settlement is a buffer zone — useful for borders, uncompelling as a destination. A territory with a Capturable Settlement has a garrison to prove its value and requires committed force to take. A Capital is the only territory whose loss can end the game. Settlement System is what separates "I control territory" from "I control *something.*" It answers the question a player asks when their eye lands on an unfamiliar territory on the globe: *what is that place worth?*

## Player Fantasy

Every settlement on the globe was there before you arrived. The Capturable Settlements have garrisons that have stood since the match began — defenders placed not by any player, but by the world itself. To assault one is not to create something new; it is to inherit something old.

The player's emotional relationship to settlements is one of **stewardship**, not collection. Taking a Capturable Settlement means choosing to be responsible for it — maintaining the occupation that keeps it yours, feeling the weight of the garrison you spent to claim it. Empty territory is a buffer; a settlement is a commitment.

The Town Hall anchors this feeling. It is the first settlement, the original responsibility — the one that was yours from the first second of the match. When an opponent's units press toward it, the globe contracts. Not because you are losing points, but because the thing that made this empire *yours* is being threatened. The Town Hall's loss is the loss of authorship: the acknowledgment that the empire was never really yours.

The Capital Marker transforms that weight into visible stakes. A capital is a settlement the whole table can see is special — the single territory whose loss ends the game. Holding your capital means holding the thread the entire map hangs from.

The Settlement System's fantasy is ultimately about **legible consequence**: why some territories matter more than others, why some fights are worth having, why some losses sting beyond the unit count. Settlements are not rewards. They are burdens you chose to carry — and the measure of an empire is which burdens it carried longest.

## Detailed Design

### Core Rules

**SR-1 — Settlement Assignment at Match Initialization**

Settlement System initializes after Territory State is populated and Game Session Lifecycle completes unit registration. Order of operations:

1. Assert `NOT_INITIALIZED` state. If already initialized, log error and abort.
2. Query Territory State for all territory IDs. For each territory where `settlement_present == true`:
   - `is_capital == true` AND owner is a player faction → variant `TOWN_HALL`. `capturable = false`, `is_capital = true`, `owner_faction_id = player's faction_id`.
   - `is_capital == false` AND `owner_faction_id == NEUTRAL_FACTION_ID` → variant `CAPTURABLE`. `capturable = true`, `is_capital = false`, `garrison_unit_ids = []` (filled in SR-3).
   - Any other combination (e.g., `is_capital == true` with neutral owner, or `is_capital == false` with player owner) is a fatal configuration error — log and halt initialization.
3. For territories where `settlement_present == false`: skip; no SettlementRecord is created.
4. Register garrison units for all CAPTURABLE settlements (SR-3).
5. Run initialization invariants (INV-SS-1 through INV-SS-5). Halt on any failure.
6. Transition to `INITIALIZED`. Emit `settlement_system_initialized(records: Array[SettlementRecord])`.

**SR-2 — Settlement variants are a closed set**

Three variants exist: `TOWN_HALL`, `CAPTURABLE`, and `CAPITAL_MARKER` (enum reserved, unused in MVP — for future territories that are capitals without a physical building). A SettlementRecord's variant never changes after initialization. No territory holds more than one SettlementRecord.

**SR-3 — Capturable Settlement garrison**

Each Capturable Settlement receives exactly **1 neutral_garrison unit** at initialization (`GARRISON_SIZE = 1`; `neutral_garrison.strength = 5`). The unit is registered with Game Session Lifecycle under `NEUTRAL_FACTION_ID` and the settlement's `territory_id`. The returned `unit_id` is stored in `garrison_unit_ids[0]`. Total defender strength at match start: 5. Minimum attacker count to win: `ceil(5/3) = 2` Infantry (Combat System F3).

**SR-4 — Town Hall: properties and capturable=false enforcement**

Immutable properties set at initialization:
- `variant = TOWN_HALL`, `capturable = false`, `is_capital = true`
- `owner_faction_id` = owning player's faction (updated reactively via `ownership_changed` if the territory is conquered)

Enforcement: `get_garrison_units(territory_id)` returns `[]` for Town Hall territories — no garrison, no assault prompt. Town Hall territories are evaluated by Territory Claiming as a standard PvP attack on a SECURED territory (C.5 row 3 — "Attack Territory"), not as "Assault Settlement."

If the attacker wins PvP combat on a Town Hall territory: Territory State emits `ownership_changed` and `capital_conquered`. Win Condition Tracker receives `capital_conquered` and ends the match. Settlement System receives `ownership_changed` and updates `owner_faction_id` — this is a reactive record update; the match ends simultaneously. The Town Hall SettlementRecord is not destroyed; it persists with the new owner for post-match state.

**SR-5 — Capital Marker designation**

Capital Marker is the `is_capital = true` flag on a TOWN_HALL SettlementRecord. There is no separate CAPITAL_MARKER SettlementRecord in MVP. The flag is derived at initialization from Map Data's `territory.is_capital` field (cached by Territory State) and is immutable for the match duration.

Win Condition Tracker reads capital status directly from Territory State (`is_capital(territory_id) → bool`) and subscribes to `capital_conquered` from Territory State. Settlement System is not in that signal chain.

**SR-6 — Garrison dissolution on successful assault**

When Territory Claiming receives a CombatResult where the attacker wins a garrison assault, it calls operations in this order:

1. `Settlement_System.dissolve_garrison(territory_id)` — Settlement System sets `garrison_dissolved = true`, clears `garrison_unit_ids = []`, emits `garrison_dissolved(territory_id)`.
2. `Territory_State.resolve_contest(territory_id, winner_faction_id)` — Territory State emits `ownership_changed`.
3. Settlement System receives `ownership_changed`, updates `owner_faction_id`. `garrison_dissolved` is already `true`; no double-dissolution.

Order is non-negotiable: `dissolve_garrison` fires before `resolve_contest`. Any system reading garrison state in an `ownership_changed` handler must see an already-dissolved garrison.

`dissolve_garrison(territory_id)` is idempotent: calling it on an already-dissolved settlement logs a warning and returns without error.

**SR-7 — Garrison survives when defender wins**

If the attacker loses a garrison assault (attacker_total_str ≤ defender_total_str per Combat System CR-5): Territory Claiming does not call `dissolve_garrison`. Garrison remains fully registered. `garrison_unit_ids` is unchanged. The territory remains in `NEUTRAL_GARRISONED` state.

**SR-8 — Re-capture after conquest**

A conquered Capturable Settlement (now owned by a player faction, garrison dissolved) can be contested by the opposing player via standard PvP territorial attack. The garrison is not reinstated — `garrison_dissolved = true` is permanent. Re-capture is evaluated as a PvP territorial contest, not a garrison assault (`get_garrison_units` returns `[]`; Territory Claiming routes to "Attack Territory" prompt, not "Assault Settlement"). After re-capture, `owner_faction_id` updates reactively.

**SR-9 — Occupation rule interaction**

Capturable Settlements follow the same occupation rule as all claimed territories (enforced by Territory Claiming). If the owning faction withdraws all units past the revert threshold: Territory Claiming calls `relinquish_territory` → Territory State emits `ownership_changed(…, old_faction, "neutral", NEUTRAL)` → Settlement System sets `owner_faction_id = "neutral"`. Garrison is NOT reinstated (`garrison_dissolved` remains `true`). The territory is now neutral with a settlement marker but no garrison — subsequent entry is treated as an unclaimed territory ("Claim Territory" prompt, no assault).

**SR-10 — One settlement per territory; mutual exclusion**

Each territory holds at most one SettlementRecord. A TOWN_HALL and a CAPTURABLE settlement cannot coexist on the same territory (enforced by SR-1's mutually exclusive predicates). A territory with `settlement_present == false` has no SettlementRecord and is not tracked by Settlement System.

---

**Initialization Invariants:**

| ID | Invariant |
|---|---|
| INV-SS-1 | Exactly 1 TOWN_HALL record per player (2 total in MVP 2-player match) |
| INV-SS-2 | Every CAPTURABLE SettlementRecord has `garrison_unit_ids.size() == 1` after SR-3 |
| INV-SS-3 | Every `territory_id` in `_records` matches a territory in Territory State with `settlement_present == true` |
| INV-SS-4 | No two SettlementRecords share the same `territory_id` |
| INV-SS-5 | All TOWN_HALL records have `owner_faction_id` matching a valid player faction (not `"neutral"`) |

---

### States and Transitions

**System state machine:**

```
NOT_INITIALIZED ──initialize_match()──→ INITIALIZED
INITIALIZED     ──reset_match()────────→ NOT_INITIALIZED
```

All read methods called in `NOT_INITIALIZED` state return safe defaults (`null` / `[]` / `false`) and emit one warning log. `reset_match()` clears all records, emits `settlement_system_cleared`.

**SettlementRecord states — TOWN_HALL:**

| State | Condition |
|---|---|
| `PLAYER_OWNED` | `owner_faction_id` = original owning player |
| `CONQUERED` | `owner_faction_id` = opposing player (transient — match ends when this is reached via `capital_conquered`) |

**SettlementRecord states — CAPTURABLE:**

| State | `owner_faction_id` | `garrison_dissolved` |
|---|---|---|
| `NEUTRAL_GARRISONED` | `"neutral"` | `false` |
| `PLAYER_OWNED` | player faction_id | `true` |
| `NEUTRAL_NO_GARRISON` | `"neutral"` | `true` |

**Capturable transition table:**

| From | Trigger | Condition | To | Action |
|---|---|---|---|---|
| `NEUTRAL_GARRISONED` | `dissolve_garrison()` then `ownership_changed` | Attacker wins assault | `PLAYER_OWNED` | Set `garrison_dissolved=true`, `garrison_unit_ids=[]`, update `owner_faction_id`; emit `garrison_dissolved` |
| `NEUTRAL_GARRISONED` | `ownership_changed` | Defender wins assault (owner unchanged) | `NEUTRAL_GARRISONED` | No change |
| `PLAYER_OWNED` | `ownership_changed` | PvP attacker wins | `PLAYER_OWNED` (new owner) | Update `owner_faction_id` |
| `PLAYER_OWNED` | `ownership_changed` | Occupation rule revert → `"neutral"` | `NEUTRAL_NO_GARRISON` | Set `owner_faction_id = "neutral"` |
| `NEUTRAL_NO_GARRISON` | `ownership_changed` | Player claims (no garrison — direct SECURED) | `PLAYER_OWNED` | Set `owner_faction_id = new_owner` |
| Any | `reset_match()` | Match end/reset | (record destroyed) | Clear all records; emit `settlement_system_cleared` |

---

### Interactions with Other Systems

| System | Data IN to Settlement System | Data OUT from Settlement System | Interface owner |
|---|---|---|---|
| **Map Data (#4)** | Indirectly via Territory State — `settlement_present`, `is_capital` per territory at init | None | Territory State intermediates; Settlement System never calls Map Data at runtime |
| **Game Session Lifecycle (#1)** | `match_started` signal (triggers init); `match_cancelled` signal (teardown) | Reads garrison unit_ids at init via `get_garrison_unit_ids_for_territory(territory_id) → Array[int]` *(G-1 addendum — this method must be added to GSL GDD)* | Game Session Lifecycle owns the unit registry; Settlement System is a read caller at init |
| **Territory State (#8)** | Subscribes to `ownership_changed(territory_id, old_owner, new_owner, new_status)` — updates `owner_faction_id` reactively | None — Settlement System has no write access to Territory State | Territory State owns signal and Read API |
| **Territory Claiming (#13)** | `dissolve_garrison(territory_id: String)` write call (attacker-wins path); `get_garrison_units(territory_id) → Array[int]` read call (build defender_ids for assault) | Both APIs owned by Settlement System; Territory Claiming is the caller | *(G-2 addendum — Territory Claiming GDD must document `dissolve_garrison` as a downstream call with required call order: dissolve before resolve_contest)* |
| **Win Condition Tracker (#16)** | None | None — Win Condition Tracker reads `is_capital` directly from Territory State; Settlement System is not in the capital-loss signal chain | Territory State intermediates |
| **Combat System (#14)** | None — two-hop: Territory Claiming calls `get_garrison_units` and passes result as `defender_ids`. Combat System never calls Settlement System directly. | None | Territory Claiming is the intermediary |
| **UI Shell (#21)** | None | `get_settlement_record(territory_id) → SettlementRecord` — returns the full record for building display and settlement info; returns `null` if no settlement exists in that territory | Settlement System owns this read API |

**SettlementRecord struct:**

| Field | Type | Mutates? | Notes |
|---|---|---|---|
| `territory_id` | `String` | Never | FK into Map Data territory roster |
| `variant` | `SettlementVariant` enum | Never | `TOWN_HALL=0`, `CAPTURABLE=1`, `CAPITAL_MARKER=2` (reserved, unused in MVP) |
| `owner_faction_id` | `String` | Yes | Updated via `ownership_changed`; sentinel: `"neutral"` |
| `capturable` | `bool` | Never | `false` for TOWN_HALL; `true` for CAPTURABLE |
| `is_capital` | `bool` | Never | `true` for TOWN_HALL records on capital territories; `false` for CAPTURABLE |
| `garrison_unit_ids` | `Array[int]` | Yes | Active garrison unit_ids; empty after dissolution or for TOWN_HALL |
| `garrison_dissolved` | `bool` | Once (false→true) | Permanent after first conquest; disambiguates "never had garrison" from "garrison dissolved" |

**`get_garrison_units(territory_id: String) → Array[int]`:** Returns a copy of `garrison_unit_ids` for active CAPTURABLE settlements; returns `[]` for TOWN_HALL, dissolved CAPTURABLE, unknown territory_id, or when system is NOT_INITIALIZED. Never returns null.

**New GDD addenda:**
- **G-1 (Game Session Lifecycle)**: Add `get_garrison_unit_ids_for_territory(territory_id: String) → Array[int]` to GSL's Read API — called by Settlement System at init to retrieve pre-registered garrison unit_ids.
- **G-2 (Territory Claiming)**: Document `dissolve_garrison(territory_id)` as a downstream call Settlement System exposes; state required call order (dissolve before resolve_contest).

## Formulas

**F-SS-1 — Garrison Defender Strength**

```
GARRISON_DEFENDER_STRENGTH = GARRISON_SIZE × neutral_garrison.strength
```

| Variable | Value | Range | Source |
|---|---|---|---|
| `GARRISON_SIZE` | 1 | 1–3 (tuning knob TK-1) | Settlement System |
| `neutral_garrison.strength` | 5 | Fixed | Unit Type Data GDD (locked) |
| **Output** | **5** | 5–15 | — |

Expected value in MVP: **5** (GARRISON_SIZE=1 × strength=5).

Example — standard garrison assault:
- `GARRISON_DEFENDER_STRENGTH = 1 × 5 = 5`

---

**Combat System formula references (owned by Combat System, not Settlement System):**

Settlement System produces `GARRISON_DEFENDER_STRENGTH` as the `defender_total_str` input to Combat System's resolution functions. The win/loss formulas live in Combat System GDD Section D:

- **F1** (winner): `attacker_total_str > defender_total_str` → attacker wins; tie → defender wins
- **F2** (group strength): `Σ unit.strength` for all units in the group
- **F3** (attacker losses): `clamp(floor(defender_total_str / infantry.strength), 1, attacker_count - 1)`

**Example — minimum viable assault (2 Infantry vs. 1 neutral_garrison):**

| Variable | Value | Source |
|---|---|---|
| `attacker_total_str` | 2 × 3 = **6** | F2, infantry.strength=3 |
| `defender_total_str` | 1 × 5 = **5** | F-SS-1 |
| Winner | 6 > 5 → **attacker wins** | F1 |
| Attacker losses | `clamp(floor(5/3), 1, 2−1) = clamp(1, 1, 1) = **1**` | F3 |
| Attacker survivors | 2 − 1 = **1 Infantry** | — |

The 2-Infantry minimum falls out of F1 + F-SS-1 together: `(2 × 3 = 6) > 5 = true`. With 1 Infantry: `(1 × 3 = 3) > 5 = false` → defender wins.

## Edge Cases

**EC-SS-1 — `get_garrison_units()` called before initialization**
System is in `NOT_INITIALIZED` state. Returns `[]`. Logs one warning: `"get_garrison_units called before Settlement System initialized"`. Does not throw.

**EC-SS-2 — `get_garrison_units()` called for a territory with no SettlementRecord**
The territory exists in Map Data but has `settlement_present == false` (no settlement). Returns `[]`. Logs one warning: `"get_garrison_units: no SettlementRecord for territory [id]"`. This is a caller contract violation — Territory Claiming should only call `get_garrison_units` for territories it has already evaluated as having a settlement. The warning is the diagnostic.

**EC-SS-3 — `dissolve_garrison()` called on an already-dissolved settlement**
`garrison_dissolved == true`. Logs one warning: `"dissolve_garrison called on already-dissolved garrison in territory [id]"`. No-op. Does not re-emit `garrison_dissolved`. Does not error. This protects against duplicate calls if Territory Claiming retries after a transient failure.

**EC-SS-4 — `dissolve_garrison()` called on a TOWN_HALL territory**
`record.variant == TOWN_HALL`. Logs one error: `"dissolve_garrison called on non-CAPTURABLE settlement in territory [id] (variant: TOWN_HALL)"`. No-op. Does not set `garrison_dissolved`. The Town Hall is never "dissolved."

**EC-SS-5 — `ownership_changed` received for a territory with no SettlementRecord**
Most territories have no settlement. Settlement System returns immediately with no action. This is the common case, not an error.

**EC-SS-6 — `ownership_changed` received for a TOWN_HALL territory**
`capturable == false` implies Territory State should never emit `ownership_changed` for this territory via the normal claim/contest flow. If the signal arrives (upstream invariant violation), Settlement System logs one warning: `"ownership_changed received for TOWN_HALL territory [id] — capturable=false territories should not change ownership via normal claim flow"`. Updates `owner_faction_id` defensively to keep local state in sync with Territory State. Does not dissolve garrison (TOWN_HALL has none). The log is the diagnostic for the upstream bug.

**EC-SS-7 — Garrison unit deregistration from Game Session Lifecycle after conquest**
`dissolve_garrison()` clears `garrison_unit_ids = []` in Settlement System's local state. The garrison unit_ids still exist in Game Session Lifecycle's unit registry until explicitly deregistered. Deregistration responsibility: Combat System returns a `CombatResult` with `defender_eliminated = [unit_id]`. Territory Claiming is responsible for calling Game Session Lifecycle's `deregister_unit(unit_id)` for each eliminated unit after receiving the CombatResult — this is the same cleanup path used for all eliminated units, not garrison-specific. Settlement System does NOT call `deregister_unit` directly. If Territory Claiming fails to deregister (e.g., transient error), the stale unit_id persists in GSL's registry but not in Settlement System's state — they diverge. This is a G-3 gap: GSL's deregistration API must be confirmed before implementation. Divergence is detectable by auditing GSL's unit count vs. Settlement System's garrison records at match end.

**EC-SS-8 — Claim attempt on `NEUTRAL_NO_GARRISON` settlement territory**
The settlement has `garrison_dissolved == true` and `owner_faction_id == "neutral"`. `get_garrison_units()` returns `[]`. Territory Claiming evaluates this as a no-garrison neutral territory → shows "Claim Territory" prompt, not "Assault Settlement." Player claims with standard claim rules (no combat required). On claim, Territory State emits `ownership_changed`. Settlement System updates `owner_faction_id`. Garrison is NOT reinstated. The settlement marker remains visible (CAPTURABLE SettlementRecord exists with `garrison_dissolved == true`).

**EC-SS-9 — Match reset while garrison assault is in progress**
`reset_match()` is called while Territory State has a territory in CONTESTED state (assault in flight). Settlement System clears all `_records` immediately, emits `settlement_system_cleared`, transitions to `NOT_INITIALIZED`. Any subsequent `dissolve_garrison(territory_id)` or `ownership_changed` signals arriving after `reset_match()` find no matching SettlementRecord and return no-op with a warning log. No partial state is committed. Territory Claiming's in-flight resolution is responsible for handling the cleared state; the match cleanup path must call `reset_match()` in an order that does not leave Territory Claiming expecting a valid Settlement System state.

## Dependencies

**Upstream (Settlement System depends on these):**

| System | What Settlement System needs | GDD |
|---|---|---|
| **Map Data (#4)** | `territory.settlement_present`, `territory.is_capital` per territory (accessed indirectly via Territory State's cached TerritoryRecord at init) | design/gdd/map-data.md |
| **Game Session Lifecycle (#1)** | `match_started` / `match_cancelled` signals; `get_garrison_unit_ids_for_territory(territory_id) → Array[int]` (G-1 addendum — not yet in GSL GDD) | design/gdd/game-session-lifecycle.md |
| **Territory State (#8)** | `ownership_changed(territory_id, old_owner, new_owner, new_status)` signal; territory Read API for `settlement_present` and `is_capital` at init | design/gdd/territory-state-system.md |
| **Unit Type Data (#3)** | `neutral_garrison` unit type definition; `neutral_garrison.strength = 5` (locked) | design/gdd/unit-type-data.md |
| **Faction Data (#2)** | `NEUTRAL_FACTION_ID` sentinel; player faction ID validation at init | design/gdd/faction-data.md |

**Downstream (these depend on Settlement System):**

| System | What it needs from Settlement System | GDD |
|---|---|---|
| **Territory Claiming (#13)** | `get_garrison_units(territory_id) → Array[int]` (build defender_ids for garrison assault; evaluate whether territory has active garrison); `dissolve_garrison(territory_id)` (attacker-wins post-combat cleanup) | design/gdd/territory-claiming.md |
| **Win Condition Tracker (#16)** | `is_capital` flag on SettlementRecord (via `get_settlement_record()`) — or indirectly via Territory State's `is_capital(territory_id)` | design/gdd/win-condition-tracker.md *(not yet authored)* |
| **UI Shell / Globe View (#18, #21)** | `get_settlement_record(territory_id) → SettlementRecord` (building display, garrison strength indicator); `garrison_dissolved(territory_id)` signal (remove garrison marker from globe) | design/gdd/ui-shell.md, design/gdd/globe-view.md *(not yet authored)* |

**Pending GDD addenda (required before implementation):**

| ID | System | Required change |
|---|---|---|
| G-1 | Game Session Lifecycle (#1) | Add `get_garrison_unit_ids_for_territory(territory_id: String) → Array[int]` to GSL Read API |
| G-2 | Territory Claiming (#13) | Document `dissolve_garrison(territory_id)` as a downstream call; state required call order (dissolve before resolve_contest) |
| G-3 | Game Session Lifecycle (#1) | Confirm garrison unit deregistration path after Combat System returns CombatResult (Territory Claiming calls `deregister_unit(unit_id)` per EC-SS-7) |

## Tuning Knobs

**TK-SS-1 — `GARRISON_SIZE`**

| Property | Value |
|---|---|
| Default | 1 |
| Safe range | 1–3 |
| Unit | integer (number of neutral_garrison units per Capturable Settlement) |
| Gameplay effect | Controls garrison assault difficulty and early-game settlement accessibility |

Behavior at extremes:
- **= 1** (default): Defender strength = 5. 2-Infantry minimum to capture. Accessible from turn 1 with starting force. Loss: 1 attacker.
- **= 2**: Defender strength = 10. 4-Infantry minimum to capture. Requires a dedicated assault force; not achievable with starting 3 Infantry without reinforcement.
- **= 3**: Defender strength = 15. 6-Infantry minimum. Settlements become late-game targets; no early expansion through settlement capture.

Impact on dependent formulas: `GARRISON_DEFENDER_STRENGTH = GARRISON_SIZE × 5`. Combat System F3 attacker losses scale as `floor((GARRISON_SIZE × 5) / 3)`, clamped. Minimum viable attacker count grows roughly as `ceil(GARRISON_SIZE × 5 / 3) + 1` (to ensure attacker total > defender total and satisfy INV-COMBAT-01).

> **Note:** `neutral_garrison.strength = 5` is a locked value owned by Unit Type Data GDD. GARRISON_SIZE multiplies it. To change the per-unit strength of garrison defenders, update Unit Type Data — not this knob.

## Visual/Audio Requirements

**Visual:**

**V-SS-1 — Settlement tokens on the globe**
Each territory with a SettlementRecord displays a building token on the 3D globe surface. Tokens must be readable at globe zoom (no fine detail required at full zoom-out; readable at territory-entry distance). Three visual variants:
- **Town Hall**: Largest token; player faction color overlay; unique silhouette distinguishable from Capturable Settlement at a glance. One per player on the globe.
- **Capturable Settlement (NEUTRAL_GARRISONED)**: Neutral palette token; includes garrison strength indicator (numeric badge showing `neutral_garrison.strength × GARRISON_SIZE` = 5 in MVP). Indicator must be legible without zooming into territory.
- **Capturable Settlement (NEUTRAL_NO_GARRISON)**: Same building silhouette as NEUTRAL_GARRISONED but garrison badge removed; neutral palette. Visually distinct from NEUTRAL_GARRISONED state so players can identify "garrison already defeated" territories at a glance.
- **Capturable Settlement (PLAYER_OWNED)**: Same building silhouette; player faction color overlay; no garrison badge.

**V-SS-2 — Garrison dissolved animation**
When `garrison_dissolved(territory_id)` fires: the garrison badge on the Capturable Settlement token fades out or collapses (≤300ms). The building token immediately shifts from neutral palette to the conquering player's faction color. No screen-clearing effect — the animation must not obscure ongoing globe interaction.

**V-SS-3 — Town Hall threatened indicator**
When opponent's units enter a territory adjacent to a Town Hall territory: display a subtle warning pulse on the Town Hall token (color or icon pulse). This is a visual affordance for Pillar 3 (patience / threat awareness), not a mechanical change. The pulse is owned by UI Shell, triggered by Settlement System's `get_settlement_record()` API — UI Shell queries settlement type to determine whether to apply the "capital at risk" visual.

**V-SS-4 — Settlement info on territory inspect**
When the player taps/clicks a territory: Territory Entry View calls `get_settlement_record(territory_id)`. If non-null: display settlement name, variant, owner faction, and (for CAPTURABLE with active garrison) garrison strength. Display must work at both web mouse and touch input sizes — no hover-only states.

**Audio:**

**A-SS-1 — Garrison assault initiated**
Distinct audio cue from standard PvP combat initiation — "stone gate closing" or "horn call" character. Plays when the player confirms the assault prompt (not at the moment of combat resolution).

**A-SS-2 — Garrison assault: attacker wins**
"Settlement captured" sound — heavier and more deliberate than unit combat victory. Suggests inheritance, not celebration. Consistent with the Player Fantasy (stewardship, not triumph). Short (≤1s stinger).

**A-SS-3 — Garrison assault: defender wins**
"Repelled" sound — attacker's units retreating. Distinct from settlement-capture. Short (≤0.5s).

**A-SS-4 — Town Hall threatened**
Low-stakes warning tone (not alarm-level) when opponent's units enter an adjacent territory. Plays once per approach event — not on a loop. Volume consistent with other notification sounds (does not dominate ambient audio).

**A-SS-5 — Capital conquered**
This event is owned by Win Condition Tracker (match-ending signal). Settlement System does not own the capital-conquered audio. Settlement System's garrison-dissolved audio (A-SS-2) does NOT play on capital conquest — Win Condition Tracker owns the match-end audio, which supersedes all other audio cues.

## UI Requirements

**UI-SS-1 — Globe building token (Globe View)**

Globe View queries `get_settlement_record(territory_id)` for each territory when rendering the globe. If non-null: render the appropriate building token (variant + state, per V-SS-1). Building tokens must update reactively when:
- `garrison_dissolved(territory_id)` fires → remove garrison badge, shift to faction color
- `ownership_changed` propagates → update faction color overlay on token

Tokens must not require a full globe re-render on ownership change — only the affected territory's token updates.

**UI-SS-2 — Territory inspect panel (Territory Entry View / Globe tap)**

When the player selects a territory, Territory Entry View calls `get_settlement_record(territory_id)`. If the record is non-null, the inspect panel must display:
- Settlement name (e.g., "Settlement", "Town Hall" — exact label copy TBD by writer)
- Current owner (player faction name, or "Neutral")
- For CAPTURABLE with `garrison_dissolved == false`: garrison strength value (5 in MVP at GARRISON_SIZE=1)
- For CAPTURABLE with `garrison_dissolved == true`: no garrison display (or "Garrison defeated" label)
- For TOWN_HALL: ownership only; no garrison fields displayed

If `get_settlement_record()` returns `null` (no settlement in this territory): omit settlement block from the inspect panel entirely. No placeholder or empty section.

**UI-SS-3 — "Assault Settlement" prompt vs. "Claim Territory" prompt**

Territory Claiming evaluates garrison presence via `get_garrison_units(territory_id)`. This determination drives which prompt Territory Claiming shows:
- Non-empty result: "Assault Settlement" prompt (pre-battle panel per Combat System UI-1) — shows garrison strength, attacker count, projected losses
- Empty result (no garrison or dissolved): "Claim Territory" prompt (standard occupation, no pre-battle panel)

Settlement System does not own the prompt UI. It owns the data that determines which prompt appears. The prompt routing is documented in Combat System and Territory Claiming GDDs.

**UI-SS-4 — Town Hall threatened indicator (Globe View)**

When opponent units enter a territory adjacent to the player's Town Hall territory: UI Shell / Globe View applies the "capital at risk" visual (V-SS-3 — pulse on Town Hall token). UI Shell is responsible for querying `get_settlement_record(territory_id)` to identify Town Hall territories for this adjacency check. Settlement System does not push this state — it is polled.

**UI-SS-5 — Post-conquest settlement state persistence**

After a Capturable Settlement is conquered, the settlement token must remain visible on the globe in PLAYER_OWNED state (faction color, no garrison badge). The token must NOT disappear or revert to a neutral marker — the player needs to see that they own this settlement. Settlement System's `SettlementRecord` persists through all ownership changes; Globe View queries it to render the current state.

## Acceptance Criteria

**Initialization:**

**AC-SS-INIT-1** — After `initialize_match()`, exactly 2 TOWN_HALL SettlementRecords exist (one per player faction). PASS: `count(records where variant == TOWN_HALL) == 2`. FAIL: any other count.

**AC-SS-INIT-2** — Every TOWN_HALL record has `capturable == false` and `is_capital == true`. PASS: all TOWN_HALL records meet both conditions. FAIL: any TOWN_HALL record with `capturable == true` or `is_capital == false`.

**AC-SS-INIT-3** — Every CAPTURABLE settlement has `garrison_unit_ids.size() == 1` after init. PASS: all CAPTURABLE records have exactly one unit_id. FAIL: empty `garrison_unit_ids` on any CAPTURABLE record.

**AC-SS-INIT-4** — No SettlementRecord is created for territories with `settlement_present == false`. PASS: `_records` contains no entry for a non-settlement territory. FAIL: record exists for a non-settlement territory.

**AC-SS-INIT-5** — `settlement_system_initialized` signal is emitted exactly once after a successful `initialize_match()`. PASS: signal fires once with non-empty record array. FAIL: signal fires zero or more than once.

**`get_garrison_units()` API:**

**AC-SS-GU-1** — Returns array of size 1 for an active CAPTURABLE settlement (`garrison_dissolved == false`). PASS: returned array has 1 unit_id matching the registered garrison unit. FAIL: empty array or wrong unit_id.

**AC-SS-GU-2** — Returns `[]` for a TOWN_HALL territory. PASS: empty array returned, no error thrown. FAIL: non-empty return or exception.

**AC-SS-GU-3** — Returns `[]` for a CAPTURABLE settlement with `garrison_dissolved == true`. PASS: empty array returned. FAIL: non-empty return.

**AC-SS-GU-4** — Returns `[]` for a territory with no SettlementRecord (settlement_present=false). PASS: empty array returned, warning logged. FAIL: exception thrown or non-empty return.

**AC-SS-GU-5** — Returns `[]` when system is `NOT_INITIALIZED`. PASS: empty array returned, warning logged. FAIL: exception thrown.

**Garrison assault — attacker wins:**

**AC-SS-AW-1** — After `dissolve_garrison(territory_id)`: `garrison_dissolved == true`, `garrison_unit_ids == []`, `garrison_dissolved` signal emitted once. PASS: all three conditions met. FAIL: any condition unmet.

**AC-SS-AW-2** — After `ownership_changed` (attacker wins) following `dissolve_garrison`: `owner_faction_id == attacker_faction_id`. PASS: record updated to new owner. FAIL: record still shows `"neutral"`.

**AC-SS-AW-3** — `dissolve_garrison` before `resolve_contest` ordering: any `ownership_changed` handler reading `get_garrison_units()` for the assaulted territory receives `[]`. PASS: handler receives empty array. FAIL: handler receives non-empty array (garrison not yet dissolved at time of signal).

**Garrison assault — defender wins:**

**AC-SS-DW-1** — When attacker loses, `dissolve_garrison` is NOT called. `garrison_unit_ids` is unchanged after the failed assault. PASS: garrison_unit_ids still contains the original unit_id. FAIL: array is empty or `garrison_dissolved == true`.

**TOWN_HALL invariants:**

**AC-SS-TH-1** — `get_garrison_units()` returns `[]` for a TOWN_HALL territory at all times (before and after PvP attack). PASS: always returns empty. FAIL: any non-empty return.

**AC-SS-TH-2** — `dissolve_garrison()` called on a TOWN_HALL territory: logs an error, no-op, `garrison_dissolved` signal NOT emitted. PASS: no signal, error logged, record unchanged. FAIL: signal emitted or record modified.

**Settlement state transitions:**

**AC-SS-ST-1** — After occupation rule revert: `owner_faction_id == "neutral"`, `garrison_dissolved == true` (unchanged from pre-revert). PASS: both conditions met. FAIL: garrison_dissolved reset to false or owner_faction_id incorrect.

**AC-SS-ST-2** — `NEUTRAL_NO_GARRISON` territory: `get_garrison_units()` returns `[]`. Territory Claiming routes this to "Claim Territory" prompt (no assault). PASS: empty return, claim path taken. FAIL: non-empty return or assault prompt shown.

**AC-SS-ST-3** — Re-capture of a PLAYER_OWNED Capturable Settlement: `ownership_changed` fires with new owner. `owner_faction_id` updates correctly. `garrison_dissolved` remains `true`. PASS: all conditions met. FAIL: garrison reinstated or owner incorrect.

**System lifecycle:**

**AC-SS-LC-1** — After `reset_match()`: `_records` is empty, `settlement_system_cleared` is emitted, system is `NOT_INITIALIZED`. PASS: all three conditions. FAIL: any record persists or signal not emitted.

**Edge cases:**

**AC-SS-EC-1** — `dissolve_garrison()` called twice: second call logs a warning and returns without error; `garrison_dissolved` signal NOT emitted on second call. PASS: single signal, warning logged. FAIL: signal fires twice or exception thrown.

**AC-SS-EC-2** — `get_settlement_record()` returns `null` for a territory with no settlement. Callers receiving `null` do not crash. PASS: null returned, no exception. FAIL: exception or non-null return for non-settlement territory.

## Open Questions

**OQ-SS-1 — Garrison unit deregistration ownership (BLOCKING for implementation)**
EC-SS-7 designates Territory Claiming as the caller of `deregister_unit(unit_id)` for eliminated garrison units after combat resolves. However, Game Session Lifecycle's `deregister_unit` API is not yet confirmed (G-3 gap). Who deregisters, and when exactly, must be resolved before Settlement System and Territory Claiming can be implemented. Proposed resolution: Territory Claiming calls `deregister_unit` for all units in `CombatResult.attacker_eliminated` and `CombatResult.defender_eliminated` after any combat resolution — garrison units are no different from Infantry units in this regard. Confirm or revise when GSL GDD is updated.

**OQ-SS-2 — Are garrison units visible as tokens on the globe? (BLOCKING for art/UX)**
The GDD assumes garrison strength is displayed as a numeric badge on the settlement token, not as separate unit tokens on the globe. If garrison units are rendered as individual tokens (like Infantry units), rules about unit movement, stacking, and visual representation all apply — and garrison units must be explicitly non-moveable and non-selectable. If they are purely a badge/number, no such rules apply. This decision must be made before Globe View GDD is authored.

**OQ-SS-3 — In-world name for Capturable Settlements (NON-BLOCKING)**
The system uses "Capturable Settlement" as a design term. Players see this settlement type in the territory inspect panel and assault prompt. The in-world name (e.g., "Outpost," "Fortress," "Settlement") needs to be decided by the writer before UI copy is finalized. Does not affect mechanical design.

**OQ-SS-4 — Win condition: Town Hall loss always ends game? (NON-BLOCKING for Settlement System, BLOCKING for Win Condition Tracker)**
Settlement System's SR-4 and SR-5 assume capital conquest = match end. But the exact win condition (capital loss vs. Town Hall loss vs. all territory loss) is owned by Win Condition Tracker (#16, not yet authored). If Win Condition Tracker defines a multi-stage loss condition (e.g., lose capital → reduced state, not instant loss), Settlement System's "CONQUERED state is always transient" assumption is invalidated. Resolve in Win Condition Tracker GDD before it is authored.

**OQ-SS-5 — CAPITAL_MARKER variant future scope (NON-BLOCKING)**
The CAPITAL_MARKER variant is reserved in the `SettlementVariant` enum for territories that are capitals without a physical building (settlement_tier=0, is_capital=true). This does not occur in MVP. If future map configurations support this pattern, Settlement System's initialization logic (SR-1) must be extended to handle it — currently, `is_capital=true` + `owner_faction_id=neutral` is treated as a fatal configuration error. Document as a known scope gap for post-MVP map design.
