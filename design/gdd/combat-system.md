# Combat System

> **Status**: Complete — CD-GDD-ALIGN CONCERNS (accepted) 2026-05-02
> **Author**: User + Agents (game-designer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight), Pillar 3 (Patience Is Rewarded, Aggression Is Viable)
>
> **CD-GDD-ALIGN Watch Items (2026-05-02):**
> 1. **OQ-3 / 1-unit probe** — Resolve before implementation lock. Closing exploit must not break determinism.
> 2. **PvP confirmation asymmetry** — Route preview must show enemy strength at *order time* (not entry time). UX-designer review needed before UI Shell GDD.
> 3. **Pre-battle panel copy** — Frame cost as chosen expenditure ("This conquest will cost [N] infantry..."), not just neutral math display.
> 4. **Audio differentiation** — PvP-victory sound must weigh more than garrison-assault victory. Flag for audio-director.
> 5. **Determinism compact** — Document determinism choice as ADR or addition to pillar doc, not only in this GDD.
> 6. **Victory feedback legibility** — Playtesting must confirm solemn feedback still produces accomplishment. Territory color shift is the primary carrier.

## Overview

The Combat System is a deterministic resolution service for unit-group conflicts in Empire Globe. When opposing units occupy the same territory — either through a garrison assault (player Infantry vs. Neutral Garrison in a CONTESTED territory) or player-vs-player entry into an enemy SECURED territory — Combat System receives a combat request: two unit group arrays (attacker IDs and defender IDs), queries Unit Type Data (#3) for each unit's `strength`, computes the two group totals, and returns a `CombatResult` declaring the winner and the units eliminated from both sides. The system is intentionally ignorant of territory IDs, faction identities, settlement types, and ownership state — it resolves group-vs-group combat and returns the result; all territorial consequences (ownership transitions, garrison removal, unit deregistration) are applied by the requesting caller. This boundary is enforced by contract: Combat System must be testable in isolation with fewer than 50 lines of setup, with no Territory State, Faction Data, or Settlement System present.

In MVP, two combat scenarios exist sharing identical resolution logic: (1) Garrison assault — the attacking player's Infantry group vs. a Neutral Garrison defending a capturable settlement. Triggered after `territory_contested` fires and Territory Claiming notifies Combat System with both groups. (2) Player-vs-player combat — an entering player's Infantry group vs. the defending player's units in an enemy SECURED territory. Combat System detects this by subscribing to `unit_territory_entered` and querying Territory State for territory ownership — the only Territory State read this system performs.

Combat is fully synchronous and deterministic. The same group composition always produces the same winner. There are no random components — outcomes are earned through strategic positioning (Pillar 2 — Every Strategic Move Has Weight), not dice rolls. A player who loses a combat lost it because they committed insufficient force; a player who wins, won because they committed enough. From the player's perspective: combat is a calculation made before the battle, not during it. You see the garrison strength. You count your infantry. The question is never "will I win?" but "can I afford the cost of winning?" — because the territory you take must be held afterward.

## Player Fantasy

Combat in Empire Globe is the moment you spend something you cannot replace — with full knowledge of the cost.

Right before combat resolves: you have already read the board. You know the garrison strength; you can count your infantry. The math is legible. What hangs in the air is not uncertainty about the outcome — it is the weight of a decision you are about to make with open eyes. Committing those units to this territory, at this moment, is not a roll of the dice. It is a signature on an order that cannot be recalled. The slow-burn tension of Empire Globe arrives here: not in the clarity of "will I win?" but in the gravity of "can I afford to?"

Right after: the territory's color shifts to yours. Your force is smaller. There is no replay, no "bad luck" to absorb the loss. You bought this territory with those units, and now you must hold what remains with what remains. The ownership feels real because the cost was real — you chose it.

This is Pillar 2 and Pillar 5 in the same moment. Every strategic move has weight; this one weighs in infantry. And because the territory you just took must now be held — the fight to take it was only half the commitment. The patient architect calculates conquest and defense as a single equation before a single unit moves.

## Detailed Design

### Core Rules

**CR-1 — Stateless resolution service.** Combat System exposes two functions: `resolve_combat(attacker_ids, defender_ids) → CombatResult` and `preview_combat(attacker_ids, defender_ids) → CombatPreview`. It retains no state between calls, subscribes to no signals, and calls no external systems except Unit Type Data (#3).

**CR-2 — Deterministic.** The same input arrays always produce the same output. No random components exist.

**CR-3 — Single caller.** All calls into Combat System originate from Territory Claiming (#13). Combat System does not detect triggers itself.

**CR-4 — Two MVP scenarios, identical resolution logic.**
  1. *Garrison assault* — entering player's Infantry vs. a Neutral Garrison in a CONTESTED settlement territory. Territory Claiming triggers this when C.4 evaluates CONTESTED + `garrison_present == true`.
  2. *PvP entry* — entering player's Infantry vs. the defending player's units in an enemy SECURED territory. Territory Claiming triggers this when C.4 evaluation detects `territory_status == SECURED AND territory_owner ≠ entering_faction_id`.

**CR-5 — Winner determination.** `winner = "attacker"` if `attacker_total_strength > defender_total_strength`; `winner = "defender"` otherwise. Ties go to the defender (locked).

**CR-6 — Full group elimination.** When attacker wins: all defender units are eliminated. When defender wins: all attacker units are eliminated.

**CR-7 — Attacker losses on win (F_COMBAT_ATTACKER_LOSS).**
```
infantry_strength  = 3                                         [locked constant]
raw_losses         = floor(defender_total_strength / infantry_strength)
attacker_losses    = clamp(raw_losses, min=1, max=attacker_count - 1)
```
Minimum 1 attacker unit is always lost when the attacker wins. Maximum = `attacker_count − 1`, guaranteeing at least 1 survivor.

**CR-8 — Single-unit attackers always lose (INV-COMBAT-01).** If `len(attacker_ids) < 2`, outcome is forced to `winner = "defender"` regardless of strength comparison. This invariant is structural: a single unit can never both win and satisfy the minimum-1-loss rule.

**CR-9 — Elimination ordering.** Attacker units are eliminated from index 0 of `attacker_ids` ascending. The caller orders `attacker_ids` by elimination priority before the call (index 0 = most expendable). Combat System makes no assumptions about relative unit value.

**CR-10 — Unit type resolution dependency (provisional).** Combat System requires a `unit_type_id` for each `unit_id` to query Unit Type Data. The resolution mechanism is a pending TD decision: either a `UnitRegistry` autoload (`get_unit_type_id(unit_id) → String`) or caller-provided parallel type arrays. This is the only unresolved interface dependency. See Open Questions.

**CR-11 — Synchronous, no resolution window.** `resolve_combat()` returns in the same frame it is called. No pending states, no resolution windows. Each `unit_territory_entered` entry event that triggers combat is evaluated independently against the current territory state at the moment of arrival — staggered attackers each trigger independent combat evaluations, not a combined one.

**CR-12 — `preview_combat()` is side-effect free.** Safe to call before the player confirms assault. Does not change any system state.

### States and Transitions

Combat System is stateless. From the caller's perspective:

| State | Description | Entry | Exit |
|---|---|---|---|
| **IDLE** | No combat in progress | System initialization; after each CombatResult is returned | `resolve_combat()` is called |
| **COMPUTING** | Resolving synchronously | `resolve_combat()` called by Territory Claiming | CombatResult returned to caller (same frame, sub-millisecond at MVP unit counts) |

No "PENDING" or "IN-PROGRESS" territory state exists in Combat System. Territory Claiming is responsible for tracking that a combat is in progress for a given territory if it needs to block other evaluations during that frame.

### Interactions with Other Systems

**Upstream reads (what Combat System calls):**

| System | Interface | Notes |
|---|---|---|
| Unit Type Data (#3) | `UnitTypeData.get_strength(unit_type_id) → int` | Only external query; called for every unit_id in both groups |
| [Unit Registry — pending] | `get_unit_type_id(unit_id) → String` | Maps unit_id → unit_type_id before strength lookup; pending TD decision (see Open Questions) |

**Downstream callers and consumers:**

| System | Interface | Direction | Notes |
|---|---|---|---|
| Territory Claiming (#13) | `resolve_combat(attacker_ids, defender_ids) → CombatResult` | TC → Combat | TC calls after CONTESTED + garrison, or PvP entry detected. TC applies all territorial consequences from CombatResult. |
| Territory Claiming (#13) | `preview_combat(attacker_ids, defender_ids) → CombatPreview` | TC → Combat | TC calls to display pre-battle strength panel before player confirms. |
| UI Shell (#21) | CombatPreview fields | TC → UI | UI Shell receives CombatPreview from Territory Claiming; does not call Combat System directly. |

**Data structures:**

```
struct CombatResult:
    winner:                  String      # "attacker" | "defender"
    attacker_total_str:      int         # for display/logging
    defender_total_str:      int         # for display/logging
    attacker_count_in:       int         # unit count at resolution time
    defender_count_in:       int         # unit count at resolution time
    attacker_survivors:      Array       # unit_id[] — units that survived
    attacker_eliminated:     Array       # unit_id[] — units to deregister
    defender_survivors:      Array       # unit_id[]
    defender_eliminated:     Array       # unit_id[]

struct CombatPreview:
    projected_winner:              String    # "attacker" | "defender"
    attacker_total_str:            int       # "Your strength: 6"
    defender_total_str:            int       # "Enemy strength: 5"
    projected_attacker_losses:     int       # "You will lose N units"
    projected_attacker_survivors:  int       # "N units will survive"
    projected_defender_losses:     int       # always defender_count when attacker wins
    projected_defender_survivors:  int       # 0 when attacker wins; all when defender wins
```

**New API gap — G-4 addendum (Territory State #8):** Must add `get_garrison_units(territory_id) → Array[unit_id]` as a read method. Required by Territory Claiming to populate `defender_ids` for garrison assault. Precondition: `settlement_present == true` for that territory.

**Correction to Section A Overview framing:** The Overview stated Combat System "subscribes to `unit_territory_entered` and queries Territory State for ownership." Section C supersedes: Combat System subscribes to nothing and queries no territory state. Territory Claiming already subscribes to `unit_territory_entered` and queries ownership in its C.4 evaluation — PvP detection is a natural extension of that existing flow. Combat System is a pure service; Territory Claiming is the orchestrator.

## Formulas

### F1 — Winner Determination

```
winner = "attacker"   if   attacker_total_strength > defender_total_strength
winner = "defender"   otherwise   (tie → defender; this rule is locked)
```

**Variables:**

| Symbol | Type | Range | Description |
|---|---|---|---|
| `attacker_total_strength` | int | ≥ 2 | Sum of `strength` values for all attacker unit_ids |
| `defender_total_strength` | int | ≥ 1 | Sum of `strength` values for all defender unit_ids |
| `winner` | String | {"attacker", "defender"} | Which side won the combat |

**F3 cross-check (locked):** With 2 Infantry (str 3 each, total 6) vs 1 Neutral Garrison (str 5): `6 > 5 → winner = "attacker"` ✓

---

### F2 — Group Strength Total

```
group_total_strength = Σ UnitTypeData.get_strength(unit_type_id(uid))
                       for each uid in group_ids
```

Applied to both `attacker_ids` and `defender_ids` independently before F1.

---

### F3 — Attacker Losses on Win (F_COMBAT_ATTACKER_LOSS)

```
infantry_strength = 3                                          [locked constant]
raw_losses        = floor(defender_total_strength / infantry_strength)
attacker_losses   = clamp(raw_losses, min_losses=1, max_losses=attacker_count - 1)
```

**Variables:**

| Symbol | Type | Range | Description |
|---|---|---|---|
| `infantry_strength` | int | 3 (locked) | Denominator; the standard unit loss unit. Do not hardcode — read from registry. |
| `defender_total_strength` | int | ≥ 1 | Sum of defender strengths; drives attacker cost |
| `raw_losses` | int | 0–attacker_count | Floor division result before clamping |
| `attacker_losses` | int | 1–(attacker_count − 1) | Final clamped attacker unit loss count |
| `attacker_count` | int | ≥ 2 | `len(attacker_ids)` at resolution time |

**Only applies when `winner = "attacker"`.** When defender wins, all attacker units are eliminated (no formula needed).

**MVP truth table:**

| Attackers | Defenders | Attk Str | Def Str | raw_losses | attacker_losses | Survivors |
|---|---|---|---|---|---|---|
| 2 Infantry | 1 Garrison | 6 | 5 | floor(5/3)=1 | clamp(1,1,1)=**1** | **1** |
| 3 Infantry | 1 Garrison | 9 | 5 | floor(5/3)=1 | clamp(1,1,2)=**1** | **2** |
| 2 Infantry | 1 Infantry | 6 | 3 | floor(3/3)=1 | clamp(1,1,1)=**1** | **1** |
| 3 Infantry | 1 Infantry | 9 | 3 | floor(3/3)=1 | clamp(1,1,2)=**1** | **2** |
| 3 Infantry | 2 Infantry | 9 | 6 | floor(6/3)=2 | clamp(2,1,2)=**2** | **1** |

**Tie cases (defender wins — all attackers eliminated):**

| Attackers | Defenders | Attk Str | Def Str | Outcome |
|---|---|---|---|---|
| 2 Infantry | 2 Infantry | 6 | 6 | Defender wins (tie) — all 2 attackers eliminated |
| 1 Infantry | 1 Infantry | 3 | 3 | Defender wins (tie) — attacker eliminated |

---

### F4 — Single-Unit Attacker Invariant (INV-COMBAT-01)

```
if len(attacker_ids) < 2:
    winner = "defender"     # forced, regardless of strength comparison
```

Precondition enforced before F1. A single unit cannot both win and satisfy the minimum-1-loss rule (max_losses = 0 makes clamp impossible). This invariant is also consistent with CLAIM_THRESHOLD = 2: a player who cannot claim a territory with fewer than 2 units also cannot assault one.

## Edge Cases

**EC-1 — Single attacking unit (INV-COMBAT-01 fires).** A player commits 1 Infantry to an enemy SECURED territory or a garrison assault. `len(attacker_ids) = 1` → defender wins regardless of strength totals. The lone Infantry is eliminated. Caller must deregister it. This is the correct design outcome: attacking always requires a minimum commitment (Pillar 2). The player was warned by the `preview_combat()` result before confirming.

**EC-2 — All attackers eliminated in transit before resolve_combat() is called.** A unit included in Territory Claiming's attacker presence registry is eliminated by a separately resolved combat before Territory Claiming calls `resolve_combat()`. Result: a stale unit_id is passed in. Mitigation: Territory Claiming must refresh its attacker_ids array from the live presence registry immediately before the `resolve_combat()` call. If the refresh produces `len(attacker_ids) < 2`, Territory Claiming aborts the assault (territory reverts from CONTESTED; no combat call is made).

**EC-3 — raw_losses = 0 before min-1 correction.** Occurs when `defender_total_strength < infantry_strength` (i.e., < 3). Not possible in MVP (minimum defender is Infantry at strength 3 or Garrison at strength 5). Future unit types with strength < 3 will trigger this. The `clamp(..., min=1, ...)` correction handles it: attacking always costs at least 1 unit. No formula change needed. Document as intentional — Pillar 5 ("winning costs something real") applies even against weak defenders.

**EC-4 — Large attacker force vs. weak garrison (flat cost model).** 3 Infantry (str 9) vs 1 Garrison (str 5): `raw_losses = floor(5/3) = 1`, `attacker_losses = clamp(1, 1, 2) = 1`. 2 Infantry survive. The formula is intentionally a flat casualty floor based on defender strength, not a ratio of attacker-to-defender strength. A larger army does not pay proportionally less — it pays the same unit count as a minimum-force attack, but retains more survivors. Patient force-building is rewarded in post-combat hold capacity, not in reduced cost.

**EC-5 — Simultaneous PvP entry (both players' units enter each other's territory in the same frame).** Player A's units enter Player B's SECURED territory and Player B's units enter Player A's SECURED territory simultaneously. Godot processes `unit_territory_entered` signals sequentially within the same frame. The first signal resolves its combat entirely before the second signal is evaluated. The second combat is resolved against whatever defenders remain after the first. This ordering is deterministic (signal queue order) and accepted for MVP. Players are not guaranteed symmetric outcomes from symmetric simultaneous entries.

**EC-6 — Player's last unit forced into enemy territory; no retreat available.** A player's sole surviving Infantry enters an enemy SECURED territory. Per CR-8 (INV-COMBAT-01) and CR-11 (no resolution window), defender wins immediately. The player's last unit is eliminated. Territory Claiming deregisters it; the player is left with 0 units. This state must be handled by Game Session Lifecycle (#1) — whether this triggers player elimination or allows unit reproduction is out of scope for Combat System.

**EC-7 — defender_ids is empty.** Should never occur under correct operation: occupation rule ensures SECURED territories always have ≥ 1 defending unit; garrison territories always have a garrison until assaulted. If called with `len(defender_ids) == 0`: `defender_total_strength = 0`, F1 produces attacker wins, F3 produces `raw_losses = 0` clamped to `attacker_losses = 1`. Formula handles it without a crash, but this represents a caller invariant violation. Caller must guarantee `len(defender_ids) ≥ 1`.

**EC-8 — Tie in PvP combat (equal strength groups).** Two Infantry (str 6) vs two Infantry (str 6): `6 > 6` is false → defender wins. All 2 attacking Infantry eliminated; all 2 defending Infantry survive. The entering player loses their entire attacking group. Players who commit exactly matched force to an enemy territory should expect to lose — they needed one more unit (or needed to not attack at all).

**EC-9 — Garrison assault but garrison unit_ids cannot be retrieved.** Territory Claiming calls `Territory State.get_garrison_units(territory_id)` (G-4 addendum) and receives an empty or null result despite `garrison_present == true`. Territory Claiming aborts the assault and logs an error. No combat call is made. The territory remains CONTESTED until the data inconsistency is resolved or the Territory Claiming revert timer expires.

## Dependencies

### Systems This GDD Depends On (Upstream)

| # | System | GDD | Dependency | Interface |
|---|---|---|---|---|
| 3 | Unit Type Data | `design/gdd/unit-type-data.md` | **Hard** — Combat System queries unit strength for every unit in both groups | `UnitTypeData.get_strength(unit_type_id) → int` |
| — | [Unit Registry — pending] | Not yet designed | **Hard (provisional)** — Required to map `unit_id → unit_type_id`; pending TD decision on mechanism (autoload vs. caller-provided arrays) | `get_unit_type_id(unit_id) → String` or parallel type_id arrays passed by caller |

### Systems That Depend On This GDD (Downstream Callers)

| # | System | GDD | Dependency | Interface Consumed |
|---|---|---|---|---|
| 13 | Territory Claiming | `design/gdd/territory-claiming.md` | **Hard** — Territory Claiming is the sole caller for both combat scenarios; applies all territorial consequences from CombatResult | `resolve_combat()`, `preview_combat()` |
| 21 | UI Shell | Not yet designed | **Soft** — UI Shell renders CombatPreview fields in the pre-battle display panel; receives data from Territory Claiming, not directly from Combat System | CombatPreview struct fields |

### Indirectly Related Systems (not callers, but constrained by this GDD's decisions)

| # | System | Relationship |
|---|---|---|
| 8 | Territory State | G-4 addendum: must add `get_garrison_units(territory_id) → Array[unit_id]` before garrison assault can be implemented |
| 12 | Unit Movement | Emits `unit_territory_entered` which Territory Claiming subscribes to; Combat System is triggered downstream of this signal |
| 1 | Game Session Lifecycle | Must handle "player has 0 units" state (EC-6); receives `unit_deregistered` notifications from Territory Claiming after Combat System resolves |
| 15 | Settlement System | Future caller when settlements have combat-relevant state beyond the MVP garrison model; no dependency in MVP |
| 26 | Multiplayer | Future: if server-authoritative combat validation is needed, `resolve_combat()` must remain deterministic and can be wrapped in an async signal emission without changing core logic |

### API Gaps (Blocking Addenda Required Before Implementation)

These gaps were identified in GDD #13 (Territory Claiming) and are restated here as cross-system context. All must be resolved before combat can be implemented:

| Gap ID | Target System | Required Addition |
|---|---|---|
| G-1 | Territory State (#8) | `relinquish_territory(territory_id, faction_id)` — 5th write entry point |
| G-2 | Unit Movement (#12) | `get_unit_territory(unit_id) → String` — reverse lookup |
| G-3 | Game Session Lifecycle (#1) | Confirm or add `unit_deregistered(unit_id)` signal |
| **G-4** | Territory State (#8) | `get_garrison_units(territory_id) → Array[unit_id]` — new read method; required by Territory Claiming for garrison assault |

## Tuning Knobs

### TK-1 — Minimum Attacker Losses on Win (`min_losses`)

| Property | Value |
|---|---|
| **Default** | 1 |
| **Safe range** | 0 – 2 |
| **Type** | int |
| **Registered constant** | `MIN_ATTACKER_LOSSES` |

**Effect:** The minimum number of attacker units eliminated when the attacker wins. `0` produces a winner-takes-all model (no attacker losses — eliminates the "spending something you cannot replace" fantasy). `2` means every attack costs at least 2 units, which is punishing at 3 starting units. Default `1` is the designed baseline: attacking is never free, but a minimum-force assault (2 Infantry) leaves 1 survivor able to hold the territory.

**Interaction with INV-COMBAT-01:** `min_losses` must always be < `attacker_count`, or the clamp produces zero survivors. The invariant `len(attacker_ids) ≥ 2` (enforced by TK-3) ensures `max_losses ≥ 1`, so `min_losses = 1` is always safe.

---

### TK-2 — Combat Loss Denominator (`combat_loss_denominator`)

| Property | Value |
|---|---|
| **Default** | 3 (= `infantry_strength`) |
| **Safe range** | 1 – 5 |
| **Type** | int |
| **Registered constant** | `COMBAT_LOSS_DENOMINATOR` |

**Effect:** The denominator in `raw_losses = floor(defender_total_strength / combat_loss_denominator)`. Controls how aggressively defender strength translates to attacker casualties.

- Lower denominator → more attacker losses (higher attack cost, more war-of-attrition feel)
- Higher denominator → fewer attacker losses (cheaper attacks, encourages aggression)

**Default is `infantry_strength` (3):** At this setting, each "infantry unit's worth" of defender strength costs the attacker 1 unit. This value should be tuned in tandem with unit strength values — if a future unit type has strength 6, the denominator may need adjustment to maintain intended casualty rates.

**Warning at denominator > defender_total_strength:** All configurations produce `raw_losses = 0`, clamped to `min_losses`. The tuning effect disappears. Ensure the denominator stays ≤ any expected defender strength configuration.

---

### TK-3 — Minimum Attacking Units (INV-COMBAT-01 threshold)

| Property | Value |
|---|---|
| **Default** | 2 |
| **Safe range** | 1 – 3 |
| **Type** | int |
| **Registered constant** | `MIN_ATTACKERS_FOR_COMBAT` |

**Effect:** The minimum `len(attacker_ids)` for the attacker to have any chance of winning. Below this, defender wins unconditionally.

- `1`: Allows single-unit assaults; winner is determined by strength comparison only; the `max_losses = attacker_count - 1 = 0` issue must be resolved (e.g., allow all-attacker-elimination on win)
- `2` (default): Minimum commitment for any assault. Aligns with `CLAIM_THRESHOLD = 2` from Territory Claiming — the same force required to claim is required to assault.
- `3`: Attacks require a full starting army; significantly tightens the attacker's position window.

**Note:** `MIN_ATTACKERS_FOR_COMBAT` and `CLAIM_THRESHOLD` (Territory Claiming TK-1) happen to share the same default value (2) but must be tuned independently — they govern different mechanics and may diverge as the game evolves.

## Visual/Audio Requirements

### Visual Requirements

**V-1 — Pre-Battle Strength Panel.** Before the player confirms an assault, a panel must display the CombatPreview data: attacker total strength, defender total strength, projected winner, projected attacker losses, and projected attacker survivors. Text must be legible at standard web viewport sizes. The panel tone is informational and serious — not alarming — consistent with the Carved Empire weight aesthetic.

**V-2 — Unit Elimination Animation.** When `attacker_eliminated` or `defender_eliminated` unit IDs are returned in CombatResult, those unit tokens must visually leave the board. Animation style: the token should "fall" or "tip over" briefly before fading out — tactile, weighted, not explosive. Duration: ≤ 500 ms to avoid pacing disruption. Multiple simultaneous eliminations may stagger slightly (50–100 ms offset per unit) to make each loss individually visible.

**V-3 — Territory Ownership Shift (Attacker Wins).** When the attacker wins a garrison assault, the territory's color saturation system (Carved Empire: neutral = flat-paper feel; SECURED = full faction color) transitions to the attacking faction's color. This transition must begin after the elimination animation completes, not simultaneously. The saturation shift must be clearly readable without UI labels (Pillar 4 — Legible Complexity).

**V-4 — No Ownership Shift (Defender Wins).** When the defender wins, the territory must not change color or ownership appearance. Eliminated attacker tokens are removed. If the territory was CONTESTED, it visually returns to its pre-contest state (settlement still present, garrison still implied). No dramatic effect — the board simply resets.

**V-5 — Survivor Unit Position.** After resolution, surviving attacker units remain in the territory. Their visual position on the grid should be stable — they should not animate to a "holding position" as part of the combat resolution sequence. Their presence is sufficient to communicate occupation. Any repositioning is Unit Movement's domain.

**V-6 — Pre-Battle Display Timing.** The CombatPreview panel must appear before any units cross the territory border — at the moment the player clicks "Assault Settlement" or the PvP entry is detected. If PvP entry is immediate (no confirmation — see Open Questions), the post-resolution state is shown instead.

### Audio Requirements

**A-1 — Assault Confirmed.** When the player confirms an assault, a brief, weighted confirmation sound plays. Tone: deliberate, mid-weight impact — not a triumphant fanfare, not an alarm. Something that sounds like a seal being pressed or a heavy piece moved on a board.

**A-2 — Attacker Wins.** A distinct resolution sound plays when the attacker wins. Tone: solid, earned, slightly solemn — not celebratory. The Carved Empire weight aesthetic means victories should feel *weighted*, not festive.

**A-3 — Defender Wins.** A distinct resolution sound plays when the defender wins. Tone: a quiet, firm repulsion — the garrison held. Not a defeat fanfare; a neutral "order restored" sound.

**A-4 — Unit Elimination.** Each unit eliminated plays a brief impact sound as it tips and fades. Tone: soft, tactile — a token piece being removed from a board. Overlap is acceptable for simultaneous eliminations; the per-unit timing offset (V-2) naturally staggers them.

**A-5 — Pre-Battle Panel Open.** When the pre-battle strength panel appears, a quiet ambient cue signals the player is entering a decisive moment. Tone: something that makes the player pause — not a dramatic sting, but a brief tonal shift that says "pay attention to this."

## UI Requirements

**UI-1 — Pre-Battle Strength Panel (Garrison Assault).** A modal panel appears when the player selects "Assault Settlement" in the territory action bar. The panel must display:
- "Your force: [attacker_count_in] Infantry — Strength [attacker_total_str]"
- "Garrison: [defender_count_in] unit(s) — Strength [defender_total_str]"
- Projected outcome: "You will win. You will lose [N] unit(s). [M] will survive." or "You will lose. All [N] attacking units will be eliminated."
- Two action buttons: **Confirm Assault** and **Pass Through**

The panel must be non-dismissible without selecting an action. Data sourced from `CombatPreview`. The panel may not block the game board view behind it (use a side-drawer or corner overlay, not a center blocking modal).

**UI-2 — Confirm Assault Button.** Clicking "Confirm Assault" commits the player to combat and triggers Territory Claiming to call `resolve_combat()`. There is no undo after this click. The button label must communicate finality — "Confirm Assault" or "Commit Forces" — not "OK" or "Yes."

**UI-3 — Pass Through Button.** Clicking "Pass Through" suppresses the claiming/assault evaluation for these units in this visit (Territory Claiming's pass-through suppression rule). Units remain in the territory but do not trigger combat or claiming. The panel closes.

**UI-4 — PvP Route Preview (pre-entry, not modal).** When a player selects a movement route that will enter an enemy SECURED territory, the UI must display the defending unit count and total strength of that territory in the route preview (e.g., alongside the territory name in the movement path display). This is not a confirmation modal — it is information provided before the player commits the movement order. Source: Territory State read of owner's units in that territory. Exact implementation is UI Shell's responsibility; this requirement defines the *data* that must be surfaced.

**UI-5 — Combat Result Summary.** After `resolve_combat()` returns and consequences are applied, a brief non-blocking result notification must appear:
- *Attacker wins:* "[Faction] captured [Territory Name]. [N] units lost."
- *Defender wins:* "[Faction]'s assault was repelled. All [N] attacking units lost."
The notification auto-dismisses after 3–5 seconds. No player action required. Positioned to not obscure the resolved territory.

**UI-6 — Unit Token Removal.** The UI Shell must respond to unit deregistration events (units eliminated by combat) by removing those unit tokens from the board. This is a visual consequence of Game Session Lifecycle's unit removal, not a direct Combat System UI call. Timing must align with the elimination animation (V-2): token is removed from the board at the end of the fade-out, not at signal receipt.

**UI-7 — Strength Display in Territory View.** When a player views their own territory or a neutral territory with a visible garrison, the garrison's total strength must be displayed in the territory info panel. This satisfies the legibility requirement ("you see the garrison strength" — Player Fantasy). Minimum display: "Garrison: Strength [N]." This is a Territory State / Unit Type Data read, surfaced by UI Shell.

## Acceptance Criteria

### AC-WIN — Winner Determination

**AC-WIN-1:** Given 2 Infantry (total strength 6) vs 1 Neutral Garrison (strength 5) → `winner = "attacker"` is returned. *(F3 verification — locked)*

**AC-WIN-2:** Given 1 Infantry (total strength 3) vs 1 Neutral Garrison (strength 5) → `winner = "defender"` is returned due to both INV-COMBAT-01 and strength comparison. *(F4 + F1)*

**AC-WIN-3:** Given 2 Infantry (total strength 6) vs 2 Infantry (total strength 6) → `winner = "defender"` is returned (tie goes to defender). *(F1 tie-breaking)*

**AC-WIN-4:** Given 3 Infantry (total strength 9) vs 2 Infantry (total strength 6) → `winner = "attacker"` is returned. *(F1)*

### AC-LOSS — Attacker Loss Formula

**AC-LOSS-1:** After a 2v1-Garrison attacker win: `attacker_eliminated.size() == 1`, `attacker_survivors.size() == 1`, `defender_eliminated.size() == 1`, `defender_survivors.size() == 0`. *(F3 + CR-7)*

**AC-LOSS-2:** After a 3v1-Garrison attacker win: `attacker_eliminated.size() == 1`, `attacker_survivors.size() == 2`. *(F3 + CR-7)*

**AC-LOSS-3:** After a 3v2-Infantry attacker win: `attacker_eliminated.size() == 2`, `attacker_survivors.size() == 1`. *(F3: raw_losses = floor(6/3) = 2)*

**AC-LOSS-4:** After any attacker loss: `attacker_survivors.size() == 0`, `defender_survivors.size() == defender_count_in`. *(CR-6)*

**AC-LOSS-5:** Elimination ordering — eliminated attacker unit_ids are the first N elements of `attacker_ids` as passed to `resolve_combat()`. *(CR-9)*

### AC-INV — Invariants

**AC-INV-1:** `resolve_combat()` called with `len(attacker_ids) == 1` and `len(defender_ids) == 1` returns `winner = "defender"` regardless of attacker strength. *(INV-COMBAT-01, CR-8)*

**AC-INV-2:** For any attacker win, `attacker_survivors.size() >= 1`. No attacker win can produce zero survivors. *(max_losses = attacker_count - 1 clamp)*

**AC-INV-3:** For any attacker win, `attacker_eliminated.size() >= 1`. No attacker win is cost-free. *(min_losses = 1 clamp)*

### AC-DET — Determinism

**AC-DET-1:** Calling `resolve_combat(same_attacker_ids, same_defender_ids)` twice in a row returns identical CombatResult structs. *(CR-2)*

**AC-DET-2:** Two clients computing `resolve_combat()` with the same inputs independently (simulated by calling twice in same test) return the same `winner`, `attacker_eliminated`, and `defender_eliminated` arrays. *(CR-2, multiplayer requirement)*

### AC-PREVIEW — Preview Function

**AC-PREVIEW-1:** `preview_combat(attacker_ids, defender_ids)` returns `projected_winner` matching the `winner` that `resolve_combat()` would return for the same inputs. *(CR-12)*

**AC-PREVIEW-2:** `preview_combat()` produces no state changes observable in Territory State or Territory Claiming between before and after the call. *(CR-12 side-effect free)*

**AC-PREVIEW-3:** The pre-battle strength panel (UI-1) displays the projected_winner, attacker_total_str, defender_total_str, projected_attacker_losses, and projected_attacker_survivors from `CombatPreview`. *(UI-1, Pillar 4)*

### AC-EXEC — Execution Flow

**AC-EXEC-1:** After "Confirm Assault" is clicked in the garrison assault UI panel, `resolve_combat()` is called exactly once with the correct attacker_ids (units present in the territory) and defender_ids (garrison units). *(UI-2, CR-3)*

**AC-EXEC-2:** After "Pass Through" is clicked, `resolve_combat()` is NOT called. No units are eliminated. Territory claiming/assault suppression activates for this visit. *(UI-3, Territory Claiming TK)*

**AC-EXEC-3:** After combat resolution, eliminated unit tokens are removed from the board within 500 ms of `CombatResult` being returned. *(V-2, UI-6)*

**AC-EXEC-4:** After an attacker-wins garrison assault, the territory's color saturation transitions to the attacking faction's color within one full elimination animation cycle (≤ 600 ms from CombatResult return). *(V-3)*

**AC-EXEC-5:** The combat result notification (UI-5) appears after resolution and auto-dismisses within 3–5 seconds without player input. *(UI-5)*

### AC-EDGE — Edge Case Behavior

**AC-EDGE-1:** `resolve_combat()` called with `len(defender_ids) == 0` does not crash and returns `winner = "attacker"` with `attacker_eliminated.size() == 1` (min_losses clamp). *(EC-7, defensive)*

**AC-EDGE-2:** Two simultaneous PvP entries (EC-5 scenario) each produce a valid independent `CombatResult` with no undefined state. The second combat is evaluated against the updated territory state after the first resolves. *(EC-5, CR-11)*

## Open Questions

**OQ-1 — Unit type ID lookup mechanism (pending TD decision).** Combat System requires `unit_type_id` for each `unit_id` to query strength from Unit Type Data. Two options: (A) a `UnitRegistry` autoload that maps `unit_id → unit_type_id`, or (B) caller (Territory Claiming) passes parallel type ID arrays alongside unit ID arrays. Option A is cleaner for callers; Option B makes the dependency explicit in the function signature. This decision must be made before implementation begins and may require an ADR. **Blocking for implementation.**

**OQ-2 — PvP entry: confirmation UI or immediate commitment?** The current design treats PvP entry as immediate (CR-11): units crossing into an enemy SECURED territory triggers combat with no confirmation panel. The player's commitment was the movement order. UI-4 requires the defending territory's strength to be visible in route planning. However, it is worth evaluating whether a brief "entering enemy territory — last chance to reroute" notification improves the player experience without introducing twitch gameplay. If a route-reroute window is added, it must be a strategic tool (e.g., 5+ seconds), not a reflexive one. **Design question — resolve before UI Shell GDD is authored.**

**OQ-3 — Staggered attacker arrival: independent combats or gathered assault?** If Player A sends 3 Infantry toward Player B's territory and they arrive at T=0, T+2s, T+4s, the current design (CR-11) resolves each arrival as an independent combat. The first Infantry (solo) loses by INV-COMBAT-01 and is eliminated. The second Infantry arrives into a territory that may now have a weakened defender. This creates a potential "probe with 1, follow with 2" degenerate play pattern. Is this acceptable, or should Territory Claiming maintain a brief gather window before the first combat resolves? **Design question with significant formula implications — resolve before Territory Claiming implementation begins.**

**OQ-4 — Defending player notification for PvP combat.** When Player B's units assault Player A's territory, Player A must be informed of the result (especially if Player A's units were eliminated). The combat result notification (UI-5) is designed for the initiating player. The defending player's notification — timing, content, and positioning — is not yet specified. **Resolve during UI Shell GDD.**

**OQ-5 — "Player has 0 units" state (EC-6).** If a player's last unit is eliminated in combat, they have 0 units remaining. Game Session Lifecycle (#1) must define whether this triggers player elimination, a grace period for unit reproduction, or another state. Combat System is not responsible for this decision but must ensure unit deregistration signals are reliably emitted. **Resolve in Game Session Lifecycle GDD.**

**OQ-6 — Formula denominator when multiple unit types exist.** In MVP the denominator equals `infantry_strength = 3`. When Cavalry, Artillery, and other unit types arrive (Tier 1.5+), the denominator becomes ambiguous: should it equal the weakest unit type's strength, the most common, or a configurable constant independent of any unit type? The current formula produces unexpected results if a future unit type has strength < 3 (EC-3) or >> 3 (raw_losses capped at max_losses). **Resolve before any unit type beyond Infantry is designed.**

**OQ-7 — Networked combat validation.** In real-time multiplayer (Multiplayer GDD #26), both clients compute `resolve_combat()` independently and must agree. What is the reconciliation protocol if they don't? The current design assumes both clients produce identical results from identical inputs (CR-2), but race conditions in the presence registry could produce divergent inputs between clients. **Resolve during Multiplayer GDD design.**
