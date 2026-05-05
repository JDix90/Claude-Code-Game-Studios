# Territory Claiming

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-05-02
> **Author**: User + Agents (game-designer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight), Pillar 4 (Legible Complexity), Pillar 5 (Ownership Feels Real)
> **Creative Director Review (CD-GDD-ALIGN)**: APPROVED 2026-05-02 — Watch: (1) tuning constraint REVERT_WINDOW_SECONDS ≥ 1.5× traversal time must be validation-enforced not just documented; (2) "lost territory" audio should explicitly target grief emotion; (3) geographic legibility in territory view at claim moment is a cross-system UX requirement.

## Overview

Territory Claiming is the system that converts unit presence into territorial ownership. It subscribes to `unit_territory_entered` from Unit Movement (#12), tracks which faction units are present in each territory, and — when a player has 2 or more units with the CLAIM capability in a neutral territory — surfaces a UI action: **Claim Territory** or **Pass Through**. If the player clicks Claim, Territory Claiming calls `register_claim(territory_id, claiming_faction_id)` on Territory State (#8), which immediately transitions the territory to SECURED (if no garrison is present) or CONTESTED (if a garrison defends it, triggering a combat handoff to Combat System #14). If the player clicks Pass Through — or does not choose — units may remain present without initiating a claim.

Territory Claiming also enforces the **occupation rule**: any territory a player owns must have at least 1 unit of that player's faction present at all times. When the last owner unit leaves an owned territory, Territory Claiming begins a revert countdown. If no unit returns within the revert window, Territory Claiming calls `register_claim("neutral")` on Territory State, returning the territory to NEUTRAL. Both players can see the reverting state — the occupation rule is not hidden.

This system owns no territory state data of its own. All ownership is read from and written to Territory State (#8). Territory Claiming is the logic layer between physical presence (Unit Movement) and ownership (Territory State).

*From the player's perspective*: the claiming action is the moment your empire grows. A band of Infantry arrives in neutral land — the terrain is described by its grid, the geography real. Two units present: the Claim button appears. You press it. The world accepts you.

## Player Fantasy

*Type: Direct — the player actively clicks Claim on every territory they acquire*

The button is small. The decision is not.

Two infantry are standing in neutral ground. The Claim button appeared the moment the second one arrived. You might have clicked Pass Through — kept your forces mobile, stayed uncommitted. But you read this territory. You saw the ridge that makes it defensible, the corridor it opens toward the interior. You waited until you had enough units. Now you click, and the world changes.

Vermilion bleeds outward from the unit token across the parchment of the territory's terrain — crawling along the ridge lines, finding the borders the geography drew. The territory has a name now, and the name is yours. Across the board, your opponent sees it happen. They are already adjusting. Every future move they make will account for this territory being yours. You have added a fact to the world that cannot be undone without force.

This is what Pillar 2 (*Every Strategic Move Has Weight*) means in its most direct form: the claiming click is a public commitment, witnessed in real time by both players. You are not just expanding your empire — you are declaring intent, and the world will hold you to it. The occupation rule is the cost of the declaration: you must now keep one unit here, always. Thin your forces and the territory bleeds back to neutral. Your opponent knows this. The flag you planted is also the position you are defending.

The player who clicks Claim too quickly — before reading the territory's geographic value, before checking whether they have the presence to hold it — will feel this system push back. The player who clicks at the right moment, with the right unit count and a clear idea of what happens next, feels a different thing: the quiet certainty of an architect whose hand has just finished a stroke on the map.

*Pillars served*: Pillar 2 (Every Strategic Move Has Weight — the claim is a declared commitment, visible to both players, backed by the occupation rule); Pillar 5 (Ownership Feels Real — the ink spread, the faction color, the territory's name are the payoff for the commitment); Pillar 4 (Legible Complexity — the Claim button appears only when the threshold is met; the revert state is visible to both players; no decision is hidden).

## Detailed Design

### Core Rules

**C.1 — Presence Registry**
Territory Claiming maintains a live presence registry tracking all units by territory and faction. Two complementary structures are used:
- **Presence table**: `Dictionary[territory_id → Dictionary[faction_id → Array[unit_id]]]` — for each territory, which factions have which units present
- **Reverse lookup**: `Dictionary[unit_id → {territory_id, faction_id}]` — enables O(1) removal on unit exit without scanning the presence table

The registry is populated at `match_started` by querying `get_unit_territory(unit_id)` on Unit Movement (#12) for all registered units. *(See G-2.)*

**C.2 — Entry and Exit Detection**
Territory Claiming subscribes to `unit_territory_entered(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` from Unit Movement (#12). Each event performs two sequential operations:

1. **Exit processing** (only if `previous_territory_id` is non-empty):
   - Remove `unit_id` from `presence_table[previous_territory_id][faction_id]`.
   - Clear reverse lookup for `unit_id`.
   - If `previous_territory_id` is SECURED by `faction_id`: run C.8 (Occupation Rule Check).
   - If last CLAIM-capable unit of `faction_id` exited `previous_territory_id`: clear `pass_through_suppressed` for that faction-territory pair.

2. **Entry processing**:
   - Add `unit_id` to `presence_table[new_territory_id][faction_id]`.
   - Update reverse lookup: `unit_id → {new_territory_id, faction_id}`.
   - Run C.4 (Claim Eligibility Check) for `new_territory_id`.

No separate `unit_territory_exited` signal is needed. `previous_territory_id` in the entry signal is the sole exit detection mechanism.

**C.3 — CLAIM Capability Check**
Only unit types with `CLAIM` in their `capabilities` array (defined in Unit Type Data #3) count toward the claiming threshold. When evaluating eligibility, Territory Claiming reads `UnitTypeRecord.capabilities` for each unit's `unit_type_id`. Mixed groups count only CLAIM-capable members. Infantry is CLAIM-capable; Neutral Garrison is not.

**C.4 — Claim Eligibility Check**
After any unit entry into a territory, Territory Claiming evaluates whether to show a claim prompt for the entering faction:

1. Query Territory State (#8) for the territory's current `TerritoryStatus`.
2. If status ≠ NEUTRAL: no claim prompt shown for this path (SECURED and CONTESTED have separate UI — see C.5).
3. Count CLAIM-capable units belonging to the entering faction in this territory. If count < 2: no prompt.
4. If `pass_through_suppressed[territory_id][faction_id]` is `true`: no prompt.
5. If claim prompt is already visible for this faction-territory pair: no duplicate.
6. If all conditions pass: show the claim prompt (see C.5).

**C.5 — Claim Prompt Labels**
The prompt label is determined at the moment C.4 passes, based on territory status and the presence of a garrison:

| Scenario | Primary Button | Secondary Button |
|----------|---------------|-----------------|
| NEUTRAL, no garrison | **Claim Territory** | **Pass Through** |
| NEUTRAL, garrison present | **Assault Settlement** | **Pass Through** |
| SECURED by opposing faction | **Attack Territory** | **Move Through** |

Garrison presence is determined by querying Territory State (#8) for the territory's garrison state. "Attack Territory" initiates a combat handoff — full mechanics are owned by Combat System (#14); Territory Claiming surfaces the prompt only.

**C.6 — Pass Through Semantics**
When the player clicks "Pass Through" (or "Move Through"):
- Set `pass_through_suppressed[territory_id][faction_id] = true`.
- Dismiss the claim prompt.
- No further claim prompt is shown for this faction in this territory as long as at least one CLAIM-capable unit of that faction remains present.
- The suppression expires when the **last CLAIM-capable unit** of that faction exits the territory. Re-entry after a full exit resets eligibility.
- Clicking Pass Through has no effect on territory ownership, garrison state, or Territory State.
- Ignoring the prompt (neither clicking Claim nor Pass Through) is allowed; the prompt persists indefinitely. No auto-claim, no timeout.

**C.7 — Claim Execution**
When the player clicks "Claim Territory" or "Assault Settlement":
1. Dismiss the claim prompt for this faction-territory pair.
2. Call `register_claim(territory_id, claiming_faction_id)` on Territory State (#8).
3. Territory State handles the transition:
   - NEUTRAL + no garrison → SECURED (claiming faction becomes owner). Territory Claiming begins occupation rule monitoring (C.8).
   - NEUTRAL + garrison → CONTESTED. Territory Claiming subscribes to `territory_contested` from Territory State; on receipt, notifies Combat System (#14) to begin garrison assault resolution. Territory Claiming does not call Combat System before this signal fires.
4. If `register_claim` is rejected (race condition — see C.11): clean up UI state only; no ownership change applied.

**C.8 — Occupation Rule Check**
After any unit exits a territory, if that territory is SECURED by the exiting unit's faction:
1. Count all remaining units of the owning faction in the territory (any unit type; not just CLAIM-capable).
2. If count ≥ 1: occupation rule satisfied; no action.
3. If count = 0: begin revert countdown (C.9).

If an owning-faction unit re-enters a territory where `revert_active` is `true`: cancel the countdown. Occupation rule is satisfied again.

**C.9 — Revert Countdown**
When the occupation rule is violated (owning faction unit count reaches 0 in a SECURED territory):
1. Set `revert_active[territory_id] = true`. Set `revert_timer[territory_id] = 0.0`.
2. Each `_process(delta)`: `revert_timer[territory_id] += delta`.
3. Timer uses delta accumulation (not SceneTreeTimer) to remain paused when the match is paused.
4. If timer exceeds `REVERT_WINDOW_SECONDS` (default 30.0) and no owning-faction unit has returned:
   - Call `relinquish_territory(territory_id, owning_faction_id)` on Territory State (#8). *(See G-1.)*
   - Territory State transitions SECURED → NEUTRAL and emits an ownership-changed signal.
   - Set `revert_active[territory_id] = false`. Clear `revert_timer`.
   - Units physically present in the now-NEUTRAL territory remain in the presence registry but trigger fresh claim eligibility checks (C.4).

**C.10 — Revert State Visibility**
The revert countdown is not hidden information. Both players see it in real time. Globe View (#16) and Territory Entry View (#19) must display a visible countdown indicator (time remaining) on any territory where `revert_active` is `true`. The indicator is visible to both players regardless of which faction owns the territory.

**C.11 — Race Condition: Simultaneous Claims**
If both factions simultaneously reach claim eligibility for the same NEUTRAL territory and both click Claim:
- Territory State handles double-claim atomically using its internal write ordering.
- The first `register_claim` transitions NEUTRAL → SECURED (or CONTESTED).
- The second `register_claim` arrives to a non-NEUTRAL territory and is rejected.
- Territory Claiming detects the rejection (territory status ≠ NEUTRAL on callback) and cleans up the losing faction's UI: dismiss the claim prompt, clear `claim_ui_visible`.
- The losing faction's units remain present in the now-SECURED territory. Territory Claiming re-evaluates C.4 for the losing faction — their threshold may remain met, surfacing the "Attack Territory" prompt (C.5, row 3).

### States and Transitions

Territory Claiming tracks a **`TerritoryPresenceRecord`** per territory. This is the claiming system's internal layer — it does not duplicate Territory State's ownership data.

**`TerritoryPresenceRecord` structure:**

| Field | Type | Description |
|-------|------|-------------|
| `present_units` | `Dict[faction_id → Array[unit_id]]` | All units currently in this territory by faction |
| `pass_through_suppressed` | `Dict[faction_id → bool]` | Pass Through clicked this visit; expires on last CLAIM unit exit |
| `claim_ui_visible` | `Dict[faction_id → bool]` | Whether claim prompt is currently shown for this faction |
| `revert_timer` | `float` | Seconds accumulated since occupation rule violation (0.0 if not active) |
| `revert_active` | `bool` | Whether the revert countdown is currently running |

**State transitions:**

| Event | Condition | Action |
|-------|-----------|--------|
| `unit_territory_entered` (entry side) | Any | Add to `present_units`; run C.4 |
| `unit_territory_entered` (exit side) | `previous_territory_id` non-empty | Remove from `present_units`; expire `pass_through_suppressed` if last CLAIM unit; run C.8 if SECURED territory |
| C.4 passes | NEUTRAL + ≥2 CLAIM units + not suppressed + no duplicate | `claim_ui_visible[faction_id] = true` |
| Player clicks Pass Through | — | `pass_through_suppressed[faction_id] = true`; `claim_ui_visible[faction_id] = false` |
| Player clicks Claim | — | Call `register_claim`; `claim_ui_visible[faction_id] = false` |
| `register_claim` rejected | Race condition | `claim_ui_visible[faction_id] = false`; re-run C.4 |
| Last CLAIM unit of faction exits | `pass_through_suppressed` was true | Clear `pass_through_suppressed[faction_id]` |
| All owning-faction units exit SECURED territory | count = 0 | `revert_active = true`; `revert_timer = 0.0` |
| Owning-faction unit re-enters | `revert_active = true` | `revert_active = false`; `revert_timer = 0.0` |
| `revert_timer > REVERT_WINDOW_SECONDS` | `revert_active = true` | Call `relinquish_territory`; reset `revert_active`, `revert_timer`; re-run C.4 for all factions present |
| `territory_contested` received | From Territory State | Notify Combat System; no local state change |
| `match_started` | — | Populate presence registry from Unit Movement |
| `match_cancelled` | — | Clear all `TerritoryPresenceRecord` entries |

### Interactions with Other Systems

**Upstream — data flowing INTO Territory Claiming:**

| System | Interface | What Is Consumed |
|--------|-----------|-----------------|
| Unit Movement (#12) | Subscribe to `unit_territory_entered` | Entry/exit events; `previous_territory_id` drives exit detection |
| Unit Movement (#12) | ⚠️ **[G-2]** Read: `get_unit_territory(unit_id) → String` | Initial presence population at `match_started`. **This read method does not yet exist on Unit Movement (#12). A GDD addendum is required before Territory Claiming can be implemented.** |
| Unit Type Data (#3) | Read: `get_unit_type(unit_type_id).capabilities` | Determines CLAIM capability per unit type (C.3) |
| Territory State (#8) | Read: `get_territory_status(territory_id)` | Validates NEUTRAL status before showing claim prompt (C.4) |
| Territory State (#8) | Subscribe to `territory_contested(territory_id)` | Triggers Combat System notification after `register_claim` on garrisoned territory (C.7) |
| Game Session Lifecycle (#1) | Subscribe to `match_started`, `match_cancelled` | Initialize and clear presence registry |

**Downstream — data flowing OUT OF Territory Claiming:**

| System | Interface | What Is Provided |
|--------|-----------|-----------------|
| Territory State (#8) | Write: `register_claim(territory_id, claiming_faction_id)` | Initiates ownership transition on Claim click |
| Territory State (#8) | ⚠️ **[G-1]** Write: `relinquish_territory(territory_id, faction_id)` | Reverts SECURED → NEUTRAL on occupation rule violation. **This write method does not yet exist on Territory State (#8). A GDD addendum is required before the revert flow can be implemented.** |
| Combat System (#14) | Notification (mechanism defined by Combat System GDD) | Garrison assault initiation after `territory_contested` fires |
| Territory Entry View (#19) | Claim prompt state (visible/hidden, label, faction) | View reads Territory Claiming's UI state; Territory Claiming does not call the View directly |
| Territory Entry View (#19) | Revert countdown state (`revert_active`, `revert_timer`) | View renders the countdown indicator |
| Globe View (#16) | *Via Territory State ownership signals* | Territory Claiming does not call Globe View directly; ownership changes propagate through Territory State |

**Blocking API Gaps — both must be resolved before implementation:**

> ⚠️ **G-1 — Territory State (#8) addendum required**: Add `relinquish_territory(territory_id, faction_id)` as a fifth write entry point. Preconditions: territory must be SECURED by `faction_id`; `faction_id` must not be `"neutral"`. Effect: transitions SECURED → NEUTRAL; emits ownership-changed signal. Territory State GDD must be updated to document this method, its preconditions, and the signal it emits.
>
> ⚠️ **G-2 — Unit Movement (#12) addendum required**: Add `get_unit_territory(unit_id) → String` as a read entry point. Returns the territory_id the unit currently occupies, or `""` if the unit is not in any territory. Unit Movement GDD must be updated to document this method. Without it, units present at `match_started` are invisible to Territory Claiming until they move.

## Formulas

**Variable Definitions:**

| Variable | Type | Range | Description |
|----------|------|-------|-------------|
| `C_present(t, f)` | int | 0–∞ | Count of CLAIM-capable units of faction `f` in territory `t` |
| `A_present(t, f)` | int | 0–∞ | Count of all units (any type) of faction `f` in territory `t` |
| `CLAIM_THRESHOLD` | const int | 2 | Minimum CLAIM-capable units required to show the claim prompt |
| `REVERT_WINDOW_SECONDS` | const float | 1.0–120.0 | Seconds before an unoccupied SECURED territory reverts to NEUTRAL |
| `revert_timer[t]` | float | 0.0–`REVERT_WINDOW_SECONDS` | Accumulated seconds since occupation rule violation for territory `t` |
| `delta` | float | >0 | Frame delta time in seconds (from Godot `_process(delta)`) |

---

**F1 — Claim Eligibility Condition**

```
claim_eligible(t, f) = (
    get_territory_status(t) == NEUTRAL
    AND C_present(t, f) >= CLAIM_THRESHOLD
    AND pass_through_suppressed[t][f] == false
    AND claim_ui_visible[t][f] == false
)
```

*Result*: Boolean. True → show claim prompt for faction `f` in territory `t`.

*Example*: Faction "vermilion" has 3 infantry in NEUTRAL territory "ridge-4". `C_present("ridge-4", "vermilion") = 3 >= 2`. Status = NEUTRAL. No suppression. No existing prompt. → `claim_eligible = true`.

---

**F2 — Occupation Rule Violation Condition**

```
occupation_violated(t, f) = (
    get_territory_status(t) == SECURED
    AND get_territory_owner(t) == f
    AND A_present(t, f) == 0
)
```

*Result*: Boolean. True → begin revert countdown for territory `t`.

*Example*: Faction "vermilion" owns "ridge-4" (SECURED). Last vermilion unit moves out. `A_present("ridge-4", "vermilion") = 0`. Status = SECURED. Owner = "vermilion". → `occupation_violated = true`. Start countdown.

---

**F3 — Revert Timer Accumulation**

```
revert_timer[t] += delta     (each _process frame, when revert_active[t] == true)
```

*Revert fires when*: `revert_timer[t] >= REVERT_WINDOW_SECONDS`

*Example*: `REVERT_WINDOW_SECONDS = 30.0`. At 60 fps, delta ≈ 0.01667 s. After 1800 frames (~30 seconds real time): `revert_timer = 30.0`. Revert fires. Calls `relinquish_territory("ridge-4", "vermilion")`.

*Example (rapid recovery)*: Timer reaches 22.4 s. Vermilion unit re-enters. `revert_timer` reset to 0.0. `revert_active = false`. Territory remains SECURED.

---

**F4 — Revert Countdown Remaining (for UI display)**

```
revert_remaining(t) = REVERT_WINDOW_SECONDS - revert_timer[t]
```

*Range*: `REVERT_WINDOW_SECONDS` (countdown start) → 0.0 (revert fires)

*Display format*: Rounded to nearest integer second (e.g., "28s"). Globe View (#16) and Territory Entry View (#19) read this value each frame while `revert_active[t] == true`.

*Example*: `REVERT_WINDOW_SECONDS = 30.0`, `revert_timer = 11.3`. Display: `"19s"`.

---

**F5 — Pass Through Suppression Expiry Condition**

```
suppress_expires(t, f) = (
    pass_through_suppressed[t][f] == true
    AND C_present(t, f) == 0
)
```

*Result*: Boolean. True → clear `pass_through_suppressed[t][f]`.

This is evaluated on every unit exit from `t`. When the last CLAIM-capable unit of faction `f` leaves territory `t` after Pass Through was clicked, the suppression clears so future re-entry can trigger the prompt again.

*Example*: Faction "cerulean" clicked Pass Through in "plains-2" with 2 infantry. One infantry exits: `C_present("plains-2", "cerulean") = 1`. Suppression persists. Second infantry exits: `C_present = 0`. Suppression clears. Next cerulean CLAIM unit entering "plains-2" re-triggers eligibility check.

## Edge Cases

**E-1 — Claim Prompt Visible But Count Drops Below Threshold (Unit Exits)**
Two infantry are in NEUTRAL territory. Claim prompt appears (`claim_ui_visible = true`). One infantry moves out before the player clicks. `C_present` drops from 2 to 1 — below `CLAIM_THRESHOLD`.

*Rule*: On every unit exit from a territory, if `claim_ui_visible[t][faction_id]` is `true`, re-evaluate C.4. If C.4 no longer passes, set `claim_ui_visible[t][faction_id] = false` and dismiss the prompt. The player is not forced to choose between Claim and Pass Through with an invalid state.

---

**E-2 — Unit Destroyed (Deregistered) While in Territory**
A unit inside a territory is killed or deregistered by Game Session Lifecycle. No `unit_territory_entered` signal fires (the unit was not moving).

*Rule*: Territory Claiming must subscribe to a unit deregistration event from Game Session Lifecycle (#1) (exact signal name to be defined in that GDD). On receipt: look up the unit's territory and faction via reverse lookup; remove from presence table; clear reverse lookup entry; run C.4 re-evaluation and C.8 check for the affected territory. Without this subscription, destroyed units remain in the presence registry indefinitely, corrupting threshold and occupation rule calculations.

> ⚠️ **G-3 — Game Session Lifecycle addendum required**: Territory Claiming needs a `unit_deregistered(unit_id)` signal (or equivalent) from Game Session Lifecycle (#1). If this signal already exists in the GSD, Territory Claiming subscribes to it. If not, the GSD requires an addendum.

---

**E-3 — Two Units Enter the Same Territory in the Same `_process` Frame**
Two CLAIM-capable units of the same faction move into a NEUTRAL territory and both arrive within the same `_process` tick, firing two sequential `unit_territory_entered` signals.

*Rule*: Signals fire synchronously in Godot. First signal: count 0 → 1, C.4 runs, threshold not met, no prompt. Second signal: count 1 → 2, C.4 runs, threshold met, prompt shown. No special handling required — sequential signal processing is sufficient.

---

**E-4 — Non-CLAIM Unit Is the Last Unit in a SECURED Territory**
The owning faction's only infantry (CLAIM-capable) moves out. A non-CLAIM unit (e.g., a future cannon unit type with no `CLAIM` in `capabilities`) remains.

*Rule*: The occupation rule counts all units regardless of CLAIM capability (`A_present`, not `C_present`). A non-CLAIM unit satisfies the occupation rule. No revert countdown starts. The non-CLAIM unit cannot trigger the claim prompt (by definition, since it doesn't contribute to `C_present`), but it does hold the territory.

---

**E-5 — Match Cancelled During Active Revert Countdown**
A territory is in revert state (`revert_active = true`, `revert_timer = 14.3`). `match_cancelled` fires before the timer expires.

*Rule*: `match_cancelled` subscription clears all `TerritoryPresenceRecord` entries, including `revert_active` and `revert_timer`. `relinquish_territory` is NOT called — Territory State is also receiving `match_cancelled` and handles its own cleanup. Territory Claiming does not perform any write operations to Territory State during teardown.

---

**E-6 — Territory Reverts to NEUTRAL While Opposing Faction Has 2+ CLAIM Units Present**
Faction "vermilion" abandons territory "ridge-4" (revert fires). Faction "cerulean" has 3 infantry present at the moment of revert. Territory transitions SECURED → NEUTRAL.

*Rule*: On revert, Territory Claiming re-runs C.4 for all factions with units present in the territory. Cerulean has `C_present = 3 >= 2`, status is now NEUTRAL, no suppression → prompt appears immediately. The "steal the reverting territory" scenario is valid and correct by design.

---

**E-7 — Combat Resolves in CONTESTED Territory (CONTESTED → SECURED)**
A garrison assault began (CONTESTED state). Combat System resolves the battle. Territory State transitions CONTESTED → SECURED (attacker wins or defender holds). Territory Claiming's internal state for that territory may be stale.

*Rule*: Territory Claiming subscribes to Territory State's ownership-changed signal (exact signal name to be confirmed with Territory State GDD). On receipt: clear `claim_ui_visible` for all factions in that territory; clear `pass_through_suppressed`; re-run C.4 and C.8 for the territory with current `A_present` counts. This resets Territory Claiming's layer to match the authoritative post-combat state.

---

**E-8 — Player Clicks Claim; One of the Two Qualifying Units Is Destroyed Before Territory State Confirms**
Player clicks Claim with exactly 2 infantry present. `register_claim` is called. Before Territory State responds, one infantry is destroyed (e.g., by an ability or environmental event).

*Rule*: `register_claim` has already been dispatched; Territory State processes it as a valid claim (the preconditions were met at call time). The territory transitions SECURED. Territory Claiming then receives the unit deregistration for the destroyed infantry. `A_present` becomes 1. Occupation rule is satisfied (1 ≥ 1). No revert starts. If both infantry were destroyed before occupation rule is first evaluated after the claim: `A_present = 0`, revert countdown begins immediately.

---

**E-9 — Pass Through Suppression Active; New CLAIM Unit Joins**
Faction "cerulean" clicked Pass Through in "plains-2" with 2 infantry. A third cerulean infantry enters the territory. `C_present = 3`. `pass_through_suppressed = true`.

*Rule*: C.4 step 4 — suppression is still active. No prompt appears. Additional units do not override a Pass Through decision for that visit. The player's Pass Through choice holds until all CLAIM-capable cerulean units leave "plains-2".

---

**E-10 — Simultaneous Claim Attempts by Both Factions (Race Condition)**
Both factions reach claim eligibility for the same NEUTRAL territory and click Claim in the same or adjacent frames.

*Rule*: Governed by C.11. Territory State resolves atomically. The losing faction's `register_claim` is rejected. Territory Claiming cleans up UI for the losing faction (`claim_ui_visible = false`). Territory Claiming then re-evaluates C.4 for the losing faction — status is now SECURED (not NEUTRAL) — so C.4 fails at step 2. The "Attack Territory" prompt (C.5, row 3) may appear if the losing faction still has 2+ CLAIM units present. No double-ownership state is possible.

---

**E-11 — Initial Presence Population Fails (G-2 Not Resolved)**
`match_started` fires but `get_unit_territory(unit_id)` does not exist on Unit Movement yet.

*Rule*: This is a blocking implementation gap (G-2). Units present at match start will not appear in Territory Claiming's presence registry until they move. The 2-unit threshold cannot be correctly evaluated for starting units that remain stationary. Implementation of Territory Claiming must wait until Unit Movement's GDD addendum is written and implemented.

---

**E-12 — Claim Prompt Shown for Territory That Is Concurrently Entering CONTESTED**
Between the moment `register_claim` is called and when Territory State confirms the CONTESTED transition (network tick or signal propagation delay), the local client may briefly show an inconsistent claim UI state.

*Rule*: On sending `register_claim`, Territory Claiming immediately sets `claim_ui_visible[t][f] = false` and dismisses the prompt locally (optimistic UI dismiss). If Territory State rejects the claim (race condition), Territory Claiming reverts to re-evaluating C.4. The prompt is never shown in a CONTESTED or SECURED state — any stale visibility is cleared as soon as the status-changed signal arrives.

## Dependencies

**Systems this GDD depends on (upstream):**

| System | GDD Status | What Is Required |
|--------|-----------|-----------------|
| Game Session Lifecycle (#1) | Designed | `match_started` and `match_cancelled` signals for presence registry init/teardown; `unit_deregistered(unit_id)` signal for E-2 (**G-3 addendum required**) |
| Unit Type Data (#3) | Designed | `get_unit_type(unit_type_id).capabilities` read — determines CLAIM capability per unit type |
| Territory State (#8) | Designed | `get_territory_status(territory_id)` read; `register_claim(territory_id, faction_id)` write; `relinquish_territory(territory_id, faction_id)` write (**G-1 addendum required**); `territory_contested` signal subscription; ownership-changed signal subscription (E-7) |
| Unit Movement (#12) | Designed | `unit_territory_entered` signal subscription; `get_unit_territory(unit_id) → String` read (**G-2 addendum required**) |
| Combat System (#14) | Not Started | Territory Claiming notifies Combat System after `territory_contested` fires (garrison assault); exact notification mechanism to be defined in Combat System GDD |

**Systems that depend on this GDD (downstream):**

| System | GDD Status | What Is Expected |
|--------|-----------|-----------------|
| Territory Entry View (#19) | Not Started | Reads `claim_ui_visible`, button labels, and `revert_remaining(t)` from Territory Claiming to render claim prompt and countdown; Territory Entry View's GDD must document this dependency |
| Globe View (#16) | Not Started | Reads `revert_active` and `revert_remaining(t)` per territory to display revert indicator on globe; Globe View's GDD must document this dependency |
| Settlement System (#15) | Not Started | "Assault Settlement" path implies a settlement-specific combat resolution; Settlement System's GDD must document how it interfaces with Territory Claiming's `territory_contested` handoff |
| Win Condition Tracker (#18) | Not Started | Territory ownership changes (NEUTRAL→SECURED, SECURED→NEUTRAL) feed into territory-count win conditions; Win Condition Tracker subscribes to Territory State's ownership-changed signal, not directly to Territory Claiming — but the causal chain runs through this system |

**Bidirectional notes:**

- Territory State (#8) is both upstream (read + write) and receives writes from Territory Claiming. Territory State's GDD must add Territory Claiming as a downstream caller in its Dependencies section.
- Unit Movement (#12) GDD Dependencies section currently does not list Territory Claiming. It must be updated to reflect that Territory Claiming subscribes to `unit_territory_entered` and will call `get_unit_territory`.
- Game Session Lifecycle (#1) GDD Dependencies section must be updated to add Territory Claiming as a subscriber.

**Blocking GDD addenda required before implementation:**

| Gap | Affected GDD | Required Addition |
|-----|-------------|------------------|
| G-1 | Territory State (#8) | `relinquish_territory(territory_id, faction_id)` — 5th write entry point |
| G-2 | Unit Movement (#12) | `get_unit_territory(unit_id) → String` — new read method |
| G-3 | Game Session Lifecycle (#1) | `unit_deregistered(unit_id)` — deregistration signal (confirm or add) |

## Tuning Knobs

**TK-1 — `CLAIM_THRESHOLD`**

| Property | Value |
|----------|-------|
| Default | `2` |
| Type | `const int` |
| Safe range | 1–4 |
| Location | Exported constant on Territory Claiming node or `balance/territory.tres` resource |

*What it affects*: The commitment cost of claiming. At 2, a player must send two units into neutral territory — sacrificing mobility for acquisition. At 1, any lone infantry can claim any territory instantly — claiming becomes too frictionless and the strategic weight of expansion is lost. At 3, claiming requires a small force that is harder to assemble, slowing early expansion and increasing the penalty for overextension. At 4, claiming is a significant commitment; only recommended for very slow-paced playtesting.

*Do not set below 1*: A threshold of 0 is meaningless (claim is always available). Do not set above 5; at that level the MVP map with 5 territories and 3 starting units per player makes claiming effectively impossible.

---

**TK-2 — `REVERT_WINDOW_SECONDS`**

| Property | Value |
|----------|-------|
| Default | `30.0` |
| Type | `const float` |
| Safe range | 10.0–120.0 seconds |
| Location | Exported constant on Territory Claiming node or `balance/territory.tres` resource |

*What it affects*: The risk and forgiveness of the occupation rule. At 30 seconds, a player who briefly pulls all units for an attack has a half-minute to respond — enough to feel the pressure without instant punishment. At 10 seconds, territory is extremely fragile and any multi-front engagement risks losing claimed land; creates high tension but may feel unfair in fast-paced games. At 120 seconds, the occupation rule becomes nearly toothless — a player can fully abandon territory for two minutes without consequence, undermining Pillar 2 (Every Strategic Move Has Weight).

*Playtest targets*: The window should be long enough that players notice the countdown and can react, but short enough that leaving territory unguarded is a genuine risk. 30 seconds is the recommended starting value. Adjust based on average unit travel time between territories (if travel takes >30 seconds, the window must be longer or recovery becomes impossible).

---

**TK-3 — Traversal Time Safety Bound (design constraint, not a separate constant)**

`REVERT_WINDOW_SECONDS` must always be set ≥ 1.5× the maximum observed traversal time between adjacent territories. If Unit Movement tuning changes `movement_speed` significantly, recheck this bound. Failing to respect it makes the occupation rule mechanically impossible to satisfy when a player is caught between territories.

*Formula*: `REVERT_WINDOW_SECONDS >= 1.5 × max_adjacent_traversal_time_seconds`

*Example*: At `movement_speed = 1.0` and typical adjacent territory distance = 12 cells at 0.5 s/cell → 6 seconds traversal. Minimum safe window: 9 seconds. Default 30 seconds provides 5× safety margin.

## Visual/Audio Requirements

### Visual Requirements

**V-1 — Claim Prompt Widget**
A UI button pair ("Claim Territory" / "Pass Through" or variant — see C.5) appears in Territory Entry View (#19) when claim eligibility is met. Requirements:
- Must be clearly legible against the parchment-map terrain background.
- Must be visually distinct from standard movement/action buttons (different color, border, or positioning).
- Must show the correct label pair for the scenario (neutral/garrison/enemy) without the player needing to infer from context.
- Must disappear immediately on any click (Claim, Pass Through, or exterior dismiss).
- The widget is player-local — each player's client renders only their own faction's prompt.

**V-2 — Faction Color Ink Spread (Claim Payoff Animation)**
When a territory transitions NEUTRAL → SECURED, the faction color fills the territory in a directional spread animation. From the Player Fantasy: *"Vermilion bleeds outward from the unit token across the parchment — crawling along the ridge lines."* Requirements:
- Animation originates from the approximate world-space center of the claiming units.
- Spreads along the territory border geometry until the entire territory is covered.
- Duration: 0.8–1.5 seconds. Fast enough to feel immediate; slow enough to be legible and satisfying.
- Uses faction color from Faction Data (#2).
- The animation runs simultaneously on both players' clients (not client-local).
- The ink spread is a one-time arrival animation; the territory remains filled with faction color afterward.
- Compatibility renderer constraint: must be achievable via a shader on the territory mesh or a UV-animated texture, not a compute shader.

**V-3 — Revert Countdown Indicator (Globe View)**
When `revert_active` is `true` for a territory, Globe View (#16) displays a countdown indicator on that territory's globe representation. Requirements:
- Shows remaining seconds as a numeric countdown (e.g., "29s", "14s").
- Displays on both players' views simultaneously — the revert state is not hidden information.
- Countdown ring or border pulse on the territory token/tile to visually distinguish from normal SECURED state.
- Color: faction color draining or desaturating as the countdown approaches zero.

**V-4 — Revert Countdown Indicator (Territory Entry View)**
Territory Entry View (#19) also displays the countdown in the zoomed-in view. Requirements:
- Larger, more prominent than the Globe View indicator (player is zoomed in to this territory).
- Includes a visual timer bar or ring in addition to the numeric countdown.
- When `revert_remaining(t) < 10.0`, intensify the visual warning (e.g., color shift to red, pulsing border).

**V-5 — Territory Reverts to NEUTRAL (Animation)**
When `relinquish_territory` fires and SECURED → NEUTRAL transition completes:
- Faction color drains from the territory in a reverse animation (opposite of V-2).
- Duration: 0.5–1.0 seconds. Should feel like a loss — the ink retreating.
- Territory returns to neutral parchment color.

**V-6 — CONTESTED State Visual**
When a garrison assault claim initiates (NEUTRAL + garrison → CONTESTED):
- A distinct CONTESTED visual state appears on the territory (crosshatch, conflict icon, or animated border tension) — exact spec owned by Territory State GDD.
- Territory Claiming's visual responsibility ends at showing the "Assault Settlement" prompt. The CONTESTED state rendering is Territory State's domain.

### Audio Requirements

**A-1 — Claim Prompt Appearance**
A subtle UI chime or notification sound plays when the Claim prompt appears. Requirements:
- Short (0.1–0.3 s). Non-intrusive — this fires frequently and must not interrupt focus.
- Player-local: plays only on the client whose faction triggered eligibility.

**A-2 — Claim Confirmed (Neutral → SECURED)**
A satisfying "expansion" sound plays when a neutral territory is successfully claimed. Requirements:
- Paired with the V-2 ink spread animation — sound should sync to the spread start.
- Distinct, memorable, and faction-appropriate (tied to faction's audio palette — defined in art bible).
- Duration: 1.0–2.0 seconds. Can fade under background music.

**A-3 — Assault Settlement Initiated**
A combat-initiating sound plays when "Assault Settlement" is clicked. Requirements:
- More aggressive tone than A-2 — this is conflict, not expansion.
- Serves as audio confirmation that a garrison assault has begun; handoff to Combat System (#14) audio from this point.

**A-4 — Revert Countdown Warning**
An audio cue plays when `revert_active` becomes `true`. Requirements:
- Low, tension-building tone for the owning player's client.
- A second, softer "opportunity alert" tone for the opposing player's client (they should know a territory is unguarded).
- If the countdown has not been resolved by the halfway point (`revert_remaining < REVERT_WINDOW_SECONDS / 2`): a secondary escalating pulse begins (every ~5 seconds, increasing in urgency).

**A-5 — Revert Completed (SECURED → NEUTRAL)**
A distinct "lost territory" sound plays on the owning player's client when `relinquish_territory` fires. Requirements:
- Clearly negative/loss tone. Must be distinguishable from the claiming sound.
- A softer corresponding "territory available" cue on the opposing player's client.

## UI Requirements

**UI-1 — Claim Prompt Placement and Layout**
The claim prompt appears in Territory Entry View (#19) when the player is zoomed into the territory where their units meet the claiming threshold. Layout requirements:
- Positioned in a dedicated "territory action" zone — not overlapping the unit tokens or terrain grid.
- Two buttons presented side by side: primary action (e.g., "Claim Territory") and secondary action ("Pass Through"), visually distinguished by prominence (primary: filled button; secondary: outlined or subdued).
- Button labels are fully spelled out — no icon-only presentation. The action must be self-explanatory on first encounter.
- Minimum tap target size: 44×44 dp (touch compliance per platform accessibility standards). This is required for both web (mouse) and future mobile (touch).

**UI-2 — Prompt Appearance Timing**
The claim prompt must appear within one frame of the `unit_territory_entered` signal that pushes `C_present` to `CLAIM_THRESHOLD`. There is no intentional delay. If the player is not in Territory Entry View when the threshold is met (e.g., they are viewing Globe View), the prompt is not shown until they enter the relevant Territory Entry View.

> *Open question for UX/Territory Entry View GDD*: Should a notification or indicator appear on the Globe View to alert the player that a claim prompt is waiting in a territory they are not currently viewing? (See OQ-1.)

**UI-3 — Prompt Dismissal**
The prompt dismisses on:
- Clicking either button (Claim or Pass Through).
- The claiming threshold dropping below `CLAIM_THRESHOLD` (E-1 — prompt is withdrawn automatically; no player action needed).
- The territory's status changing (e.g., another faction claims it — race condition C.11 cleanup).
- The player navigating away from Territory Entry View (prompt state is preserved for re-entry; it reappears if eligibility conditions still hold).

The prompt does **not** auto-dismiss on a timer. It is not dismissed by clicking elsewhere on the map or terrain.

**UI-4 — Revert Countdown Display (Territory Entry View)**
When `revert_active` is `true` for the territory currently in view:
- A countdown timer appears prominently in the territory action zone (same area as the claim prompt, or above the unit display).
- Format: `"Territory undefended — reverts in Xs"` where X is `ceil(revert_remaining(t))`.
- Below 10 seconds: text color shifts to warning red; add pulsing animation on the surrounding border (V-4).
- The display is visible to both players when they are viewing this territory — it is not player-local.

**UI-5 — Revert Countdown Display (Globe View)**
On the Globe View, any territory with `revert_active = true` shows a compact countdown indicator on the territory token/tile:
- Numeric countdown in a small badge (e.g., "28s").
- Faction color of the owner desaturates progressively toward neutral as the timer runs (visual reinforcement of V-3).
- No "confirm" or dismissal interaction from Globe View — the player must enter Territory Entry View to address the situation.

**UI-6 — Post-Claim Feedback (Claim Button)**
Immediately after the player clicks "Claim Territory" or "Assault Settlement":
- Prompt dismisses.
- The ink spread animation (V-2) begins on the territory.
- No loading spinner or "confirming..." state is shown. The claim is optimistically applied on the local client (E-12). If rejected, the ink spread reversal (V-5 or equivalent) conveys the rollback.

**UI-7 — Touch Input Support**
All claim prompt interactions must be touch-compatible for future mobile support:
- No hover-dependent states (the prompt must be visible without a cursor hover).
- Buttons must meet the 44×44 dp minimum touch target (UI-1).
- No right-click or long-press required for any claiming interaction — all actions via single tap/click.

## Acceptance Criteria

### AC-CLAIM — Claiming Trigger

**AC-CLAIM-1**: Given a NEUTRAL territory with exactly 2 CLAIM-capable units belonging to faction A, the claim prompt appears within 1 frame of the second unit's entry. PASS if the prompt is visible; FAIL if it is absent or delayed.

**AC-CLAIM-2**: Given a NEUTRAL territory with exactly 1 CLAIM-capable unit belonging to faction A, no claim prompt appears. PASS if absent; FAIL if visible.

**AC-CLAIM-3**: Given a NEUTRAL territory with 2 non-CLAIM-capable units belonging to faction A, no claim prompt appears. PASS if absent; FAIL if visible.

**AC-CLAIM-4**: Given a NEUTRAL territory with 1 CLAIM-capable unit and 1 non-CLAIM-capable unit belonging to faction A, no claim prompt appears. PASS if absent; FAIL if visible.

**AC-CLAIM-5**: Given a SECURED territory owned by faction A, when faction A has 3 CLAIM-capable units present, no "Claim Territory" prompt appears. PASS if absent; FAIL if visible.

### AC-EXEC — Claim Execution

**AC-EXEC-1**: When the player clicks "Claim Territory" on a NEUTRAL territory with no garrison, Territory State transitions that territory to SECURED with the clicking faction as owner. PASS if `get_territory_status(t) == SECURED` and `get_territory_owner(t) == faction_a` immediately after the click; FAIL otherwise.

**AC-EXEC-2**: When the player clicks "Assault Settlement" on a NEUTRAL territory with a garrison, Territory State transitions that territory to CONTESTED (not SECURED). PASS if `get_territory_status(t) == CONTESTED`; FAIL if SECURED or NEUTRAL.

**AC-EXEC-3**: After clicking either Claim button, the claim prompt is dismissed. PASS if `claim_ui_visible[t][faction_id] == false` and no prompt is visible; FAIL if the prompt remains.

### AC-PASS — Pass Through Semantics

**AC-PASS-1**: When the player clicks "Pass Through" in a NEUTRAL territory where they have 2 CLAIM-capable units, the prompt dismisses and no ownership change occurs. PASS if `get_territory_status(t) == NEUTRAL` after the click; FAIL if SECURED.

**AC-PASS-2**: After Pass Through is clicked in territory T, a third CLAIM-capable unit of the same faction enters T. The claim prompt does NOT reappear. PASS if no prompt visible; FAIL if prompt reappears.

**AC-PASS-3**: After Pass Through is clicked in territory T, all CLAIM-capable units of that faction exit T. The suppression clears. The next time 2+ CLAIM-capable units of that faction enter T, the claim prompt appears. PASS if prompt reappears after re-entry; FAIL if it does not.

**AC-PASS-4**: A faction ignores the claim prompt (neither clicks Claim nor Pass Through). After 60 seconds, the prompt is still visible. PASS if prompt remains; FAIL if it auto-dismissed.

### AC-OCC — Occupation Rule

**AC-OCC-1**: When the last unit of the owning faction exits a SECURED territory, the revert countdown begins within 1 frame. PASS if `revert_active[t] == true` on the next frame; FAIL if not.

**AC-OCC-2**: When `revert_active` is true and an owning-faction unit re-enters before `REVERT_WINDOW_SECONDS` (30s), the countdown cancels and the territory remains SECURED. PASS if `revert_active[t] == false` after re-entry and status remains SECURED; FAIL otherwise.

**AC-OCC-3**: When the revert timer reaches `REVERT_WINDOW_SECONDS` (30s) with no owning-faction unit present, `get_territory_status(t)` returns NEUTRAL. PASS if NEUTRAL; FAIL if SECURED.

**AC-OCC-4**: A non-CLAIM-capable unit is the only unit of the owning faction in a SECURED territory. The revert countdown does NOT start. PASS if `revert_active[t] == false`; FAIL if countdown starts.

### AC-VIS — Visibility

**AC-VIS-1**: The revert countdown is visible to both players simultaneously. In a two-player session, when `revert_active` is true for territory T, both players' Globe View and Territory Entry View display the countdown. PASS if both clients show it; FAIL if only one client shows it.

**AC-VIS-2**: The claim prompt is player-local. Faction A's prompt is not visible on faction B's client. PASS if absent on faction B's client; FAIL if visible.

### AC-EDGE — Edge Case Acceptance

**AC-EDGE-1**: When 2 CLAIM-capable units are in a NEUTRAL territory and the prompt is visible, one unit exits. The prompt dismisses automatically without player input. PASS if prompt disappears immediately on unit exit; FAIL if it remains.

**AC-EDGE-2**: At `match_cancelled`, all revert timers stop and all claim prompts are dismissed. PASS if `revert_active[t] == false` for all territories and no prompts visible after `match_cancelled` fires; FAIL otherwise.

**AC-EDGE-3**: Simultaneous claim scenario: both factions click Claim on the same NEUTRAL territory within the same frame. Exactly one faction's claim succeeds. The territory is SECURED by one faction only — no double-ownership state. PASS if status is SECURED with exactly one owner; FAIL if territory is in any other state or no owner is set.

## Open Questions

**OQ-1 — Globe View Notification for Pending Claim Prompt**
When a faction's units meet claiming eligibility in a territory, but the player is currently viewing the Globe View (not Territory Entry View), they will not see the claim prompt. Should a notification or badge appear on the Globe View territory token to alert the player that a claim action is available?

*Stakes*: Without notification, a player could miss a claiming opportunity entirely if they are not watching the right view. With notification, the globe becomes noisier and may distract from strategic overview.

*Decision needed by*: Globe View GDD (#16) or Territory Entry View GDD (#19).

---

**OQ-2 — Unit Deregistration Signal on Game Session Lifecycle**
Territory Claiming requires a `unit_deregistered(unit_id)` signal (or equivalent) from Game Session Lifecycle (#1) to handle unit destruction while in territory (E-2, G-3). It is not confirmed whether this signal already exists in Game Session Lifecycle's current design.

*Blocker*: Must check Game Session Lifecycle GDD and either confirm the signal name or add it as an addendum before Territory Claiming can be implemented.

---

**OQ-3 — Territory State Ownership-Changed Signal Name**
Territory Claiming subscribes to Territory State's "ownership-changed" signal in two scenarios (E-7 — combat resolution cleanup; E-6 — revert fire). The exact signal name and payload are not confirmed.

*Blocker*: Territory State GDD must confirm or add this signal (alongside the G-1 `relinquish_territory` addendum). Territory Claiming assumes it exists; if not, Territory State GDD requires an additional addendum.

---

**OQ-4 — "Attack Territory" Prompt Scope**
The claim prompt for an enemy SECURED territory ("Attack Territory" | "Move Through") is listed as a C.5 scenario but the full mechanics are deferred to Combat System (#14). It is unclear whether Territory Claiming owns the prompt's appearance logic or if entering an enemy territory should be handled entirely by Combat System with no Territory Claiming involvement.

*Decision needed by*: Combat System GDD (#14). If Combat System owns the entry-into-enemy-territory flow entirely, Territory Claiming's C.5 row 3 should be removed and the cross-system note updated.

---

**OQ-5 — Variable Claim Threshold Per Territory**
Currently `CLAIM_THRESHOLD = 2` is a global constant. Should larger territories require more units to claim (e.g., a large coastal territory requires 3 CLAIM units; a small ridge pass requires only 2)?

*Stakes*: Per-territory thresholds would add strategic nuance — difficult territories are harder to claim — but significantly increase balancing complexity in MVP. Global constant is simpler and allows cleaner playtest tuning.

*Recommendation*: Keep global constant for MVP. Revisit as a Vertical Slice enhancement if playtesting reveals all territories feel equally easy to claim.

---

**OQ-6 — Claim Conflict Resolution Authority (Networking) [RESOLVED 2026-05-04]**

When both factions click Claim on the same territory simultaneously (C.11), "Territory State resolves atomically." In the originally-authored peer-to-peer WebSocket architecture, who arbitrates the race?

**RESOLUTION** (per Multiplayer Networking #26 GDD, MN-6 race arbitration rule):

The networking architecture is **server-authoritative with a relay process** (NOT peer-to-peer). The relay is the single source of truth. Both clients send `request_claim(territory_id, faction_id)` as `@rpc("any_peer", "call_remote", "reliable")` intent RPCs to the relay. The relay processes RPCs in arrival order:

- **First-arrival**: relay calls `Territory_State.register_claim()`. Per Territory State C.4.1, NEUTRAL → CONTESTED with first faction as `contesting_faction_id`. Broadcast `_rpc_territory_contested` to both clients.
- **Second-arrival**: relay calls `Territory_State.register_claim()` again. Per Territory State C.4.2 (territory now CONTESTED), the second claim is rejected by the existing rules — no state change. Broadcast nothing additional (or a per-peer `_rpc_claim_rejected` for UI cleanup).

This eliminates the race entirely without timestamp comparison, deterministic tiebreaker, or peer-to-peer arbitration. The single-source-of-truth model is the load-bearing architectural simplification.

The original three candidate options (server-authority per territory, timestamp comparison, deterministic tiebreaker) are no longer needed — the relay-as-authority architecture provides server-authority for all territories implicitly, at the network layer rather than at gameplay-logic layer.

*See*: Multiplayer Networking GDD MN-6, MN-10, AC-MN-RACE-01.

---

**OQ-7 — Claiming from Non-Territory-Entry View**
If a player's 2 CLAIM units enter a neutral territory while the player is in Globe View, when they enter Territory Entry View for that territory, the claim prompt should appear. Does the prompt appear immediately on Territory Entry View open, or only after the next `unit_territory_entered` signal?

*Stakes*: The prompt must be persistent state, not event-driven display. Territory Claiming's `claim_ui_visible` flag ensures it — Territory Entry View should check `claim_ui_visible` on open, not only react to signals. This requires confirmation in Territory Entry View GDD (#19).
