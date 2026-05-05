# Win Condition Tracker

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-05-02
> **CD Watch Items**: (1) TK-WCT-1 default 0.60 may need playtest tuning on 5-territory map — flag for balance pass; (2) OQ-WCT-2 disconnect resolution for #26 must treat both win paths symmetrically; (3) G-7 BLOCKING before WCT enters build — verify GSL signal ordering; (4) ~~Add Victory Screen as Presentation-layer system to systems index~~ **RESOLVED 2026-05-03 — Victory Screen added as #33 (MVP, Presentation layer)**
> **Author**: User + Agents (game-designer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 3 (Patience Is Rewarded, Aggression Is Viable), Pillar 4 (Legible Complexity)

## Overview

Win Condition Tracker is the referee of Empire Globe — the system that watches the state of the world and declares when someone has won. It is a pure observer: it subscribes to signals from Territory State, evaluates two win conditions, and emits `victory_achieved(winner_faction_id, reason)` when either is satisfied. It never writes to any other system and never calls `end_match()` directly. Game Session Lifecycle receives `victory_achieved` and transitions the match to `MATCH_OVER`.

Two win conditions are always live simultaneously. **Capital conquest**: when a player's capital territory changes ownership via `capital_conquered`, the conquering player wins. This is the aggressive path — a single decisive strike that ends the game instantly. **Territory control threshold**: when a player's SECURED territory count meets or exceeds `TERRITORY_WIN_THRESHOLD` (a tunable percentage of all territories), they win. This is the patient path — slow encirclement that ends the game without a single decisive moment.

At initialization, Win Condition Tracker queries Territory State for the full territory roster (`territory_state_initialized` signal) to establish the total territory count (denominator for % calculation). It then listens to every `ownership_changed` and `capital_conquered` signal for the duration of the match. When either condition is satisfied, it emits `victory_achieved` once and stops evaluating. It does not declare draws or partial victories — in MVP, every match ends with exactly one winner.

From the player's perspective: the win conditions are what give every map decision its strategic character. A player who ignores their opponent's capital is betting their economy will outrace them. A player who races for the capital is betting on a decisive strike before their opponent builds enough territory advantage to win by %. Neither strategy is obviously correct — and the moment of victory, whether it arrives as a signal-chain cascade from a single territory falling or as the quiet crossing of a percentage threshold, is the game's most legible statement that what you did mattered.

## Player Fantasy

Every match in Empire Globe ends one of two ways, and they feel nothing alike.

**Capital conquest** is a thunderclap. The moment your units take the opponent's Town Hall, the globe lurches — their capital's relief sinks, ink bleeds across the atlas in real time, and a date is stamped into the historical record as if by a historian's pen. The game ends *immediately*, with shock, with finality. It doesn't matter that your opponent held three territories; they held the wrong three.

**Territory % control** is a slow tide. You have been accumulating — claiming, holding, defending — and the threshold tips like a page turning. There is no single decisive moment; there are dozens of small ones, each one adding to the inevitable total. When victory arrives by territory %, the globe doesn't lurch. It settles. Your colors are simply *everywhere*, and the atlas records it.

Both wins are legitimate. Both use the same visual language — carved relief, ink, parchment, the atlas as historical artifact. But they feel completely different, because the two strategies feel different to play. The capital-hunt is a gamble on a single decisive strike; the territorial accumulation is a bet that patience will outlast aggression. The Win Condition Tracker's fantasy is to make both endings *legible at the moment they arrive* — the player who wins understands why, and the player who loses can see the shape of their defeat in the atlas the game is writing.

Two endings. One globe. The game asks which page of history you will author.

## Detailed Design

### Core Rules

**Initialization**

WR-1: Win Condition Tracker is a pure observer. It never calls methods on any other system. All output is via the single signal `victory_achieved`. It subscribes to exactly four signals across two systems.

WR-2: Signal subscriptions (established at scene-ready, before match begins):

| Signal | Source | Fires When |
|--------|--------|------------|
| `match_setup_ready(player_faction_ids: Array[String])` | Game Session Lifecycle | Match configuration is locked; player factions are known |
| `territory_state_initialized(all_records: Array[TerritoryRecord])` | Territory State | Territory roster and initial ownership is established |
| `ownership_changed(territory_id, old_owner, new_owner, new_status)` | Territory State | Any territory changes hands or status |
| `capital_conquered(territory_id, old_owner, new_owner)` | Territory State | A player's capital territory changes hands |

WR-3: **On `match_setup_ready`**: Store the two player faction IDs in `_player_faction_ids`. This signal must arrive before `territory_state_initialized`. If `territory_state_initialized` fires while `_player_faction_ids` is empty, log an error and remain in NOT_INITIALIZED — this is a GSL signal ordering bug, not a Win Condition Tracker failure.

WR-4: **On `territory_state_initialized`**: Scan all territory records to establish:
- `total_territory_count` — count of all territories in the match
- `win_threshold_count` — `ceil(total_territory_count × TERRITORY_WIN_THRESHOLD)`
- `secured_counts` — per player faction, count of currently SECURED territories (capitals at match start are SECURED and owned by their faction)
- `capital_territories` — Dictionary mapping each player faction ID to its capital territory ID

Transition to ACTIVE after all fields are established. Win condition evaluation begins immediately.

**Win Condition 1 — Capital Conquest**

WR-5: When `capital_conquered(territory_id, old_owner, new_owner)` is received in ACTIVE state, Win Condition Tracker validates that `territory_id` is in `capital_territories.values()`. If valid, call `_emit_victory(new_owner, "capital_conquest")`.

WR-6: `_emit_victory(winner_faction_id: String, reason: String)` executes in strict order:
1. Set `_state = MATCH_ENDING` — the guard is now active; all subsequent signals are silently dropped.
2. Emit `victory_achieved(winner_faction_id, reason)`.

The guard must be set **before** the emission. If any signal handler fires during the emission (e.g., a cascading `ownership_changed`), it hits the MATCH_ENDING guard and drops. This eliminates race conditions without requiring deferred evaluation.

**Win Condition 2 — Territory Control Threshold**

WR-7: Win Condition Tracker maintains `secured_counts: Dictionary[String → int]` mapping each player faction ID to its current count of SECURED (not CONTESTED) territories.

WR-8: On `ownership_changed(territory_id, old_owner, new_owner, new_status)` in ACTIVE state, execute in order:
1. If `old_owner` is a player faction ID: `secured_counts[old_owner] -= 1`
2. If `new_owner` is a player faction ID AND `new_status == TerritoryStatus.SECURED`: `secured_counts[new_owner] += 1`
3. If `new_owner` is a player faction ID AND `new_status == TerritoryStatus.CONTESTED`: **do not increment** — CONTESTED territories are excluded from win evaluation.
4. For each player faction in `_player_faction_ids`: if `secured_counts[faction] >= win_threshold_count`, call `_emit_victory(faction, "territory_threshold")`.

WR-9: **CONTESTED territories do not count.** A territory must reach SECURED status before it contributes to a player's win count. This prevents a player from winning while a territory is still actively contested.

WR-10: Win Condition Tracker emits `victory_achieved` exactly once per match. MATCH_ENDING is a terminal state with no exit.

WR-11: No draws. In MVP every match has exactly one winner. If through a future rule change two players simultaneously hit the threshold in the same signal (structurally impossible with current Territory State design — see Edge Cases E-WCT-4), the lower faction ID string (alphabetical sort) is the tiebreaker. This rule exists for robustness; it should never fire in practice.

### States and Transitions

**States**

| State | Description |
|-------|-------------|
| `NOT_INITIALIZED` | Initial state. `match_setup_ready` may or may not have fired. `_player_faction_ids` may be populated, but territory counts are not yet established. No win evaluation occurs. |
| `ACTIVE` | Both initialization signals received and processed. Win conditions are evaluated on every incoming signal. |
| `MATCH_ENDING` | Terminal. `victory_achieved` has been emitted. All incoming signals (`ownership_changed`, `capital_conquered`) are silently dropped. A warning is logged for `capital_conquered` (E-CAP-01 audit trail). |

**Transitions**

| From | Trigger | Condition | To | On-Transition Action |
|------|---------|-----------|-----|---------------------|
| NOT_INITIALIZED | `match_setup_ready` | — | NOT_INITIALIZED (partial) | Store `_player_faction_ids`; init `secured_counts` dict keys |
| NOT_INITIALIZED | `territory_state_initialized` | `_player_faction_ids` not empty | ACTIVE | Compute `total_territory_count`, `win_threshold_count`, `secured_counts` values, `capital_territories` |
| NOT_INITIALIZED | `territory_state_initialized` | `_player_faction_ids` empty | NOT_INITIALIZED | Log error: "territory_state_initialized received before match_setup_ready — GSL signal ordering violation" |
| ACTIVE | `capital_conquered` | territory_id in `capital_territories.values()` | MATCH_ENDING | Set `_state = MATCH_ENDING`; emit `victory_achieved(new_owner, "capital_conquest")` |
| ACTIVE | `ownership_changed` | `secured_counts[faction] >= win_threshold_count` after update | MATCH_ENDING | Set `_state = MATCH_ENDING`; emit `victory_achieved(faction, "territory_threshold")` |
| MATCH_ENDING | `capital_conquered` | — | MATCH_ENDING | Log warning: "E-CAP-01 — capital_conquered after match end; discarded" |
| MATCH_ENDING | `ownership_changed` | — | MATCH_ENDING | Silent drop (no log — this fires frequently and would spam) |

**Internal Data Structure**

```
_state: Enum { NOT_INITIALIZED, ACTIVE, MATCH_ENDING }
_player_faction_ids: Array[String]       # exactly 2 entries after match_setup_ready
total_territory_count: int               # immutable after territory_state_initialized
win_threshold_count: int                 # ceil(total × TERRITORY_WIN_THRESHOLD), immutable after init
secured_counts: Dictionary               # {faction_id: int}, player factions only
capital_territories: Dictionary          # {faction_id: territory_id}, player factions only
```

### Interactions with Other Systems

| System | Direction | Interface | Data Exchanged | Notes |
|--------|-----------|-----------|---------------|-------|
| Game Session Lifecycle | **Inbound** | Signal `match_setup_ready(player_faction_ids: Array[String])` | Two player faction IDs | Must precede `territory_state_initialized`; requires G-7 addendum to GSL |
| Territory State | **Inbound** | Signal `territory_state_initialized(all_records: Array[TerritoryRecord])` | Full territory roster at match start | Establishes all counts; triggers ACTIVE transition |
| Territory State | **Inbound** | Signal `ownership_changed(territory_id, old_owner, new_owner, new_status)` | Per-territory ownership delta with TerritoryStatus | new_status SECURED vs CONTESTED determines whether count changes |
| Territory State | **Inbound** | Signal `capital_conquered(territory_id, old_owner, new_owner)` | Capital ownership change | Triggers instant capital conquest win |
| Game Session Lifecycle | **Outbound** | Signal `victory_achieved(winner_faction_id: String, loser_faction_id: String, reason: String)` | Winner + loser + reason string | Emitted exactly once; GSL transitions match to MATCH_OVER. **Signal signature revised 2026-05-04** — see WR-EXT-1 addendum at end of document. |
| Multiplayer Networking (#26) | **Outbound (transport)** | Same `victory_achieved` signal — Multiplayer transports relay→clients via `_rpc_victory_achieved` (reliable). Both clients receive and re-emit locally. | Pure transport role | Per Multiplayer #26 MN-5; this transport is implicit in the relay-and-clients architecture. |

**reason string values:**
- `"capital_conquest"` — a player's capital territory was taken
- `"territory_threshold"` — a player holds ≥ `win_threshold_count` SECURED territories

Win Condition Tracker makes zero outbound method calls. It does not call `end_match()`, `get_territories()`, or any method on any system. All output flows through `victory_achieved`.

> **GDD Addendum G-7 — Game Session Lifecycle** (#1): Add signal `match_setup_ready(player_faction_ids: Array[String])`. Must be emitted after player factions are confirmed but **before** Territory State emits `territory_state_initialized`. Win Condition Tracker depends on receiving faction IDs before the territory scan fires. Verify GSL signal ordering guarantees this sequencing.

## Formulas

**F-WCT-1 — Territory Win Threshold Constant**

```
TERRITORY_WIN_THRESHOLD = 0.60  (float, range: 0.51–0.90)
```

*The minimum fraction of all territories a player must hold as SECURED to win by territory control. Set above 0.50 to require a genuine majority. Set below 0.90 to ensure the condition is reachable before the match becomes a stalemate.*

---

**F-WCT-2 — Win Threshold Count (computed at initialization)**

```
win_threshold_count = ceil(total_territory_count × TERRITORY_WIN_THRESHOLD)
```

| Variable | Type | Source | Description |
|----------|------|--------|-------------|
| `total_territory_count` | int | Territory State `territory_state_initialized` | Total number of territories in the match (all variants) |
| `TERRITORY_WIN_THRESHOLD` | float | Tuning Knob TK-WCT-1 | Fraction required to win; default 0.60 |
| `win_threshold_count` | int | Computed at init; immutable | Minimum SECURED territory count to trigger `victory_achieved` |

`win_threshold_count` is computed once and never changes during the match. Changes to territory count mid-match are not possible in MVP (no territory creation or destruction).

**Example — 5-territory MVP map:**
```
win_threshold_count = ceil(5 × 0.60) = ceil(3.0) = 3
```
Each player starts owning 1 territory (their capital). They need 3 SECURED territories to win. Starting state: 1 each, 3 neutral. A player must capture at least 2 neutral territories and defend them to SECURED status.

**Example — alternative map with 7 territories:**
```
win_threshold_count = ceil(7 × 0.60) = ceil(4.2) = 5
```

---

**F-WCT-3 — Secured Count Update (applied on every `ownership_changed`)**

```
Δsecured_counts[old_owner] = -1   if old_owner ∈ _player_faction_ids
Δsecured_counts[new_owner] = +1   if new_owner ∈ _player_faction_ids AND new_status == SECURED
Δsecured_counts[new_owner] = 0    if new_owner ∈ _player_faction_ids AND new_status == CONTESTED
```

| Variable | Type | Source | Description |
|----------|------|--------|-------------|
| `old_owner` | String | `ownership_changed` signal | Faction ID losing the territory ("neutral" is valid) |
| `new_owner` | String | `ownership_changed` signal | Faction ID gaining the territory ("neutral" is valid) |
| `new_status` | TerritoryStatus enum | `ownership_changed` signal | SECURED or CONTESTED |
| `_player_faction_ids` | Array[String] | Stored from `match_setup_ready` | The two player faction IDs; "neutral" is never in this set |

**Domain constraints:**
- `secured_counts[faction]` ≥ 0 always (a player cannot have negative SECURED territories)
- `secured_counts[faction]` ≤ `total_territory_count` always
- For MVP 2-player match: `secured_counts[A] + secured_counts[B]` ≤ `total_territory_count` (CONTESTED territories are owned by neither for count purposes)

**Example — Player A takes a neutral territory (becomes SECURED):**
```
old_owner = "neutral"  → no change to any secured_count (neutral not in _player_faction_ids)
new_owner = "faction_a", new_status = SECURED  → secured_counts["faction_a"] += 1
```
If Player A now holds 3 SECURED territories on the 5-territory map: `3 >= 3` → `_emit_victory("faction_a", "territory_threshold")`

**Example — Player A takes Player B's territory (enters CONTESTED, not yet SECURED):**
```
old_owner = "faction_b"  → secured_counts["faction_b"] -= 1
new_owner = "faction_a", new_status = CONTESTED  → no increment (CONTESTED)
```
Win condition not yet triggered. Player A must hold until SECURED is reached.

---

**F-WCT-4 — Capital Conquest Win (no formula — event-driven)**

Capital conquest is not a threshold calculation. It triggers immediately on `capital_conquered` with no numeric condition. No formula applies. See WR-5 and WR-6 for the handler specification.

## Edge Cases

**E-CAP-01 — Simultaneous Dual Capital Conquest**

*Scenario*: Both capitals are taken in rapid succession within the same frame (Player A takes Player B's capital while Player B's units take Player A's capital — two `capital_conquered` signals fire in the same processing cycle).

*Resolution*: GDScript processes signals synchronously and sequentially. The first `capital_conquered` handler calls `_emit_victory()`, which sets `_state = MATCH_ENDING` before emitting. The second `capital_conquered` handler fires, hits the MATCH_ENDING guard, logs the E-CAP-01 warning, and returns without emitting. The player whose signal was processed first wins. Signal order is determined by the Territory State signal emission order — this is authoritative and deterministic. No special handling is needed beyond the guard already defined in WR-6.

*Log line*: `"WinConditionTracker: E-CAP-01 — capital_conquered for [territory_id] received after victory_achieved already emitted. First-signal winner: [winner_faction_id]. Discarding."`

---

**E-WCT-2 — Territory Reverts to Neutral (Occupation Rule)**

*Scenario*: A player abandons a SECURED territory (all units leave), triggering the occupation rule. Territory State emits `ownership_changed(territory_id, old_owner="faction_a", new_owner="neutral", new_status=SECURED)`.

*Resolution*: `old_owner = "faction_a"` → `secured_counts["faction_a"] -= 1`. `new_owner = "neutral"` → "neutral" is not in `_player_faction_ids` → no increment. Territory is removed from Player A's count. Win condition is evaluated — no victory is triggered from this event unless the decrement somehow crosses a threshold (structurally impossible: decrement can only reduce counts).

---

**E-WCT-3 — Player Wins While Holding a CONTESTED Territory**

*Scenario*: Player A holds 2 SECURED + 1 CONTESTED territory. Player A's units in a fourth neutral territory achieve SECURED status (`ownership_changed` fires with `new_status=SECURED`). Player A now has 3 SECURED, which meets `win_threshold_count`.

*Resolution*: Win triggers correctly on the `ownership_changed` that brought the new territory to SECURED. The CONTESTED territory is irrelevant to the win condition — it is not counted. Victory is emitted with `"territory_threshold"` reason. This is correct behavior: the SECURED count is the only metric.

---

**E-WCT-4 — Simultaneous Territory Threshold Crossing from a Single Signal**

*Scenario*: Could both players hit `win_threshold_count` from a single `ownership_changed` signal?

*Analysis*: A single `ownership_changed` changes exactly one territory's ownership. This can decrement one faction's count and increment another's. For Player A to cross the threshold going up AND Player B to cross going up simultaneously from the same signal: Player B would need to gain a territory from the same signal that decrements Player A — but a territory cannot simultaneously belong to two players. This scenario is structurally impossible under the current Territory State model.

*Safeguard*: WR-11 defines an alphabetical faction ID tiebreaker for robustness. If this fires in production, it indicates a Territory State data corruption bug, not a Win Condition Tracker bug. Log: `"WinConditionTracker: E-WCT-4 — simultaneous threshold crossing detected; tiebreaker applied: [winner]. This indicates a Territory State data integrity issue."`

---

**E-WCT-5 — `capital_conquered` for Unknown Territory**

*Scenario*: `capital_conquered` fires with a `territory_id` that is not in `capital_territories.values()` — a data error or Territory State bug.

*Resolution*: Log an error and return without emitting `victory_achieved`. Do not crash. `"WinConditionTracker: E-WCT-5 — capital_conquered for territory [territory_id] which is not a registered capital. Ignoring. capital_territories: [dict]"` Win condition is not triggered — this is a defensive guard against Territory State data corruption.

---

**E-WCT-6 — `territory_state_initialized` Arrives Before `match_setup_ready`**

*Scenario*: GSL signal ordering bug: Territory State initializes before player factions are registered with Win Condition Tracker.

*Resolution*: `_player_faction_ids` is empty. Win Condition Tracker logs an error and stays in NOT_INITIALIZED. No territory counts are established. No win evaluation will occur. Match will proceed without win condition evaluation until the bug is fixed. `"WinConditionTracker: E-WCT-6 — territory_state_initialized received before match_setup_ready. Player faction IDs not yet known. Win evaluation is disabled for this match. Fix GSL signal ordering."` This is a GSL integration bug, documented in G-7.

---

**E-WCT-7 — secured_counts Underflow**

*Scenario*: `ownership_changed` fires for a territory where `old_owner = "faction_a"`, but `secured_counts["faction_a"]` is already 0. This would indicate the territory was not counted as SECURED for Player A (e.g., it was CONTESTED when they lost it) but Territory State is emitting it with a player as `old_owner`.

*Resolution*: `secured_counts["faction_a"]` must not go below 0. Before decrementing, check: if `secured_counts[old_owner] > 0`, decrement. Otherwise, log a warning and skip: `"WinConditionTracker: E-WCT-7 — secured_count underflow prevented for [faction_id]. Territory [territory_id] lost but was not counted as SECURED. Possible Territory State status inconsistency."` This is a defensive guard — valid Territory State behavior should never produce this condition.

---

**E-WCT-8 — `ownership_changed` Floods After Match End**

*Scenario*: After `victory_achieved` is emitted (state = MATCH_ENDING), cascading `ownership_changed` signals may fire as units continue moving or territory states settle.

*Resolution*: All `ownership_changed` signals in MATCH_ENDING are silently dropped — no log line, no processing. Logging every dropped signal would spam the console during the post-match transition. The MATCH_ENDING guard already handles this per WR-10.

---

**E-WCT-9 — Player Starts with Win-Count Territories (Impossible in MVP)**

*Scenario*: During `territory_state_initialized`, a player already holds `win_threshold_count` SECURED territories before the first `ownership_changed` fires.

*Analysis*: On the 5-territory MVP map, `win_threshold_count = 3`. Each player starts with 1 capital territory. Starting counts can never reach 3 at init. This scenario is impossible in MVP.

*Safeguard for future maps*: After completing the `territory_state_initialized` scan and transitioning to ACTIVE, immediately evaluate both players' starting counts. If any player meets the threshold, call `_emit_victory()`. This should never fire in practice, but it prevents a match from silently starting in a won state if map configuration is changed.

## Dependencies

**Upstream (Win Condition Tracker depends on these)**

| System | GDD | Interface | What WCT Needs |
|--------|-----|-----------|----------------|
| Game Session Lifecycle (#1) | `design/gdd/game-session-lifecycle.md` | Signal `match_setup_ready(player_faction_ids: Array[String])` | The two player faction IDs, delivered before territory scan (G-7 addendum) |
| Territory State (#8) | `design/gdd/territory-state-system.md` | Signals `territory_state_initialized`, `ownership_changed`, `capital_conquered` | All territory ownership events for the duration of the match |
| Faction Data (#2) | `design/gdd/faction-data.md` | Indirect — faction IDs flow through GSL `match_setup_ready` | Win Condition Tracker never reads Faction Data directly; faction IDs are strings sourced from GSL |

**Downstream (these depend on Win Condition Tracker)**

| System | GDD | Interface | What It Needs from WCT |
|--------|-----|-----------|------------------------|
| Game Session Lifecycle (#1) | `design/gdd/game-session-lifecycle.md` | Signal `victory_achieved(winner_faction_id, reason)` | Triggers the MATCH_OVER transition; passes winner info to end-match screen |

**GDD Addenda carried into this section**

| ID | Affected System | Change Required | Status |
|----|----------------|-----------------|--------|
| G-7 | Game Session Lifecycle (#1) | Add signal `match_setup_ready(player_faction_ids: Array[String])`; guarantee it fires before Territory State emits `territory_state_initialized` | **BLOCKING** before implementation |

**Design constraint**: Win Condition Tracker must never subscribe to signals from systems other than Territory State and Game Session Lifecycle. If a future win condition requires data from another system (e.g., unit count, resource total), that data must be routed through Territory State or GSL signals — or a new signal pathway must be designed as an addendum. Keeping Win Condition Tracker a two-source subscriber maintains its "pure observer" contract and prevents it from becoming a hub that breaks when any upstream system changes.

## Tuning Knobs

**TK-WCT-1 — TERRITORY_WIN_THRESHOLD**

| Attribute | Value |
|-----------|-------|
| **Default** | `0.60` (60%) |
| **Type** | float |
| **Safe Range** | `0.51` – `0.90` |
| **Hard Floor** | `0.51` — must be above 50% or either player could win without holding a majority |
| **Hard Ceiling** | `0.90` — at 90% of a 5-territory map, `win_threshold_count = ceil(5 × 0.90) = 5` — a player must hold every territory, eliminating the condition as a practical win path |
| **MVP Map Effect** | 0.51–0.59 → `win_threshold_count = 3` (no change); 0.60 → `win_threshold_count = 3`; 0.61–0.80 → `win_threshold_count = 4`; 0.81–1.00 → `win_threshold_count = 5` |
| **Gameplay Effect** | Lower → faster territory wins, earlier resolution; Higher → longer matches, more emphasis on capital hunt as the viable fast-path |
| **Pillar Alignment** | Pillar 3 (Patience Is Rewarded): lower values reward patient players sooner; higher values extend the patience requirement and make the capital hunt comparatively more attractive |

**What it changes**: The number of SECURED territories required to win by territory control. Because `ceil()` is applied, small float changes may have no effect on the computed integer threshold for a given map size. Verify actual `win_threshold_count` impact per map before adjusting.

**What it does NOT change**: Capital conquest win — that path is always a single decisive event, unaffected by this knob.

**No other tuning knobs in MVP.** Win Condition Tracker is intentionally minimal — two binary conditions, one threshold. Its tuning surface is deliberately narrow. If match length needs adjustment, the primary lever is TERRITORY_WIN_THRESHOLD combined with map size (total territory count).

## Visual/Audio Requirements

Win Condition Tracker emits `victory_achieved(winner_faction_id, reason)` and does nothing further. All visual and audio presentation is the responsibility of the Victory Screen system and Game Session Lifecycle. The requirements below define what must happen when `victory_achieved` is received — they constrain the Victory Screen design, not this system's implementation.

**Visual Requirements — Capital Conquest (`reason = "capital_conquest"`)**

| ID | Requirement |
|----|-------------|
| V-WCT-1 | The conquered capital territory must display an immediate visual state change on the globe — the loser's color ink recedes from that territory in real time (ink-drain animation) |
| V-WCT-2 | The winner's color must spread visibly across the globe from the conquered capital, even if they don't own all territories — a symbolic "wash" conveying the match is over |
| V-WCT-3 | The atlas date stamp must animate into view: a handwritten-style date inscription marking the moment of conquest. Duration: ≤ 1.5 seconds |
| V-WCT-4 | The loser's capital relief must visually "sink" or desaturate — a clear signal that what mattered has fallen |
| V-WCT-5 | The transition must feel like a thunderclap — fast, unambiguous, and final. No gradual fade. The globe must react within one frame of `victory_achieved` |

**Visual Requirements — Territory Threshold (`reason = "territory_threshold"`)**

| ID | Requirement |
|----|-------------|
| V-WCT-6 | No single dramatic globe event. The victory state is conveyed by the existing territory colors — the winner's ink is already "everywhere" and the atlas simply confirms it |
| V-WCT-7 | A quiet visual confirmation: the atlas border around the winning territories pulses gently once (a single, slow breath-in/out) — legible but not explosive |
| V-WCT-8 | The atlas date stamp animates in, same style as V-WCT-3, but slower. Duration: ≤ 3 seconds |
| V-WCT-9 | The transition must feel like a page turning, not a thunderclap. The globe settles rather than lurches |

**Audio Requirements — Capital Conquest**

| ID | Requirement |
|----|-------------|
| A-WCT-1 | A single decisive stinger: heavy, brass-led, sudden. Should convey shock and finality. Duration: 2–4 seconds |
| A-WCT-2 | The ambient battle sounds must cut immediately on `victory_achieved` — silence, then the stinger. No crossfade. The abrupt cut is part of the emotional impact |
| A-WCT-3 | A secondary sound layer: the sound of the atlas pen writing — a scratching inscription sound timed to V-WCT-3's date stamp |

**Audio Requirements — Territory Threshold**

| ID | Requirement |
|----|-------------|
| A-WCT-4 | A measured resolution chord: strings or choir, not brass-led. Should convey inevitability, not shock. Duration: 3–5 seconds |
| A-WCT-5 | Ambient match sounds fade over 1–2 seconds before the chord — not a cut, a settling |
| A-WCT-6 | The atlas pen sound (same as A-WCT-3) plays, but slower — a deliberate inscription, not a rapid stamp |

**Implementation note**: The `reason` string in `victory_achieved` is the sole input the Victory Screen needs to select the correct visual and audio track. Two reasons, two distinct presentations. The Victory Screen must branch on `"capital_conquest"` vs `"territory_threshold"` and execute the appropriate suite.

## UI Requirements

Win Condition Tracker owns `victory_achieved`. All other win-progress UI is fed by Territory State signals — the HUD does not need Win Condition Tracker to expose a secondary data signal in MVP.

**HUD Territory Progress Indicator**

| ID | Requirement |
|----|-------------|
| UI-WCT-1 | A territory control progress indicator must be visible in the HUD throughout the match. It displays each player's current SECURED territory count versus `win_threshold_count`. Example: "3 / 3" with a fill indicator. |
| UI-WCT-2 | The indicator updates reactively on every territory ownership change — no polling, no manual refresh. The player must always see an accurate count. |
| UI-WCT-3 | The indicator must visually distinguish SECURED territories from CONTESTED territories. CONTESTED territories must not appear to count toward the total — players must understand that holding is not enough until SECURED. |
| UI-WCT-4 | Both players' counts must be visible simultaneously — a player must be able to see how close their opponent is to winning by territory control without opening a separate menu. |
| UI-WCT-5 | The `win_threshold_count` value (e.g., "3") must be readable in the indicator — players must know the target, not just their current position. |

**Data source**: The HUD subscribes to Territory State `ownership_changed` and `territory_state_initialized` signals directly to compute and display territory counts. Win Condition Tracker does not emit a `win_progress_updated` signal in MVP — the HUD replicates the count computation for display purposes. If this produces maintainability friction during implementation, a `win_progress_updated(secured_counts, win_threshold_count)` signal may be added to WCT as an addendum.

**Victory Announcement**

| ID | Requirement |
|----|-------------|
| UI-WCT-6 | When `victory_achieved` is received, the HUD must be hidden or dimmed within one frame — the victory presentation (Victory Screen) takes over. No gameplay UI should remain visible during the victory sequence. |
| UI-WCT-7 | The victory announcement must identify: (a) who won, (b) how they won ("by capital conquest" or "by territory control"), and (c) the final territory count for both players. |
| UI-WCT-8 | The loser must see a defeat acknowledgment — not just the winner's celebration. The defeat screen must show the loser's faction color, the winning condition, and their final territory count. |
| UI-WCT-9 | The `reason` string from `victory_achieved` drives the victory/defeat screen copy and visual presentation. Two distinct screen presentations are required — one per win type (see Visual/Audio Requirements). |

## Acceptance Criteria

All criteria are testable by a QA tester. Pass/fail is unambiguous.

**Initialization**

| ID | Criterion |
|----|-----------|
| AC-WCT-INIT-1 | Given `match_setup_ready(["faction_a", "faction_b"])` fires, then `territory_state_initialized` fires with 5 territory records: Win Condition Tracker transitions to ACTIVE with `total_territory_count = 5`, `win_threshold_count = 3`, `secured_counts = {faction_a: 1, faction_b: 1}` (each starts with their capital SECURED). |
| AC-WCT-INIT-2 | Given `territory_state_initialized` fires before `match_setup_ready`: Win Condition Tracker logs an error containing "GSL signal ordering violation" and remains in NOT_INITIALIZED. No `victory_achieved` is ever emitted in this match. |
| AC-WCT-INIT-3 | Given a map with 7 territories and TERRITORY_WIN_THRESHOLD = 0.60: `win_threshold_count = ceil(7 × 0.60) = 5`. Verified by reading Win Condition Tracker's internal state after `territory_state_initialized`. |

**Capital Conquest Win**

| ID | Criterion |
|----|-----------|
| AC-WCT-CAP-1 | Given Win Condition Tracker is ACTIVE: when `capital_conquered("capital_territory_b", "faction_b", "faction_a")` fires, `victory_achieved("faction_a", "capital_conquest")` is emitted within the same frame. |
| AC-WCT-CAP-2 | Given `victory_achieved` was already emitted: when a second `capital_conquered` fires, no second `victory_achieved` is emitted. The warning log line contains "E-CAP-01". |
| AC-WCT-CAP-3 | Given `capital_conquered("some_neutral_territory", "neutral", "faction_a")` fires (not a capital territory): `victory_achieved` is NOT emitted. An error log contains "E-WCT-5". |
| AC-WCT-CAP-4 | Given capital conquest win: Win Condition Tracker state is MATCH_ENDING. Subsequent `ownership_changed` signals are silently dropped — no second `victory_achieved` emits. |

**Territory Threshold Win**

| ID | Criterion |
|----|-----------|
| AC-WCT-TERR-1 | Given Player A holds 2 SECURED territories (`secured_counts["faction_a"] = 2`, `win_threshold_count = 3`): when `ownership_changed("territory_x", "neutral", "faction_a", SECURED)` fires, `victory_achieved("faction_a", "territory_threshold")` is emitted. |
| AC-WCT-TERR-2 | Given Player A's unit enters a contested territory (`ownership_changed("territory_x", "neutral", "faction_a", CONTESTED)`): `secured_counts["faction_a"]` does NOT increment. `victory_achieved` is NOT emitted even if Player A would otherwise hit the threshold. |
| AC-WCT-TERR-3 | Given Player A's contested territory becomes SECURED (`ownership_changed("territory_x", "faction_a", "faction_a", SECURED)`): `secured_counts["faction_a"]` increments by 1. If this brings the count to `win_threshold_count`, `victory_achieved` is emitted. |
| AC-WCT-TERR-4 | Given Player A abandons a SECURED territory (occupation rule — `ownership_changed("territory_x", "faction_a", "neutral", SECURED)`): `secured_counts["faction_a"]` decrements by 1. `victory_achieved` is NOT emitted (decrement cannot trigger a win). |
| AC-WCT-TERR-5 | Given Player A takes Player B's SECURED territory (`ownership_changed("territory_x", "faction_b", "faction_a", SECURED)`): `secured_counts["faction_b"]` decrements by 1 AND `secured_counts["faction_a"]` increments by 1 in the same handler call. |

**MATCH_ENDING Guard**

| ID | Criterion |
|----|-----------|
| AC-WCT-GUARD-1 | `victory_achieved` is emitted at most once per match across all test scenarios. No scenario produces two emissions. |
| AC-WCT-GUARD-2 | After `victory_achieved` is emitted: 10 additional `ownership_changed` signals are fired in simulation. `victory_achieved` is not emitted again. No error logs from these dropped signals. |

**Signal Ordering and Data Integrity**

| ID | Criterion |
|----|-----------|
| AC-WCT-DATA-1 | `secured_counts[faction]` never goes below 0 in any test scenario (including underflow edge case E-WCT-7). |
| AC-WCT-DATA-2 | `total_territory_count` and `win_threshold_count` are identical before and after 20 `ownership_changed` signals fire (they are immutable after init). |
| AC-WCT-DATA-3 | The sum `secured_counts["faction_a"] + secured_counts["faction_b"]` never exceeds `total_territory_count` in any test scenario. |

## Open Questions

**OQ-WCT-1 — HUD Territory Count Data Source (NON-BLOCKING)**

*Question*: Should Win Condition Tracker emit a secondary signal `win_progress_updated(secured_counts: Dictionary, win_threshold_count: int)` for HUD use, or should the HUD subscribe to Territory State `ownership_changed` directly and recompute counts independently?

*Current decision*: HUD subscribes to Territory State directly (MVP). Avoids expanding WCT's output surface.

*Escalation trigger*: If the HUD implementation team finds the duplicated count logic fragile or causes a bug where HUD counts drift from WCT's internal counts, add `win_progress_updated` as an addendum. Not blocking.

---

**OQ-WCT-2 — Network Disconnect During ACTIVE Match (BLOCKING for Multiplayer Networking #26)**

*Question*: If one player disconnects during an ACTIVE match, does Win Condition Tracker emit `victory_achieved` for the remaining player? Or does Multiplayer Networking (#26) handle disconnects before WCT is involved?

*Impact*: Multiplayer Networking owns the disconnect flow. It must decide whether to emit a synthetic GSL signal (`player_disconnected` → GSL → `victory_achieved` bypass) or whether WCT needs a `player_forfeited(faction_id)` signal subscription. This is not defined in MVP Win Condition Tracker — it is a Multiplayer Networking GDD concern. Flag for #26 design.

---

**OQ-WCT-3 — Town Hall Loss = Match End (RESOLVED — OQ-SS-4 closure)**

*Question (from Settlement System OQ-SS-4)*: Does losing a Town Hall always end the match?

*Resolution*: Yes. `capital_conquered` is emitted by Territory State when any capital territory changes hands. Win Condition Tracker receives `capital_conquered` → emits `victory_achieved(new_owner, "capital_conquest")` → GSL transitions to MATCH_OVER. This path is unconditional — losing your capital always ends the match in MVP. OQ-SS-4 is closed.

---

**OQ-WCT-4 — Victory Screen System (RESOLVED 2026-05-03)**

*Question*: No Victory Screen GDD exists in the systems index. Win Condition Tracker's Visual/Audio Requirements (Section H) and UI Requirements (Section I) specify detailed requirements for the post-match presentation, but no system owns their implementation.

*Resolution*: Victory Screen added as **system #33** (Presentation layer, MVP priority) to `design/gdd/systems-index.md`. It subscribes to `victory_achieved(winner_faction_id, loser_faction_id, reason)`, branches on `reason` ("capital_conquest" vs "territory_threshold"), and handles the full end-match presentation. Dependencies: #16 Win Condition Tracker, #21 UI Shell, #23 Audio Feedback. Design order position 19 (after #21 UI Shell). **Designed 2026-05-03** — see `design/gdd/victory-screen.md`.

---

## WR-EXT-1 Addendum — `victory_achieved` Signal Signature Extension (2026-05-04)

*Required by Victory Screen GDD (DG-VS-2)*

**The `victory_achieved` signal is extended to include the loser's faction ID.**

**Original signature** (deprecated):
```gdscript
signal victory_achieved(winner_faction_id: String, reason: String)
```

**New signature** (effective 2026-05-04):
```gdscript
signal victory_achieved(winner_faction_id: String, loser_faction_id: String, reason: String)
```

### Rationale

Victory Screen needs both faction IDs to render its symmetric body copy (`[Winner.name]` and `[Loser.name]` substitutions in VICTORY_BODY_CONQUEST and VICTORY_BODY_THRESHOLD strings). In a 2-player match, the loser is derivable by set-difference (the participating faction that is not the winner), but this fragile inference is replaced by an explicit signal field.

### Implementation Impact

- **WR-6 emit step**: When emitting `victory_achieved`, Win Condition Tracker now passes both faction IDs. The loser is the participating faction not equal to `winner_faction_id`. Internal helper:
  ```gdscript
  var loser_faction_id: String = ""
  for fid in _participating_faction_ids:
      if fid != winner_faction_id:
          loser_faction_id = fid
          break
  ```
- **Edge cases**: If `winner_faction_id` is unknown or matches no participating faction (E-31, E-32 in original document), `loser_faction_id` is set to empty string `""`. Victory Screen's E-VS-5 already handles this defensively.
- **All existing acceptance criteria** (AC-WCT-CAP-1, AC-WCT-TERR-1, etc.) continue to apply with the extended signal — testing should verify `loser_faction_id` is the non-winning participant.

### Cross-System Updates Required

- **Game Session Lifecycle (#1)**: receives the extended signal in C.5.2; passes through to its own `match_ended(winner_faction_id, elapsed_time_seconds)` — note that `match_ended` is NOT extended (it carries elapsed time, not loser ID; Victory Screen consumes both signals).
- **Multiplayer Networking (#26)**: `_rpc_victory_achieved` RPC signature extended to match.
- **Victory Screen (#33)**: DG-VS-2 closes. Set-difference fallback in VS-13 becomes unnecessary; rule may be simplified in next revision pass (deferred — current code can use the explicit `loser_faction_id` directly).

### Backward Compatibility

The original 2-parameter signature is deprecated. There is no live code yet (this is pre-implementation), so no migration shim is needed. The extended signature is the implementation contract from this addendum forward.
