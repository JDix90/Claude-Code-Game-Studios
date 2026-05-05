# Game Session Lifecycle

> **Status**: Complete — Revised 2026-05-02 (real-time simultaneous model)
> **Author**: User + Agents (game-designer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight), Pillar 3 (Patience Is Rewarded), Pillar 4 (Legible Complexity — Query API substrate), Pillar 5 (Ownership Feels Real — verdict frame)
> **Creative Director Review (CD-GDD-ALIGN)**: REVISED 2026-04-30 — 3 concerns resolved: Player Fantasy narrowed to rhythm + irrevocability; Pillar-2 watch note added to C.2.5 and E-37; TK-1 safe range tightened to 10–30 Gold (Pillar 1 protection).
> **Real-Time Revision**: 2026-05-02 — Hot-seat turn model replaced with real-time simultaneous online model. Turn State Machine removed. `CONNECTING` state added. `end_turn()` removed; `concede(faction_id)` added. Signals `turn_started`/`turn_ended` removed; `player_connected`/`player_disconnected`/`match_cancelled` added. Query API: `get_active_faction_id()`/`get_turn_state()`/`get_turn_number()` removed; `get_elapsed_time_seconds()` added. TK-2/TK-3 replaced with connection timeout and reconnect grace period.

## Overview

The Game Session Lifecycle system governs the complete lifespan of an Empire Globe match. It owns the match-level state machine — transitioning from pre-match setup through real-time simultaneous play to match conclusion — and manages each faction's Gold reserve and network connection state throughout. On match start, it initializes each participating faction's starting state: 3 Infantry placed in the faction's starting territory, 1 Town Hall, and a starting Gold reserve of 20 Gold. During play, both players act simultaneously in real time — there is no turn structure and no "active player." Either player may move units, claim territory, recruit Infantry, and initiate combat at any moment during `PLAYING`. The lifecycle system monitors for Win Condition Tracker's `victory_achieved` signal, a player's voluntary `concede()`, or a disconnection grace-period expiry, and transitions the match to its concluded state accordingly. In online play, it also manages the connection sequence: successful initialization begins a `CONNECTING` phase, and gameplay commences only when both players confirm their network connection. The lifecycle system holds no knowledge of claiming rules, combat resolution, or territory ownership — it is a coordinator, signal source, and connection manager, not a rule engine. All gameplay systems operate within its match boundaries.

## Player Fantasy

*Type: Indirect — players experience the effects, not the system*

In real-time simultaneous play, the session lifecycle creates something subtler than a turn rhythm — it creates **shared presence**. Both players inhabit the same map, acting at the same moment. There is no "waiting for your turn." The board is alive at all times, and every commitment to it is immediate.

What Session genuinely owns is still narrow and essential: a match begins cleanly when both players connect, both have full agency throughout play, and the match ends with a verdict neither player can appeal. Other systems — Territory Claiming, Combat, Win Conditions — fill this shared space with consequence. Session provides the frame — not the tick of a metronome, but the open clock both players run under simultaneously.

The match builds its arc without the structure of rounds. Early minutes feel like **potential** — both players are moving, territory is being claimed, but the board is still open. As the map fills, the tempo shifts: every unit order is a real-time risk, exposed to an opponent acting in the same moment. The late match is **pressure** — territory is scarce, Gold is spent, and the next claim might trigger a response before you've consolidated. When `victory_achieved` resolves the match, it arrives as a **verdict** — the proof of who read the geography more clearly and committed more decisively.

Session does not produce this arc. It guarantees the arc is possible by ensuring both players always have agency, and that the match's conclusion is absolute.

*Pillar 4 note*: Session's Query API (`get_match_state()`, `get_gold_reserve(faction_id)`, `is_match_active()`, `get_elapsed_time_seconds()`) ensures the match state is never hidden from any downstream system. The player always knows what Gold each side holds, how long the match has run, and whether play is live. This is the legibility infrastructure for Pillar 4 — not a player-facing mechanic, but the substrate that makes player-facing legibility possible.

*Pillars served*: Pillar 2 (real-time orders are immediate and consequential — no "I'll handle that next turn"), Pillar 3 (patient empire-builders and aggressive rushers coexist simultaneously — neither waits; both are constrained by the same clock), Pillar 4 (Query API makes match state legible at all times), Pillar 5 (the match verdict means ownership decisions accumulate toward a definitive outcome, not indefinite drift).

## Detailed Design

### Core Rules

#### C.1 Match Initialization Sequence

The following 10 steps execute in strict order before any player takes a turn. If any step fails, initialization halts entirely; an error message naming the failed step is emitted; all partially-initialized state is cleared; and Foundation data systems are returned to their `NOT_LOADED` state. No partial initialization is valid.

1. **Load Foundation data.** Load Faction Data, Map Data, and Unit Type Data in sequence. If any returns `is_loaded() == false`, halt with `"INIT_FAILED: [system] load error"`.
2. **Receive match setup input.** The pre-match setup screen provides a configuration specifying which 2 faction IDs are assigned to which player slot (0 or 1). Game Session does not select factions — it receives and validates the selection.
3. **Validate faction selection.** Both selected faction IDs must exist in Faction Data and have `is_player_faction == true`. Both must be distinct. Any failure halts with `"INIT_FAILED: invalid faction selection"`.
4. **Determine starting territories.** Query Map Data for territories where `is_capital == true`. Exactly 2 must exist. Assign the lexicographically lower `territory_id` to player slot 0 and the higher to player slot 1. Halt if the count is not exactly 2.
5. **Initialize Territory State.** Call Territory State initialization with map and faction data. Mark capital territories as owned by their assigned factions from the start; all other territories initialize as neutral. Halt if Territory State initialization fails.
6. **Place starting units.** For each player slot, place 3 Infantry units in the player's starting territory, owned by the player's faction. All 3 start stacked in the capital; they are not distributed. Halt if unit placement fails.
7. **Place starting settlements.** For each player slot, place 1 Town Hall (`capturable = false`) in the player's starting territory, owned by the player's faction. Halt if settlement placement fails.
8. **Set starting Gold reserves.** Each player faction receives 20 Gold. Gold reserves are owned by Game Session in MVP (Economy System #9 is Tier 2). Step T3 of the turn transition phase is the reserved hook for future income events.
9. **Await player connections — transition to CONNECTING.** Transition match state from `PRE_MATCH` to `CONNECTING`. Begin `CONNECTION_TIMEOUT_SECONDS` countdown (TK-2, default: 60s). Gameplay does not begin until both players confirm their network connection in Step 10. There is no "first player" in real-time simultaneous play — both players have agency from the moment `PLAYING` begins.
10. **Both connections confirmed — emit match start and transition to PLAYING.** When both player connections are confirmed by the network layer, transition match state from `CONNECTING` to `PLAYING`. Emit `match_started(faction_ids: Array[String], local_faction_id: String)` with both participating faction IDs and the local player's faction ID (the faction this client controls — see C.5.6). Record `match_start_time_unix` for elapsed-time tracking. If `CONNECTION_TIMEOUT_SECONDS` expires before both players connect, emit `match_cancelled("timeout")`, clear all initialization state, return Foundation data to `NOT_LOADED`, and return to `PRE_MATCH`.

> **Signal signature revised 2026-05-04**: `match_started` now carries `local_faction_id` per Victory Screen DG-VS-1 and UI Shell win/loss framing requirements. Consumers (UI Shell, Victory Screen) read this to determine local-player identity for win/loss framing without needing a separate query. On the relay (Multiplayer Networking #26), the relay emits one `_rpc_match_started(faction_ids, local_faction_id_for_this_peer)` per client with the appropriate `local_faction_id` substituted for each peer.

---

#### C.2 Real-Time Play

**C.2.1 — Simultaneous agency.** During `PLAYING`, both players have full gameplay agency at all times. There is no "active player." There is no "whose turn it is." Both players may issue commands to their own units concurrently.

**C.2.2 — Legal actions during play.** Both players may perform any of the following at any moment during `PLAYING`, subject to per-system limits defined in each owning system's GDD:
- Order unit movement (Unit Movement System #12)
- Claim or pass through neutral territories (Territory Claiming #13)
- Initiate combat against enemy units (Combat System #14)
- Capture settlements (Settlement System #15)
- Recruit Infantry by spending Gold (C.2.3)
- Inspect territory, unit, and Gold information (always available; no limit)

**C.2.3 — Infantry recruitment in real time.** Either player may recruit Infantry at any time during `PLAYING` by spending 10 Gold per unit (cost read from Unit Type Data at runtime — not hardcoded in Session). Recruitment conditions:
- Player must have `gold_reserve >= infantry_recruitment_cost` for their faction.
- Recruited units are placed in the recruiting faction's capital territory.
- If the capital is enemy-occupied when the recruit order is issued, recruitment is blocked until the capital is retaken.
- Both players may recruit simultaneously — there is no exclusivity constraint.

**C.2.4 — No mandatory actions.** Either player may remain entirely inactive during `PLAYING`. No minimum action requirement. Unlike hot-seat passing, real-time inaction is self-punishing — an idle player cedes territory to their opponent acting in the same moment.

**C.2.5 — Gold supply.** MVP uses starting Gold only: 20 Gold per player at initialization; no passive income; no recovery mechanism. When a faction's Gold reaches 0, no further recruitment is possible for the rest of the match. The Step T3 income hook from the prior turn-transition model is formally retired — Tier 2 income from the Economy System (#9) will attach to a time-periodic Event Bus signal, not a turn-transition phase.

**C.2.6 — Match ends by win condition or voluntary concession.** There is no "end turn" action. A match concludes only when: (a) `victory_achieved(winner_faction_id)` is received from Win Condition Tracker (#16), or (b) a player calls `concede(faction_id)` — see C.5.3.

---

#### C.3 Connection State Management

**C.3.1 — Match begins in CONNECTING state.** A successful `begin_match()` call (all 10 init steps passed) transitions the match from `PRE_MATCH` to `CONNECTING`. Gameplay does not begin until both players confirm their network connection to the session. Each player's connection is confirmed by the network layer passing a connected event for that player's faction slot.

**C.3.2 — Connection timeout.** If the second player does not connect within `CONNECTION_TIMEOUT_SECONDS` (TK-2, default: 60 seconds) after entering `CONNECTING`, the match is cancelled. Emit `match_cancelled("timeout")`; return to `PRE_MATCH`; clear all initialization state; return Foundation data to `NOT_LOADED`.

**C.3.3 — CONNECTING → PLAYING.** When both player connections are confirmed, transition from `CONNECTING` to `PLAYING`. Emit `match_started(faction_ids: Array[String])` with both participating faction IDs. No "first player" is designated — both players have simultaneous agency from the first moment of `PLAYING`.

**C.3.4 — Mid-match disconnect handling.** If a player disconnects during `PLAYING`:
1. Emit `player_disconnected(faction_id)`.
2. The disconnected player's units freeze in place (no AI substitution in MVP).
3. The other player may continue to act on their own units.
4. Begin a `RECONNECT_GRACE_PERIOD_SECONDS` countdown (TK-3, default: 30 seconds; safe range: 10–60 seconds).
5. If the disconnected player reconnects within the grace period: emit `player_connected(faction_id)`; units unfreeze; play resumes as if the disconnect did not occur.
6. If the grace period expires without reconnection: the disconnected player forfeits; Session emits `victory_achieved(other_faction_id)`; match transitions to `MATCH_OVER`.

**C.3.5 — No mid-match pause in MVP.** Neither player can pause the match in MVP. Pause requires both-player consent and is a Tier 2 feature.

**C.3.6 — Simultaneous disconnect edge case.** If both players disconnect within the same network tick: both grace period countdowns begin. First reconnect reestablishes a live connection. If both grace periods expire before either reconnects: emit `match_cancelled("both_disconnected")`; all state cleared; return to `PRE_MATCH`.

---

#### C.4 Between-Turn Transition Phase — REMOVED

This section is eliminated in the real-time model. There is no transition phase between player actions — both players act concurrently within the `PLAYING` state at all times. The Step T3 income hook is formally retired; Tier 2 Economy System income will attach to a time-periodic Event Bus signal rather than a per-turn-transition phase.

---

#### C.5 Match Conclusion

**C.5.1 — Victory signal.** The match ends when Game Session receives `victory_achieved(winner_faction_id: String)` from Win Condition Tracker (#16). Game Session is a passive observer — Win Condition Tracker never calls `end_match()` directly (TD-SYSTEM-BOUNDARY constraint).

**C.5.2 — Conclusion sequence.** Upon receiving `victory_achieved`:
1. Validate match state is `PLAYING`. If not, discard signal and log a warning.
2. Record winner faction ID.
3. Transition match state to `MATCH_OVER`. All gameplay actions from both players are now rejected.
4. Emit `match_ended(winner_faction_id, elapsed_time_seconds)`.

**C.5.3 — Voluntary concession (NEW).** Either player may call `concede(faction_id)` at any time during `PLAYING`. Session validates: `faction_id` is a participating faction; match state is `PLAYING`. On success: Session internally emits `victory_achieved(other_faction_id)`, which flows through C.5.2 normally. The concede path is indistinguishable from a win-condition victory in the state machine — it establishes the winner as the non-conceding player. A confirmation modal in UI Shell precedes the `concede()` call — Session does not present confirmation itself. **Multiplayer routing**: on the client side (per Multiplayer Networking #26), UI Shell's `concede()` call routes as a `request_concede(faction_id)` RPC to the relay, which executes the actual `concede()` on the authoritative process.

**C.5.4 — No draw condition in MVP.** A match continues until `victory_achieved` is received (from Win Condition Tracker, disconnect forfeit, or concession). No timeout, stalemate, or draw condition exists. If playtests produce unresolvable matches, a match time limit is a Tier 1.5 addition.

**C.5.5 — Session reset ("Play Again").** When **Victory Screen (#33)** triggers `reset_session()` (UI Shell explicitly delegates this responsibility per UI Shell GUS-15), Game Session clears all session state (Gold reserves, elapsed time tracker, winner), unloads Foundation data back to `NOT_LOADED`, disconnects network signal observers, and returns to `PRE_MATCH`. The full initialization sequence then begins again. **Multiplayer routing**: on the client side (per Multiplayer Networking #26), the Victory Screen's call routes as a `request_reset_session` RPC to the relay, which executes the actual `reset_session()` on the authoritative process.

---

### States and Transitions

#### Match State Machine

| State | Description |
|-------|-------------|
| `PRE_MATCH` | No match active. Foundation data not yet loaded. Awaiting match setup input. |
| `CONNECTING` | Match initialized. Awaiting both players' network connection confirmation before gameplay begins. |
| `PLAYING` | Active match. Real-time simultaneous play. Both players have full gameplay agency. |
| `MATCH_OVER` | Match concluded. Winner recorded. No gameplay actions possible. Awaiting "Play Again" or "Quit". |

| From | Event / Trigger | Condition | To | Side Effects |
|------|----------------|-----------|----|----|
| `PRE_MATCH` | `begin_match(setup_data)` | All 10 init steps succeed | `CONNECTING` | Begin connection timeout countdown (TK-2) |
| `PRE_MATCH` | `begin_match(setup_data)` | Any init step fails | `PRE_MATCH` (unchanged) | Error emitted; all state cleared; Foundation data returned to NOT_LOADED |
| `CONNECTING` | Both players confirmed | Within timeout | `PLAYING` | Emit `match_started(faction_ids)`; record `match_start_time_unix` |
| `CONNECTING` | Connection timeout | Neither or one player connected | `PRE_MATCH` | Emit `match_cancelled("timeout")`; clear all state; Foundation data unloaded |
| `PLAYING` | `victory_achieved` received | Match state = PLAYING | `MATCH_OVER` | Emit `match_ended(winner_faction_id, elapsed_time_seconds)` |
| `PLAYING` | `concede(faction_id)` called | Valid faction; PLAYING | `MATCH_OVER` | Emit `victory_achieved(other_faction)`; emit `match_ended` |
| `PLAYING` | Disconnect grace period expires | One player disconnected | `MATCH_OVER` | Emit `victory_achieved(other_faction)`; emit `match_ended` |
| `PLAYING` | Both grace periods expire | Simultaneous disconnection | `PRE_MATCH` | Emit `match_cancelled("both_disconnected")`; clear all state |
| `PLAYING` | `victory_achieved` received | Match state ≠ PLAYING | `PLAYING` (unchanged) | Signal discarded; warning logged |
| `MATCH_OVER` | `reset_session()` | Always | `PRE_MATCH` | All session state cleared; Foundation data unloaded; network observers disconnected |

**Prohibited by state:**

| State | Prohibited Actions |
|-------|-------------------|
| `PRE_MATCH` | Any gameplay action. Foundation data queries return null/empty. `concede()` rejected. |
| `CONNECTING` | Any gameplay action. `concede()` rejected. `begin_match()` rejected (E-NEW-4). |
| `PLAYING` | Calling `begin_match()` again. Jumping to `PRE_MATCH` without passing through `MATCH_OVER`. |
| `MATCH_OVER` | Any gameplay action. Processing a second `victory_achieved` (discarded with warning). Calling `begin_match()` without first calling `reset_session()`. |

---

#### Turn State Machine — REMOVED

The Turn State Machine (`AWAITING_FIRST_TURN → PLAYER_TURN_ACTIVE ↔ TURN_TRANSITION`) is eliminated in the real-time model. There is no concept of an "active player turn" in real-time simultaneous play. Both players have agency throughout the `PLAYING` state.

---

#### Connection State (per-player, tracked internally)

Session tracks a connection status for each player slot:

| Connection Status | Description |
|------------------|-------------|
| `DISCONNECTED` | Player not yet confirmed (valid in `CONNECTING` and transiently in `PLAYING`) |
| `CONNECTED` | Player has an active network connection |
| `RECONNECTING` | Player disconnected during `PLAYING`; grace period countdown active |

Connection statuses are internal to Session and surfaced via `player_connected` and `player_disconnected` signals. No public query method for connection status in MVP — UI Shell maintains its own display state by observing the signals.

---

#### Gold Reserve State

Gold reserves are integer counters owned by Game Session (not Economy System, which is Tier 2). Both players may debit their own Gold reserve at any time during `PLAYING` — there is no "active player only" restriction.

**Debit (Recruit Infantry):** Preconditions: match state = `PLAYING`, requesting faction is a valid participating faction, `gold_reserve >= recruitment_cost` (read from Unit Type Data at runtime). Effect: `gold_reserve -= recruitment_cost`; emit `gold_changed(faction_id, new_amount)`. If preconditions fail: action rejected; error logged; no state change. Both players may debit simultaneously — no exclusivity lock on Gold operations.

**Credit (Reserved for Tier 2):** No income mechanic in MVP. Gold only decreases through recruitment. The Step T3 turn-transition income hook is formally retired; Tier 2 income events will use a time-periodic mechanism on the Event Bus.

---

### Interactions with Other Systems

| System | Session Reads | Session Emits / Entry Points | Interface Owner |
|--------|--------------|------------------------------|----------------|
| **Faction Data (#2)** | `get_all_player_faction_ids()`, `get_faction(id)`, `is_player_faction(id)` — init only | Nothing | Faction Data (#2) owns query API |
| **Map Data (#4)** | `get_territory(id)`, `is_capital` flags — init only | Nothing | Map Data (#4) owns query API |
| **Unit Type Data (#3)** | `get_unit_type("infantry")` at init; `recruitment_cost` at runtime (read, not hardcoded) | Nothing | Unit Type Data (#3) owns query API |
| **Territory State (#8)** | Nothing at runtime | `initialize()` + `set_owner()` at init; `reset()` at teardown | Territory State (#8) owns init API |
| **Win Condition Tracker (#16)** | Nothing (passive observer) | Connects to `victory_achieved(winner_faction_id)` at init; disconnects on `reset_session()` | Win Condition Tracker (#16) owns the signal |
| **Multiplayer Networking (#26)** | Player connection events (connected / disconnected per faction slot) — observed throughout `CONNECTING` and `PLAYING` | `match_cancelled(reason: String)` (emitted on connection timeout or both-disconnect forfeit) | Session observes network events; Networking (#26) owns connection layer |
| **UI Shell (#21)** | Nothing directly | Signals: `match_started(faction_ids, local_faction_id)`, `match_ended(winner_faction_id, elapsed_time_seconds)`, `match_cancelled(reason)`, `gold_changed(faction_id, new_amount)`, `player_connected(faction_id)`, `player_disconnected(faction_id)`. Entry points called by UI Shell: `concede(faction_id)` (per UI Shell GUS-15; routes through `request_concede` RPC on client side per Multiplayer #26). | Session owns signals; UI Shell calls `concede()` only |
| **Victory Screen (#33)** | Nothing directly | Signals consumed: `match_started(faction_ids, local_faction_id)`, `match_ended(winner_faction_id, elapsed_time_seconds)`. Entry point called by Victory Screen: `reset_session()` (per UI Shell GUS-15 delegation; routes through `request_reset_session` RPC on client side per Multiplayer #26). | Session owns signal; Victory Screen owns `reset_session()` call |
| **Multiplayer Networking (#26) — UI/match initiation** | Nothing directly | Receives `begin_match(setup_data)` indirectly: in MVP, the relay process initiates match setup on receiving `request_create_room` / `request_join_room` and second-client connection. Session's `begin_match()` is called by the relay's match-setup orchestration code, not by UI Shell directly. | Multiplayer #26 owns relay orchestration; Session's `begin_match()` is called from there |
| **Audio Feedback (#23)** | Nothing | Passively observed via `match_started`, `match_ended` (Tier 1.5; Session emits regardless of whether Audio is connected) | Session owns signals; Audio observes |
| **All gameplay systems (#8, #12, #13, #14, #15)** | N/A | Query API: `get_match_state()`, `get_gold_reserve(faction_id: String)`, `is_match_active()`, `get_elapsed_time_seconds()` | Session owns Query API; gameplay systems are read-only consumers |

**Ownership enforcement in real-time:** Gameplay systems gate actions on "does the requesting network player own this unit/territory?" The identity of which player issued a command is provided by Multiplayer Networking (#26) — not Session. Session no longer provides `get_active_faction_id()`, `get_turn_state()`, or `get_turn_number()`.

> **→ ADRs Required Before Implementation (3):**
> 1. **Session Manager Architecture** — injected scene node vs. Autoload singleton vs. hybrid registry+injected. Determines injection contract for all downstream systems.
> 2. **Signal Bus Architecture** — direct signal connections vs. EventBus re-emitter for UI/Audio layers. Determines whether UI Shell and Audio hold direct references to Session or observe via an event bus.
> 3. **Match Initialization Protocol** — how Foundation data resources are passed into the session (injected `@export` properties vs. runtime loading). Determines scene/node ownership structure of `GameSession.tscn`.
> These do not block GDD authoring but must be resolved before any code is written.

## Formulas

#### F1 — Infantry Recruitment Deduction

The Gold cost of recruiting Infantry units in a single action:

`gold_cost = recruitment_count × infantry_recruitment_cost`

`gold_reserve_after = gold_reserve_before − gold_cost`

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| Units being recruited | `recruitment_count` | int | 1–`max_recruitable` (see F3) | Number of Infantry the player recruits in one action |
| Cost per unit | `infantry_recruitment_cost` | int | 10 (read from Unit Type Data at runtime) | Gold cost per Infantry; never hardcoded in Session |
| Gold before | `gold_reserve_before` | int | 0–∞ | Player's Gold reserve before recruitment |
| Gold after | `gold_reserve_after` | int | 0–∞ | Player's Gold reserve after recruitment |

**Output Range:** `gold_reserve_after` ∈ [0, `gold_reserve_before`]. Result is always non-negative — the system rejects recruitment if `gold_reserve_before < gold_cost`.

**Example:** Player has 20 Gold and recruits 2 Infantry: `gold_cost = 2 × 10 = 20`. `gold_reserve_after = 20 − 20 = 0`. Player has 0 Gold remaining.

**Constraint:** `gold_reserve_after` must never go below 0. Recruitment is rejected (not partially executed) if the player lacks sufficient Gold.

---

#### F2 — Turn Number Advancement — REMOVED

F2 is eliminated in the real-time model. There is no turn number. Session tracks elapsed match time as the equivalent temporal reference.

**F2 (Real-Time) — Elapsed Match Time:**

`elapsed_time_seconds = current_time_unix − match_start_time_unix`

This is a standard time delta, not a formula requiring constants or tuning. `get_elapsed_time_seconds()` in the Query API exposes it to downstream systems (primarily UI Shell, for match duration display). `match_start_time_unix` is recorded at the `PRE_MATCH → PLAYING` transition (C.1 Step 10). Matches on the 5-territory MVP map are expected to conclude in approximately 10–30 minutes (provisional — not yet validated by playtest).

---

#### F3 — Maximum Infantry Recruitable in a Single Turn

The maximum units a player can recruit before exhausting their Gold:

`max_recruitable = ⌊ gold_reserve / infantry_recruitment_cost ⌋`

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| Current Gold reserve | `gold_reserve` | int | 0–∞ | Player's current Gold balance |
| Cost per unit | `infantry_recruitment_cost` | int | 10 (from Unit Type Data) | Gold cost per Infantry; not hardcoded |
| Max recruitable | `max_recruitable` | int | 0–∞ | Maximum full units purchasable this turn |

**Output Range:** 0 (if Gold < 10) to `⌊gold_reserve / 10⌋`. With 20 starting Gold: `max_recruitable = ⌊20/10⌋ = 2`.

**Example:** Player has 35 Gold. `max_recruitable = ⌊35/10⌋ = 3`. Player may recruit 3 Infantry; 5 Gold remainder stays in reserve.

**Note:** This formula is a reference tool, not a system rule. The system executes F1 per deduction and checks `gold_reserve >= 10` per recruitment — F3 is how the UI presents available options to the player.

---

**Starting constant (registry candidate):**

`starting_gold_per_player = 20` — the Gold reserve each player faction receives at initialization (C.1, Step 8). Crosses into Economy System (#9) at Tier 2 and UI Shell (#21) Gold display. Authoritative source: this GDD.

## Edge Cases

### Initialization Failures (E-1 through E-13)

- **E-1 — If any Foundation data system returns `is_loaded() == false` after its load call (Step 1):** Emit `"INIT_FAILED: [system_name] load error"`, clear all partially-initialized state, return all Foundation systems to `NOT_LOADED`, remain in `PRE_MATCH`. Do not proceed further.
- **E-2 — If Foundation data was already `LOADED` from a previous failed reset when `begin_match()` is called:** Assert all three Foundation systems are `NOT_LOADED` before loading. If any is already loaded, unload it first. `reset_session()` is responsible for returning Foundation data to NOT_LOADED; this check defends against a partial reset (crash path).
- **E-3 — If the faction selection config provides 0 or 1 faction IDs instead of exactly 2 (Step 2):** Halt with `"INIT_FAILED: invalid faction selection — expected 2 faction IDs, received [count]"`. Do not attempt validation.
- **E-4 — If a selected faction_id does not exist in Faction Data (Step 3):** Halt with `"INIT_FAILED: invalid faction selection — faction_id '[id]' not found"`.
- **E-5 — If a selected faction exists but has `is_player_faction == false` (Step 3):** Halt with `"INIT_FAILED: invalid faction selection — faction_id '[id]' is not a player faction"`.
- **E-6 — If both player slots receive the same faction_id (Step 3):** Halt with `"INIT_FAILED: invalid faction selection — both slots assigned to '[id]'"`. Identical factions make player identity indistinguishable — Multiplayer Networking (#26) cannot resolve which network client owns which faction.
- **E-7 — If Map Data returns 0 or 1 capital territory (Step 4):** Halt with `"INIT_FAILED: map invariant violation — expected 2 capital territories, found [count]"`. The lex-ordering algorithm is defined only for exactly 2 capitals.
- **E-8 — If Map Data returns 3 or more capital territories (Step 4):** Same halt. Do not silently use "the first two" — that would discard a capital, leaving a dangling initialized territory owned by no player.
- **E-9 — If Territory State initialization fails (Step 5):** Halt with `"INIT_FAILED: Territory State initialization error"`. Units placed in invalid Territory State would corrupt ownership queries for all downstream systems.
- **E-10 — If unit placement succeeds for one player but fails for the other (Step 6):** Halt with `"INIT_FAILED: unit placement failed for faction_id '[id]'"`. Roll back the successfully-placed units for the other player before clearing state. Asymmetric starting unit counts are a game-breaking state.
- **E-11 — If Town Hall placement fails for one player but not the other (Step 7):** Same halt and rollback. Error: `"INIT_FAILED: settlement placement failed for faction_id '[id]'"`.
- **E-12 — If `begin_match()` is called while match state is `PLAYING`:** Reject immediately. Log: `"begin_match() called in PLAYING — ignoring"`. Do not destroy the live match. This can occur if the UI's "New Game" button is accessible during play (a UI bug; Session defends against it).
- **E-13 — If `begin_match()` is called while match state is `MATCH_OVER` without a prior `reset_session()`:** Reject. Log: `"begin_match() called from MATCH_OVER without reset — call reset_session() first"`. The prior match's state is still live and must be explicitly cleared.

### Turn-State Edge Cases — REMOVED

E-14 through E-19 covered `end_turn()` rejection conditions and `TURN_TRANSITION` behavior. All are eliminated with the Turn State Machine and `end_turn()` entry point.

### Connection and Concession Edge Cases (E-NEW-1 through E-NEW-4)

- **E-NEW-1 — If `concede(faction_id)` is called in `PRE_MATCH`, `CONNECTING`, or `MATCH_OVER`:** Reject. Log: `"concede() called in [state] — ignoring"`. `concede()` is only valid in `PLAYING`.
- **E-NEW-2 — If `concede(faction_id)` is called with an unknown or non-participating faction_id:** Reject. Log: `"concede() rejected — faction_id '[id]' is not a participating faction"`. Do not infer the "other" player from an unrecognized ID.
- **E-NEW-3 — If `victory_achieved` fires during the reconnect grace period:** Process normally. The grace period countdown is cancelled immediately. `match_ended` fires. The disconnected player loses regardless of their connection status.
- **E-NEW-4 — If `begin_match()` is called while match state is `CONNECTING`:** Reject. Log: `"begin_match() called in CONNECTING — ignoring"`. The match initialization is already in progress.

### Gold Edge Cases (E-20 through E-26)

- **E-20 — If recruitment is attempted with `gold_reserve == 0`:** Reject. Log: `"recruit_infantry() rejected — insufficient Gold (reserve: 0, cost: [cost])"`. F3 correctly produces `max_recruitable = 0`.
- **E-21 — If recruitment is attempted with `0 < gold_reserve < infantry_recruitment_cost`:** Same rejection. The precondition must compare `gold_reserve >= infantry_recruitment_cost` (runtime read from Unit Type Data), not hardcoded 10. Ensures correctness if Tier 2 introduces non-multiples-of-10 income.
- **E-22 — If the player requests more units than Gold allows:** Reject the entire batch. Log: `"recruit_infantry() rejected — insufficient Gold for [count] units (reserve: [n], cost: [total])"`. Do not partially execute — partial execution creates inventory-Gold inconsistency.
- **E-23 — If `recruitment_count` is 0 or negative:** Reject. Log: `"recruit_infantry() rejected — recruitment_count must be ≥ 1 (received: [n])"`. A count of 0 is a silent no-op; a negative count would produce a Gold credit. Both must be caught before F1 executes.
- **E-24 — If `recruitment_cost` read from Unit Type Data at runtime returns ≤ 0:** Block recruitment. Log: `"Unit Type Data returned invalid recruitment_cost [n] for infantry — recruitment blocked"`. Do not fall back to hardcoded 10. Cost of 0 = free infinite recruitment; negative = Gold credit on recruit.
- **E-25 — If `recruitment_cost` read from Unit Type Data at runtime returns null (Unit Type Data unavailable mid-match):** Block recruitment. Log: `"recruit_infantry() rejected — Unit Type Data unavailable at runtime"`. Do not crash. Unit Type Data should never be unloaded mid-match; this defends against an impossible state.
- **E-26 — If `gold_reserve` for any faction somehow goes below 0 (invariant violation):** Clamp to 0. Log: `"INVARIANT VIOLATED: gold_reserve for faction_id '[id]' is [n] — clamping to 0"`. Do not halt the match — this is an accounting error. The log entry flags the programmer to investigate.

### Capital Occupation Edge Cases (E-27 through E-29)

- **E-27 — If the active player's capital is enemy-occupied when they attempt to recruit:** Block. Log: `"recruit_infantry() rejected — capital territory '[id]' is enemy-occupied"`. Session checks: `territory_state.get_owner(capital_id) == active_faction_id`. If false for any reason (contested or captured), block.
- **E-28 — If the active player retakes their capital mid-turn:** Recruitment becomes available immediately in the same turn. Session reads capital ownership at the moment of each recruitment attempt (no cached "capital status at turn start"). This rewards the player's tactical action.
- **E-29 — If both players' capitals are simultaneously enemy-occupied:** Both players have recruitment blocked. The game continues. Session does not detect or handle this as a deadlock — Win Condition Tracker and future draw conditions own that responsibility.

### `victory_achieved` Edge Cases (E-30 through E-33)

- **E-30 — If `victory_achieved` fires twice:** The first signal transitions match to `MATCH_OVER`. The second arrives in `MATCH_OVER`, fails the `match_state == PLAYING` guard, and is discarded. Log: `"victory_achieved received in MATCH_OVER — discarded (second signal?)"`.
- **E-31 — If `victory_achieved` fires with an unknown faction_id:** End the match. Record the unknown faction_id as winner. Log: `"victory_achieved received with unrecognized faction_id '[id]'"`. Do not refuse to end the match — leaving players in unresolvable PLAYING state is worse than a bad winner display.
- **E-32 — If `victory_achieved` fires with an empty string faction_id:** Same resolution. Log: `"victory_achieved received with empty faction_id — winner unresolvable"`.
- **E-33 — If `victory_achieved` fires in `PRE_MATCH`:** Discard. Log: `"victory_achieved received in PRE_MATCH — discarded (Win Condition Tracker connected before match started?)"`.

### Session Reset and Degenerate Strategies (E-34 through E-40)

- **E-34 — If `reset_session()` is called during `PLAYING` (mid-match abandon):** Execute the full reset unconditionally. Log: `"reset_session() called during PLAYING — match abandoned"`. `reset_session()` is not gated on `MATCH_OVER` — implement as an unconditional teardown.
- **E-35 — If `reset_session()` is called during `PRE_MATCH`:** Execute the reset (clears any partial state). No error. Must not crash on already-clean state.
- **E-36 — If `reset_session()` is called when Foundation data was never successfully loaded:** For each Foundation system, call unload only if `is_loaded() == true`. Do not call unload on a NOT_LOADED system. Also: explicitly disconnect the `victory_achieved` signal to prevent connection leaks on the next match's Win Condition Tracker instance.
- **E-37 — Indefinite inaction in real-time play:** REMOVED. In real-time, player inaction is self-punishing — an idle player cedes territory to their opponent. No Session guard is needed. The Tier 1.5 match time limit (C.5.4) handles any pathological stalemate scenarios.
- **E-38 — If a player recruits 2 Infantry immediately at match start (spending all 20 Gold):** Legal. `gold_reserve → 0`. The player has no further recruitment capacity for the match (no income in MVP). Session enforces nothing beyond the Gold constraint. Pillar 2: this is a consequential early decision, not an error.
- **E-39 — If a player's unit count reaches 0 but `victory_achieved` has not yet been received:** Session continues to grant turns — it does not track unit counts. Win Condition Tracker must fire `victory_achieved` promptly when elimination occurs. Session must not duplicate the win condition logic by detecting elimination independently.
- **E-40 — `half_turn_index` integer overflow:** REMOVED. `half_turn_index` is eliminated with the Turn State Machine. The `elapsed_time_seconds` float field uses Unix timestamps; no overflow concern within any practical match duration.

## Dependencies

### Upstream Dependencies (systems Game Session Lifecycle reads from)

Game Session Lifecycle is a **Foundation-layer system** with no formal upstream gameplay dependencies in the dependency graph. However, it reads from the three other Foundation systems during match initialization:

| System | Dependency Type | Data Interface | Hard/Soft |
|--------|----------------|----------------|-----------|
| **Faction Data (#2)** | Read-only at init | `get_all_player_faction_ids()`, `get_faction(id)`, `is_player_faction(id)` | Hard — initialization cannot proceed without it |
| **Map Data (#4)** | Read-only at init | `get_territory(id)`, `is_capital` attribute | Hard — starting territory assignment requires it |
| **Unit Type Data (#3)** | Read-only at init + runtime | `get_unit_type("infantry")` at init; `recruitment_cost` at every recruitment action | Hard — recruitment is blocked if Unit Type Data is unavailable at runtime |

*Note: Although Game Session calls Territory State's initialization API (C.1, Step 5), Territory State is not a formal upstream dependency — Game Session does not read from Territory State before initializing it. Territory State initializes under Session's direction, not the reverse.*

---

### Downstream Dependents (systems that depend on Game Session Lifecycle)

| System | Dependency Type | What They Need From Session | Hard/Soft |
|--------|----------------|----------------------------|-----------|
| **Territory State (#8)** | Initialization caller | Session calls `initialize()` and `set_owner()` at match start; `reset()` at session teardown | Hard — Territory State initialization is triggered by Session |
| **Win Condition Tracker (#16)** | Session observes signal | Session connects to `victory_achieved(winner_faction_id)` at init Step 10; disconnects on `reset_session()` | Hard — match conclusion depends on this signal |
| **UI Shell (#21)** | Signal consumer + entry point caller | Consumes: `match_started`, `match_ended`, `gold_changed`, `player_connected`, `player_disconnected`, `match_cancelled`. Calls: `begin_match(setup_data)`, `concede(faction_id)`, `reset_session()` | Hard — HUD, connection status, and victory modal driven by Session signals |
| **Audio Feedback (#23)** | Signal observer (Tier 1.5) | Observes: `match_started`, `match_ended`, `player_connected`, `player_disconnected` | Soft — signals fire regardless of whether Audio is connected; Audio ships Tier 1.5, not MVP |
| **Multiplayer Networking (#26)** | Network event source | Provides `player_connected`/`player_disconnected` events; validates network player identity for all gameplay system calls | Hard — real-time simultaneous play requires WebSocket; `CONNECTING` state waits on #26 confirmation |
| **Unit Movement System (#12)** | Query API consumer | `get_match_state()`, `is_match_active()` — to gate unit movement; ownership identity provided by #26 Networking (not Session) | Hard |
| **Territory Claiming (#13)** | Query API consumer | `is_match_active()`, `get_gold_reserve(faction_id)` — to validate play state; no active-player gate in real-time model | Hard |
| **Combat System (#14)** | Query API consumer | `is_match_active()` — to gate combat initiation; player identity provided by #26 Networking | Hard |
| **Settlement System (#15)** | Query API consumer | `get_gold_reserve(faction_id)` — to validate capital-based recruitment eligibility | Hard |
| **Economy System (#9)** | Future consumer (Tier 2) | Will attach income-generation to a time-periodic Event Bus signal; the Step T3 turn-transition hook is fully retired | Soft — no Economy System dependency in MVP |

---

### Bidirectionality Notes

The following GDDs do not yet exist and **must include Game Session Lifecycle in their Dependencies section** when authored:
- #8 Territory State — Session triggers its initialization
- #12 Unit Movement — queries Session match state; ownership gated by #26, not Session
- #13 Territory Claiming — queries Session match state
- #14 Combat System — queries Session match state
- #15 Settlement System — queries Session Gold reserve
- #16 Win Condition Tracker — its `victory_achieved` signal is consumed by Session
- #21 UI Shell — consumes Session signals and calls Session entry points
- #23 Audio Feedback — observes Session signals (Tier 1.5)
- #26 Multiplayer Networking — provides connection events; Session depends on it to transition CONNECTING → PLAYING
- #9 Economy System — will attach time-periodic income via Event Bus (Tier 2); Step T3 hook retired

---

### External Dependencies

| Dependency | Nature |
|-----------|--------|
| Godot 4.6 signal system | Session's signals use Godot native signal emission |
| Godot 4.6 WebSocketPeer / WebSocketMultiplayerPeer | `CONNECTING` state depends on WebSocket connection confirmation from #26 Networking; ENet is NOT used (Web export incompatible) |
| GdUnit4 (testing framework) | Acceptance criteria assume `assert_signal` / `signal_emitted` watcher patterns |

## Tuning Knobs

#### TK-1 — Starting Gold Per Player

| Property | Value |
|----------|-------|
| **Current value** | 20 Gold |
| **Safe tuning range** | 10–30 Gold |
| **Source** | C.1 Step 8; F3 (max_recruitable = ⌊gold_reserve / 10⌋) |
| **Gameplay effect** | Controls opening tempo: how many Infantry each player can deploy before committing to the map. Higher values shift the opening toward immediate build-up; lower values extend the "3-unit scramble" opening phase. |
| **What breaks at the floor (10 Gold):** | Players can recruit only 1 unit immediately — the first recruitment decision feels forced rather than strategic. If Gold ever drops below the recruitment cost (10), recruitment is impossible. |
| **What breaks at the ceiling (30+ Gold):** | `max_recruitable = ⌊30/10⌋ = 3`. At 30 Gold, players begin with up to 6 Infantry on a 5-territory map — the geography still dominates. Above 30 Gold, board saturation accelerates to the point where positioning decisions are trivialized, violating Pillar 1 (Geography Is Strategy). **Values above 30 require a Pillar 1 review before applying.** The original safe-range ceiling of 50 was tightened to 30 after the CD-GDD-ALIGN gate review (2026-04-30). |
| **Interaction with Unit Type Data:** | If `infantry_recruitment_cost` (TK-3 in Unit Type Data GDD) changes, this range must be recalculated: `max_recruitable_at_20_Gold = ⌊20 / new_cost⌋`. |
| **Tier 2 note:** | When Economy System (#9) introduces income, starting Gold becomes less significant as matches lengthen. Re-tune at Tier 2 based on opening-turn tempo playtest data. |

---

#### TK-2 — Connection Timeout

| Property | Value |
|----------|-------|
| **Current value** | 60 seconds |
| **Safe tuning range** | 30–120 seconds |
| **Source** | C.3.2 |
| **Gameplay effect** | How long Session waits for the second player to connect before cancelling the match and returning to `PRE_MATCH`. |
| **What breaks at the floor (30s):** | Aggressive timeout — may cancel valid connections on slow networks or first browser load (Godot Web export cold-start can be slow). Risk of false-positive cancellation. |
| **What breaks at the ceiling (120s):** | Player may sit on "Waiting for opponent..." for 2 full minutes. Acceptable for async invite flow; frustrating for quick-match intent. |
| **Tier 1.5 note:** | Consider surfacing elapsed wait time to the UI so the waiting player knows the timeout is counting. |

---

#### TK-3 — Reconnect Grace Period

| Property | Value |
|----------|-------|
| **Current value** | 30 seconds |
| **Safe tuning range** | 10–60 seconds |
| **Source** | C.3.4 |
| **Gameplay effect** | How long Session waits for a disconnected player to reconnect before awarding the match to the remaining player. |
| **What breaks at the floor (10s):** | Very punishing — any network hiccup (mobile tower switch, browser tab switch, brief ISP drop) forfeits the match. Appropriate only in structured competitive contexts; hostile for casual play. |
| **What breaks at the ceiling (60s):** | Generous — a player who closed their browser tab intentionally keeps the opponent waiting a full minute before winning. Creates an "exploitation window" for tactical disconnection. |
| **Design note:** | During the grace period, the disconnected player's units freeze in place. On a 5-territory MVP map, a 30-second freeze is significant — it gives the remaining player an unopposed window to move and claim. This "disconnect advantage" disincentivizes tactical disconnection by creating a reward for staying connected. |

---

#### Locked Values (do not tune without cross-GDD review)

| Value | Current | Source GDD | Why Locked |
|-------|---------|-----------|-----------|
| Infantry recruitment cost | 10 Gold | Unit Type Data (#3) | Changing this changes the F3 denominator and invalidates TK-1's safe range. Update TK-1 analysis when Unit Type Data is re-tuned. |
| Starting Infantry per player | 3 units | This GDD (C.1 Step 6) | Changing starting unit count may break the F3 capture threshold balance (2 Infantry needed to take a garrison). Coordinate with Settlement System (#15) before changing. |
| Capital count per match | 2 | Map Data (#4) | A 3-capital match requires a 3-player session variant — changes the entire match arc and multiplayer scope. |

## Visual/Audio Requirements

[To be designed]

## UI Requirements

[To be designed]

## Acceptance Criteria

### Test Classification

- **Story Type**: Logic (formulas, state machine, signal contracts)
- **Required Test Evidence**: Automated unit tests — BLOCKING gate for all non-deferred criteria
- **Test Framework**: GdUnit4 (`assert_signal` / `signal_emitted` watcher patterns)
- **Deferred Criteria**: 6 criteria require Territory State (#8), Settlement System (#15), or Unit Placement to exist before testing. Marked `[DEFERRED]` with unblocking conditions.

---

### AC-INIT — Match Initialization (14 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-INIT-01** | **Happy path**: `begin_match(valid_2player_setup)` succeeds — all 10 steps complete, match state transitions from `PRE_MATCH` → `CONNECTING` → `PLAYING` (after both connections confirmed). `match_started(faction_ids)` emits with both faction IDs. No `turn_started` or `turn_number`. | GdUnit4 unit test (Steps 1–8 testable without #26; CONNECTING→PLAYING transition deferred to #26) |
| **AC-INIT-02** | **E-1 — Foundation load failure**: If any Foundation system returns `is_loaded() == false` after its load call, `begin_match()` halts, match state remains `PRE_MATCH`, and all Foundation systems are `NOT_LOADED`. | GdUnit4 unit test |
| **AC-INIT-03** | **E-2 — Foundation pre-loaded on retry**: If a Foundation system is already `LOADED` when `begin_match()` is called (crash-path defense), it is unloaded first, then reloaded cleanly. No double-load. | GdUnit4 unit test |
| **AC-INIT-04** | **E-3 — Fewer than 2 faction IDs**: `begin_match()` with 0 or 1 faction IDs halts with `"INIT_FAILED: invalid faction selection — expected 2 faction IDs, received [count]"`. | GdUnit4 unit test |
| **AC-INIT-05** | **E-4 — Unknown faction ID**: A faction_id not found in Faction Data halts with `"INIT_FAILED: invalid faction selection — faction_id '[id]' not found"`. | GdUnit4 unit test |
| **AC-INIT-06** | **E-5 — Non-player faction**: A faction with `is_player_faction == false` halts with `"INIT_FAILED: invalid faction selection — faction_id '[id]' is not a player faction"`. | GdUnit4 unit test |
| **AC-INIT-07** | **E-6 — Duplicate faction IDs**: Both slots assigned the same faction_id halts with `"INIT_FAILED: invalid faction selection — both slots assigned to '[id]'"`. | GdUnit4 unit test |
| **AC-INIT-08** | **E-7/E-8 — Wrong capital count**: Map Data returning 0, 1, or 3+ capital territories halts with `"INIT_FAILED: map invariant violation — expected 2 capital territories, found [count]"`. The first two are never silently used. | GdUnit4 unit test |
| **AC-INIT-09** | **E-9 — Territory State init failure**: If Territory State initialization fails (Step 5), `begin_match()` halts with `"INIT_FAILED: Territory State initialization error"`. `[DEFERRED — requires Territory State (#8)]` | Unblocked when #8 is implemented |
| **AC-INIT-10** | **E-10 — Asymmetric unit placement**: If unit placement succeeds for one player but fails for the other (Step 6), the successfully-placed units are rolled back and initialization halts. `[DEFERRED — requires Unit Placement]` | Unblocked when unit placement system exists |
| **AC-INIT-11** | **E-11 — Asymmetric settlement placement**: If Town Hall placement succeeds for one player but fails for the other (Step 7), the successfully-placed settlement is rolled back and initialization halts. `[DEFERRED — requires Settlement System (#15)]` | Unblocked when #15 is implemented |
| **AC-INIT-12** | **Starting Gold**: After successful init, each player faction has a Gold reserve of exactly 20. `get_gold_reserve(faction_id) == 20` for both factions. | GdUnit4 unit test |
| **AC-INIT-13** | **E-12 — begin_match while PLAYING**: `begin_match()` called during an active match is rejected without destroying the live match. Match state remains `PLAYING`. No signals emitted. | GdUnit4 unit test |
| **AC-INIT-14** | **E-13 — begin_match from MATCH_OVER without reset**: `begin_match()` called from `MATCH_OVER` without a prior `reset_session()` is rejected. Match state remains `MATCH_OVER`. | GdUnit4 unit test |

---

### AC-TURN — Turn Rules — REMOVED

The 8 AC-TURN criteria covered turn alternation, `end_turn()` rejections, and turn number advancement. All are eliminated with the Turn State Machine and `end_turn()` entry point.

---

### AC-RT — Real-Time Rules (8 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-RT-01** | **Simultaneous agency**: Both players can issue commands (`recruit_infantry`, call gold query) in `PLAYING` state with no active-player gate — Session does not block either faction. Verified by calling both in the same test frame. | GdUnit4 unit test |
| **AC-RT-02** | **Simultaneous recruitment**: Both players recruit in the same call sequence — Gold debited correctly for each from their own reserve; no exclusivity lock. `gold_changed` fires for each faction independently. `gold_reserve` for each faction reflects only that faction's deduction. | GdUnit4 unit test |
| **AC-RT-03** | **concede() — valid path**: `concede(valid_faction_id)` during `PLAYING` emits `victory_achieved(other_faction_id)`, transitions match state to `MATCH_OVER`, and emits `match_ended` with the non-conceding faction as winner. | GdUnit4 unit test |
| **AC-RT-04** | **concede() — wrong state**: `concede(faction_id)` called in `PRE_MATCH`, `CONNECTING`, or `MATCH_OVER` is rejected; no signals emitted; match state unchanged. | GdUnit4 unit test |
| **AC-RT-05** | **concede() — unknown faction**: `concede("unknown_id")` during `PLAYING` is rejected with a logged warning; no signals emitted; match state remains `PLAYING`. | GdUnit4 unit test |
| **AC-RT-06** | **Disconnect forfeit**: Disconnected player's grace period expires → `victory_achieved(other_faction_id)` emitted → `MATCH_OVER` → `match_ended`. `[DEFERRED — requires Multiplayer Networking (#26)]` | Unblocked when #26 is implemented |
| **AC-RT-07** | **Reconnect within grace**: Disconnected player reconnects before grace period expires → match continues in `PLAYING`; no `match_ended`. `[DEFERRED — requires Multiplayer Networking (#26)]` | Unblocked when #26 is implemented |
| **AC-RT-08** | **Connection timeout in CONNECTING**: `CONNECTION_TIMEOUT_SECONDS` expires before both players connect → `match_cancelled("timeout")` emitted → all init state cleared → match state returns to `PRE_MATCH`. `[DEFERRED — requires Multiplayer Networking (#26)]` | Unblocked when #26 is implemented |

---

### AC-FORM — Formulas (7 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-FORM-01** | **F1 — Standard deduction**: Player with 20 Gold recruits 2 Infantry → `gold_reserve` becomes exactly 0. `gold_changed(faction_id, 0)` emitted. | GdUnit4 unit test |
| **AC-FORM-02** | **F1 — Rejection on insufficient Gold**: Player with 15 Gold attempts to recruit 2 Infantry (cost 20) → recruitment rejected, `gold_reserve` remains 15, no `gold_changed` emitted. | GdUnit4 unit test |
| **AC-FORM-03** | **F1 — Single-unit deduction**: Player with 20 Gold recruits 1 Infantry → `gold_reserve` becomes exactly 10. | GdUnit4 unit test |
| **AC-FORM-04** | **F2 — Turn number at round boundary** — **REMOVED.** F2 (Turn Number Advancement) is eliminated with the Turn State Machine. `half_turn_index` and `turn_number` no longer exist. | — |
| **AC-FORM-05** | **F3 — max_recruitable with 20 Gold**: 2 Infantry can be recruited; a 3rd attempt is rejected. 0 Gold remaining after 2. | GdUnit4 unit test |
| **AC-FORM-06** | **F3 — max_recruitable with 35 Gold**: 3 Infantry can be recruited; a 4th attempt is rejected. 5 Gold remainder retained. | GdUnit4 unit test |
| **AC-FORM-07** | **No hardcoded cost**: Using a GdUnit4 fixture that returns `recruitment_cost = 20` from Unit Type Data — confirm that a player with 10 Gold cannot recruit 1 unit (which would succeed if cost were hardcoded at 10). Proves runtime read, not hardcoded constant. | GdUnit4 unit test |

---

### AC-STATE — State Machine Transitions (7 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-STATE-01** | **PRE_MATCH → CONNECTING**: Successful `begin_match()` transitions match state from `PRE_MATCH` to `CONNECTING` (awaiting both player connections). Match transitions to `PLAYING` only after both connections are confirmed. | GdUnit4 unit test |
| **AC-STATE-02** | **PRE_MATCH unchanged on init failure**: Any failed `begin_match()` leaves match state as `PRE_MATCH`. | GdUnit4 unit test |
| **AC-STATE-03** | **PLAYING → MATCH_OVER**: Receiving `victory_achieved` in `PLAYING` transitions match state to `MATCH_OVER`. | GdUnit4 unit test |
| **AC-STATE-04** | **Spurious victory_achieved in MATCH_OVER**: A second `victory_achieved` received in `MATCH_OVER` is discarded. Match state remains `MATCH_OVER`. No second `match_ended` emitted. | GdUnit4 unit test |
| **AC-STATE-05** | **Spurious victory_achieved in PRE_MATCH**: `victory_achieved` received in `PRE_MATCH` is discarded. Match state remains `PRE_MATCH`. | GdUnit4 unit test |
| **AC-STATE-06** | **MATCH_OVER → PRE_MATCH**: `reset_session()` from `MATCH_OVER` transitions match state to `PRE_MATCH`. | GdUnit4 unit test |
| **AC-STATE-07** | **E-14 — victory_achieved during TURN_TRANSITION** — **REMOVED.** `TURN_TRANSITION` is eliminated with the Turn State Machine. `victory_achieved` during `PLAYING` is already covered by AC-STATE-03. | — |

---

### AC-SIG — Signal Contract (8 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-SIG-01** | **match_started payload**: On successful transition to `PLAYING`, `match_started(faction_ids: Array[String])` emits with both participating faction IDs. No `turn_number` in payload. | GdUnit4 unit test |
| **AC-SIG-02** | **turn_started / turn_ended** — **REMOVED.** Both signals are eliminated with the Turn State Machine. `player_connected(faction_id)` and `player_disconnected(faction_id)` replace connection-related events. | — |
| **AC-SIG-03** | **turn_ended payload** — **REMOVED.** See AC-SIG-02. | — |
| **AC-SIG-04** | **match_ended payload**: `match_ended(winner_faction_id, elapsed_time_seconds)` emits when `victory_achieved` or `concede()` is processed. `elapsed_time_seconds` equals `current_time_unix − match_start_time_unix`. `winner_faction_id` is the non-conceding or victorious faction. | GdUnit4 unit test |
| **AC-SIG-05** | **gold_changed payload**: `gold_changed(faction_id, new_amount)` emits after each successful recruitment with the correct faction_id and the post-deduction Gold amount. | GdUnit4 unit test |
| **AC-SIG-06** | **No spurious signals on failed init**: A failed `begin_match()` emits no `match_started`, no `player_connected`, and no other gameplay signals. | GdUnit4 unit test |
| **AC-SIG-07** | **No gold_changed on rejected recruitment**: Rejected recruitment (insufficient Gold, invalid count, unavailable cost) emits no `gold_changed`. | GdUnit4 unit test |
| **AC-SIG-08** | **match_cancelled payload**: `match_cancelled(reason: String)` emits when connection timeout expires in `CONNECTING`. `reason == "timeout"`. Match state returns to `PRE_MATCH`. No `match_started` emitted. `[DEFERRED — requires Multiplayer Networking (#26)]` | Unblocked when #26 is implemented |

---

### AC-GOLD — Gold Edge Cases (8 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-GOLD-01** | **E-20 — Zero Gold**: Recruitment attempt with `gold_reserve == 0` is rejected. Log confirms rejection. `gold_reserve` remains 0. | GdUnit4 unit test |
| **AC-GOLD-02** | **E-21 — Gold below cost**: Recruitment attempt with `0 < gold_reserve < recruitment_cost` is rejected. Verified using a Unit Type Data fixture returning `cost = 15` with `gold_reserve = 10`. | GdUnit4 unit test |
| **AC-GOLD-03** | **E-22 — Batch rejection**: Recruiting more units than Gold allows rejects the entire batch. No partial deduction. `gold_reserve` unchanged. | GdUnit4 unit test |
| **AC-GOLD-04** | **E-23 — Zero/negative count**: `recruit_infantry(count=0)` and `recruit_infantry(count=-1)` are both rejected. `gold_reserve` unchanged; no `gold_changed` emitted. | GdUnit4 unit test |
| **AC-GOLD-05** | **E-24 — Invalid cost from Unit Type Data**: Fixture returning `recruitment_cost = 0` → recruitment blocked. Fixture returning `recruitment_cost = -5` → recruitment blocked. Neither falls back to hardcoded 10. | GdUnit4 unit test |
| **AC-GOLD-06** | **E-25 — Unavailable Unit Type Data at runtime**: Fixture returning `null` for `recruitment_cost` → recruitment blocked, no crash. | GdUnit4 unit test |
| **AC-GOLD-07** | **E-26 — Gold below-zero invariant**: An internally-induced `gold_reserve < 0` is clamped to 0, a warning is logged, and the match continues. | GdUnit4 unit test |
| **AC-GOLD-08** | **E-27/E-28 — Capital occupation gates recruitment**: Recruitment is blocked when the active faction's capital is enemy-occupied; recruitment becomes available in the same turn when the capital is retaken. `[DEFERRED — requires Territory State (#8)]` | Unblocked when #8 is implemented |

---

### AC-RESET — Session Reset (4 criteria)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-RESET-01** | **Gold cleared**: After `reset_session()`, `get_gold_reserve(faction_id)` returns 0 (or null/invalid) for all faction IDs from the prior match. | GdUnit4 unit test |
| **AC-RESET-02** | **Elapsed time reset**: After `reset_session()` and a successful new `begin_match()`, `get_elapsed_time_seconds()` returns approximately 0 (within 1s) at match start — `match_start_time_unix` was re-recorded. Turn counters (`turn_number`, `half_turn_index`) are fully removed. | GdUnit4 unit test |
| **AC-RESET-03** | **Foundation data unloaded**: After `reset_session()`, all three Foundation systems report `is_loaded() == false`. A subsequent `begin_match()` can reload them successfully. | GdUnit4 unit test |
| **AC-RESET-04** | **Signal disconnected**: After `reset_session()`, a `victory_achieved` signal emitted by the prior Win Condition Tracker instance is not processed — no `match_ended` fires. (Simulated by connecting a test signal emitter, calling `reset_session()`, emitting the signal, and asserting no `match_ended`.) | GdUnit4 unit test |

---

### Gap-Fill Criteria (3 additional)

| ID | Criterion | Test Evidence |
|----|-----------|---------------|
| **AC-GAP-01** | **Re-init with already-loaded Foundation data (E-2)**: `begin_match()` called when Foundation data is already `LOADED` (crash-path re-entry) unloads and reloads successfully rather than failing or double-loading. Match state reaches `PLAYING`. | GdUnit4 unit test |
| **AC-GAP-02** | **Empty winner_faction_id**: `victory_achieved("")` (empty string) transitions match to `MATCH_OVER` and emits `match_ended("", elapsed_time_seconds)`. A logged warning notes the unresolvable winner. Match does not remain in `PLAYING`. | GdUnit4 unit test |
| **AC-GAP-03** | **Query API in PRE_MATCH**: `get_match_state()`, `get_gold_reserve("any_id")`, `is_match_active()`, and `get_elapsed_time_seconds()` all return safe values (`PRE_MATCH` / 0 / `false` / 0.0) in `PRE_MATCH` without crashing. Removed APIs (`get_active_faction_id()`, `get_turn_number()`) must not exist on the interface. | GdUnit4 unit test |

---

### Deferred Criteria Summary

| ID | Criterion | Unblocking Condition |
|----|-----------|---------------------|
| AC-INIT-09 | Territory State init failure halts `begin_match()` (E-9) | Territory State (#8) implemented |
| AC-INIT-10 | Asymmetric unit placement rollback (E-10) | Unit Placement system implemented |
| AC-INIT-11 | Asymmetric settlement placement rollback (E-11) | Settlement System (#15) implemented |
| AC-GOLD-08 | Capital occupation gates recruitment (E-27/E-28) | Territory State (#8) implemented |
| AC-RT-06 | Disconnect forfeit — grace period expiry → `victory_achieved(other)` | Multiplayer Networking (#26) implemented |
| AC-RT-07 | Reconnect within grace period → match continues | Multiplayer Networking (#26) implemented |
| AC-RT-08 | Connection timeout in `CONNECTING` → `match_cancelled("timeout")` → `PRE_MATCH` | Multiplayer Networking (#26) implemented |
| AC-SIG-08 | `match_cancelled` payload contract for timeout path | Multiplayer Networking (#26) implemented |
| *(future)* | Unit count reaches 0 but `victory_achieved` not yet received (E-39) | Win Condition Tracker (#16) implemented |
| *(future)* | Audio observer connection/disconnection lifecycle | Audio Feedback (#23) implemented |

## Open Questions

[To be designed]
