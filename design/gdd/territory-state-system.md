# Territory State System

> **Status**: Complete
> **CD-GDD-ALIGN**: REVISED 2026-04-30 (4 fixes: Pillar 2 named as CONTESTED-within-turn substrate; Pillar 1 / Globe View cross-system contract clarified in Section B; Pillar 3 delegation noted in Interactions; ink-spread incursion point added to Open Questions)
> **Real-Time Revision**: 2026-05-02 — CONTESTED semantics updated from "within-turn transient" to "persistent presence state." INV-CONT redefined (turn_ended signal eliminated). E-CONT-01 reframed as orphaned-CONTESTED scenario. Game Session Lifecycle dependency on `turn_ended` removed. `PLAYER_TURN_ACTIVE` reference in E-CAP-01 removed.
> **Author**: User + Agents (systems-designer, gameplay-programmer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 4 (Legible Complexity), Pillar 5 (Ownership Feels Real)

## Overview

The Territory State System is the runtime ownership layer for Empire Globe. It tracks which faction controls each territory, whether that territory is secured or contested, and transitions ownership when claiming or combat events occur. Map Data System (#4) provides the board — the territory roster, capital flags, adjacency — and Territory State provides the *live match state layered on top of it*: who holds what, and whether their hold is solid or being challenged.

Every gameplay action that changes territory ownership routes through Territory State. When Infantry complete a claim, Territory State updates ownership and emits the event. When a capital falls, Territory State records it and signals the Win Condition Tracker (#16) — the event that can end the match. When a contested territory becomes secured, Territory State emits the ownership event that drives the Globe View saturation shader (#18) — the visual payoff where full faction pigment floods a newly-secured province. Territory State is the single source of truth for ownership data in a live match; no downstream system maintains its own independent copy.

**MVP scope**: Tracks per-territory ownership for all 5 MVP territories (iberia, gaul, scandinavia, anatolia, egypt). Ownership is represented as a faction ID string — `"neutral"` or one of the 6 player faction IDs from Faction Data (#2). Territory State also tracks whether a territory is *secured* (single faction in undisputed control) vs. *contested* (under active transition). At match start, non-capital territories initialize to neutral; the 2 capitals (scandinavia, egypt) initialize to their respective player factions. Ownership history, replay data, and per-territory development state are explicitly deferred to later tiers.

**Forward compatibility**: The per-territory state schema is designed to accommodate 120+ territories (Tier 3 real geography) without structural revision. The territory roster size scales; the state model does not change shape.

## Player Fantasy

*Type: Direct — players actively feel every ownership change*

When a territory changes hands, the player feels their influence physically *take*. A single drop of faction pigment lands at the point of their incursion and spreads across the territory's geography — crawling along coastlines, pooling against mountain ranges, halting at borders as if the land itself is the container. The contested grey-brown gives way to vermilion, cobalt, viridian — and the player watches their empire root into real ground. The moment is geographic, not theatrical: the satisfaction comes from seeing *this specific shape of land* become *yours*, the way ink takes a specific path through specific paper. Losing a territory is the same in reverse — pigment receding, grey-brown reclaiming the shape, the player's empire visibly bleeding back into contest. Every ownership change is a small act of cartographic permanence: the atlas is being redrawn, and you are the hand drawing it.

This system is the primary mechanical substrate for **Pillar 5 (Ownership Feels Real)**. The emotional weight of territory loss depends entirely on ownership having felt real and visible while it was held. **Pillar 1 (Geography Is Strategy)** is made literal in the moment of payoff: because the ink spread follows coastlines and pools at terrain barriers, every ownership change looks different for every territory — Iberia's Atlantic peninsula saturates differently than Anatolia's landlocked highland. The geographic shape of the territory is the payoff, not a container that holds it.

**Pillar 4 (Legible Complexity)** is served by the visual grammar this system's state drives: a stranger who has never played Empire Globe should, from a screenshot alone, immediately read which territories are secured (full faction color), which are contested (grey-brown desaturation), and which are neutral (flat-paper, uncolored). Territory State's secured/contested distinction is the mechanism that makes that read possible.

**Design test**: If a player secures their fifth territory by carefully encircling it over four turns, and the payoff feels *identical* in weight to a careless first-turn neutral land grab — the fantasy has failed. The ink spread should feel *earned* in both cases, but the geographic complexity of the secured shape (more borders, more terrain features the ink crosses) should make a hard-won consolidation *visually denser* than an easy neutral claim.

**Pillar 2 (Every Strategic Move Has Weight)** is served here at the architectural level. In real-time simultaneous play, CONTESTED is a **persistent presence state**: a territory under contest is visibly grey-brown, its ownership uncertain, until the contest is resolved. Sending units into a contested territory is a commitment that plays out in real time — the opposing player can respond before the claim completes. There is no "I'll deal with that later" because the contest is live and visible. The outcome is not instantaneous, but the commitment to challenge is: once units are sent, the territory's status changes immediately, broadcasting the threat to the opponent. This is Pillar 2 applied to ownership — every territorial challenge is a declared intention, not a hidden calculation. Territory Claiming (#13) owns the resolution timing rules; Territory State broadcasts the state of contest to all observers the moment it begins and the moment it ends.

**Cross-system note on the ink spread**: The geographic fidelity of the ink animation — ink pooling at mountain ranges, spreading along coastlines, following the territory's real shape — is delivered by Globe View (#18) using Map Data (#4) geometry. Territory State's contribution is the *event* that enables it: the `ownership_changed` or `territory_contested` signal carrying the ownership fact. The Pillar 1 promise ("the territory's shape is the visual payoff") is a cross-system contract between Territory State, Globe View, and Map Data — not Territory State's to fulfill alone.

*Pillars served*: Pillar 5 (Ownership Feels Real — primary), Pillar 1 (Geography Is Strategy — the territory's shape is the visual payoff, delivered cross-system with Globe View and Map Data), Pillar 2 (Every Strategic Move Has Weight — CONTESTED-as-persistent-presence-state is its mechanical substrate; territorial challenges are declared commitments visible to both players in real time), Pillar 4 (Legible Complexity — secured/contested visual grammar is the game's primary read).

## Detailed Design

### Core Rules

#### C.1 TerritoryRecord — Per-Territory State Schema

Each territory in a live match is represented by one `TerritoryRecord`. The system maintains a dictionary keyed on `territory_id` → `TerritoryRecord`.

| Field | Type | Description |
|---|---|---|
| `territory_id` | `String` | Foreign key into Map Data (#4) — must match a `Territory.id` |
| `owner_faction_id` | `String` | Current owner: a faction ID from Faction Data (#2), or `"neutral"` |
| `status` | `TerritoryStatus` | Current ownership status — drives Globe View saturation shader |
| `contesting_faction_id` | `String` | Faction currently contesting this territory, or `""` when not contested |
| `settlement_present` | `bool` | True if Map Data reports a settlement at this territory. Cached at init; never mutated after. |
| `is_capital` | `bool` | True if Map Data reports this territory is a capital. Cached at init; never mutated after. |

`settlement_present` and `is_capital` are read from Map Data once during `initialize_match()` and cached in the record. They do not change during a match. Settlement System (#15) and Win Condition Tracker (#16) read these fields from Territory State rather than querying Map Data directly.

#### C.2 TerritoryStatus Enum

```
enum TerritoryStatus:
    NEUTRAL  = 0   # No faction owns this territory (neutral or reverted)
    SECURED  = 1   # One faction holds this territory in undisputed control
    CONTESTED = 2  # A transition is actively in progress this turn
```

`CONTESTED` is a **persistent presence state** in real-time simultaneous play. It is set by `register_claim()` when a challenge is initiated and remains active until `resolve_contest()` is called. In real-time play, CONTESTED can persist for seconds or minutes — as long as the presence condition (contesting units in territory) remains active. Territory Claiming (#13) owns the rules for when to initiate a contest (minimum unit threshold) and when to conclude it (units withdraw, are eliminated, or the claim threshold is sustained long enough to convert). Territory State records only the *fact* of contest — it does not evaluate presence, timing, or thresholds. See Edge Cases E-CONT-01 for the orphaned-CONTESTED scenario.

The `status` field is the sole driver of Globe View (#18) territory shading: `SECURED` → full faction pigment, `CONTESTED` → desaturated grey-brown, `NEUTRAL` → flat paper.

#### C.3 Match Initialization

Territory State is initialized once per match by `initialize_match(setup: MatchSetupData)`. `MatchSetupData` carries: the territory ID list (from Map Data), both players' faction IDs, and both players' starting capital territory IDs.

**Initialization sequence:**

1. Assert system is in `NOT_INITIALIZED` state. Fail with error if already initialized.
2. Validate `MatchSetupData` against 5 invariants (see below). Abort initialization if any fail.
3. For each territory ID in the territory list, create a `TerritoryRecord` with `owner_faction_id = "neutral"`, `status = NEUTRAL`, `contesting_faction_id = ""`, and `settlement_present` / `is_capital` cached from Map Data.
4. Set `player_1_capital_record.owner_faction_id = setup.player_1_faction_id` and `status = SECURED`.
5. Set `player_2_capital_record.owner_faction_id = setup.player_2_faction_id` and `status = SECURED`.
6. Transition system state to `INITIALIZED`.
7. Emit `territory_state_initialized(territory_records: Array[TerritoryRecord])` with a snapshot of all records.

**Initialization invariants (checked at step 2):**

| ID | Invariant |
|---|---|
| I-1 | Both capital territory IDs must exist in Map Data's territory roster |
| I-2 | Both capital territory IDs must have `MapData.Territory.is_capital == true` |
| I-3 | `player_1_capital_id != player_2_capital_id` (capitals must be distinct territories) |
| I-4 | Both faction IDs must have `FactionData.is_player_faction == true` |
| I-5 | `player_1_faction_id != player_2_faction_id` (factions must be distinct) |

Any invariant failure is a fatal initialization error — the system logs the specific violation and does not partially initialize.

#### C.4 Ownership Change Rules

Territory State exposes two write entry points for ownership changes: `register_claim()` and `resolve_contest()`. Only Territory Claiming (#13) and Combat System (#14) are permitted callers. No other system may invoke write methods.

**C.4.1 — Claim into NEUTRAL, no garrison**

`register_claim(territory_id, claiming_faction_id)` called on a `NEUTRAL` territory with no garrison present (Settlement System #15 has confirmed the garrison is cleared):

→ Set `owner_faction_id = claiming_faction_id`, `status = SECURED`, `contesting_faction_id = ""`.
→ Emit `ownership_changed(territory_id, "neutral", claiming_faction_id, SECURED)`.

**C.4.2 — Claim into NEUTRAL, garrison present**

`register_claim(territory_id, claiming_faction_id)` called on a `NEUTRAL` territory where a garrison is present (caller has not yet resolved combat):

→ Set `status = CONTESTED`, `contesting_faction_id = claiming_faction_id` (owner remains `"neutral"`).
→ Emit `territory_contested(territory_id, "neutral", claiming_faction_id)`.
→ Territory Claiming (#13) then triggers combat. After combat resolves, caller invokes `resolve_contest()`.

**C.4.3 — Claim into SECURED (different faction — PvP attack)**

`register_claim(territory_id, claiming_faction_id)` called on a `SECURED` territory owned by a different faction:

→ Set `status = CONTESTED`, `contesting_faction_id = claiming_faction_id` (owner remains the defending faction).
→ Emit `territory_contested(territory_id, owner_faction_id, claiming_faction_id)`.
→ Caller triggers combat. After combat resolves, caller invokes `resolve_contest()`.

**C.4.4 — Claim into SECURED (same faction — no-op)**

`register_claim(territory_id, claiming_faction_id)` called on a `SECURED` territory already owned by `claiming_faction_id`:

→ No state change. Log a warning: `"register_claim called on territory already owned by claiming faction — no-op"`.

**C.4.5 — Resolve a contested territory**

`resolve_contest(territory_id, winner_faction_id)` called after combat determines an outcome:

- If `winner_faction_id` is the contesting faction (attacker wins):
  - Record old owner: `previous_owner = record.owner_faction_id`.
  - Set `owner_faction_id = winner_faction_id`, `status = SECURED`, `contesting_faction_id = ""`.
  - Emit `ownership_changed(territory_id, previous_owner, winner_faction_id, SECURED)`.
  - If `record.is_capital == true`: additionally emit `capital_conquered(territory_id, previous_owner, winner_faction_id)`.
- If `winner_faction_id == "neutral"` (defender eliminated, territory reverts — e.g. player capital garrison destroyed):
  - Set `owner_faction_id = "neutral"`, `status = NEUTRAL`, `contesting_faction_id = ""`.
  - Emit `ownership_changed(territory_id, previous_owner, "neutral", NEUTRAL)`.
- If `winner_faction_id` is the defending owner (defender wins):
  - Set `status = SECURED`, `contesting_faction_id = ""` (owner unchanged).
  - Emit `ownership_changed(territory_id, owner_faction_id, owner_faction_id, SECURED)`.

**C.4.6 — Reset match**

`reset_match()` clears all territory records and transitions system to `NOT_INITIALIZED`.
→ Emit `territory_state_cleared`.
→ All subscribers must treat this as a full teardown — no territory data is valid after this signal.

### States and Transitions

#### Per-Territory State Machine

Each `TerritoryRecord` is an independent state machine with three states:

```
NEUTRAL ──register_claim (no garrison)──────────────────→ SECURED
NEUTRAL ──register_claim (garrison present)─────────────→ CONTESTED
SECURED ──register_claim (different faction)────────────→ CONTESTED
CONTESTED ──resolve_contest (attacker wins)─────────────→ SECURED
CONTESTED ──resolve_contest (defender wins)─────────────→ SECURED  (owner unchanged)
CONTESTED ──resolve_contest (winner = "neutral")─────────→ NEUTRAL
SECURED / NEUTRAL / CONTESTED ──reset_match()────────────→ (record destroyed)
```

| Current State | Trigger | Condition | Next State | Signals Emitted |
|---|---|---|---|---|
| NEUTRAL | `register_claim` | no garrison | SECURED | `ownership_changed` |
| NEUTRAL | `register_claim` | garrison present | CONTESTED | `territory_contested` |
| SECURED | `register_claim` | different faction | CONTESTED | `territory_contested` |
| SECURED | `register_claim` | same faction | SECURED | *(none — no-op)* |
| CONTESTED | `resolve_contest` | attacker wins | SECURED | `ownership_changed` [+ `capital_conquered` if capital] |
| CONTESTED | `resolve_contest` | defender wins | SECURED | `ownership_changed` |
| CONTESTED | `resolve_contest` | winner = "neutral" | NEUTRAL | `ownership_changed` |
| Any | `reset_match` | — | *(destroyed)* | `territory_state_cleared` |

Capitals follow the same state machine as all other territories. There is no special immunity to `CONTESTED` for capital territories — they can be challenged and resolved like any other territory. The only distinction is the additional `capital_conquered` signal emitted when a capital transitions ownership via `resolve_contest`.

#### System-Level State Machine

The Territory State System itself has two states, tracking whether a match is currently running:

```
NOT_INITIALIZED ──initialize_match()──→ INITIALIZED
INITIALIZED ──reset_match()──────────→ NOT_INITIALIZED
```

All read and write API calls require `INITIALIZED` state. Calls made while `NOT_INITIALIZED` log an error and return safe null values (empty string for IDs, `NEUTRAL` for status, empty arrays for collections).

#### API Reference

**Read API** (callable by any system; does not require write permission):

| Method | Return Type | Description |
|---|---|---|
| `get_owner(territory_id: String) → String` | String | Returns `owner_faction_id` or `"neutral"` if not found |
| `get_status(territory_id: String) → TerritoryStatus` | TerritoryStatus | Returns current status enum value |
| `get_record(territory_id: String) → TerritoryRecord` | TerritoryRecord | Returns full record (null if not found) |
| `get_all_territory_ids() → Array[String]` | Array[String] | Returns all territory IDs in the current match |
| `get_territories_by_owner(faction_id: String) → Array[String]` | Array[String] | Returns IDs of all territories owned by this faction |
| `get_contested_territories() → Array[String]` | Array[String] | Returns IDs of all territories currently in CONTESTED state |
| `is_capital(territory_id: String) → bool` | bool | Returns cached `is_capital` value from init |
| `is_initialized() → bool` | bool | Returns true if system is in INITIALIZED state |

**Write API** (restricted — only Territory Claiming #13 and Combat System #14 may call):

| Method | Description |
|---|---|
| `register_claim(territory_id: String, claiming_faction_id: String)` | Initiates a claim or contest (see C.4.1–C.4.4) |
| `resolve_contest(territory_id: String, winner_faction_id: String)` | Resolves a CONTESTED territory after combat (see C.4.5) |
| `force_set_owner(territory_id: String, faction_id: String, status: TerritoryStatus)` | Emergency override for initialization edge cases. Logs a warning when called. |

**Signal API** (emitted by Territory State; subscribed to by downstream systems):

| Signal | Payload | Primary Subscribers |
|---|---|---|
| `ownership_changed(territory_id, old_owner_faction_id, new_owner_faction_id, new_status)` | String, String, String, TerritoryStatus | Win Condition Tracker (#16), Globe View (#18) |
| `territory_contested(territory_id, owner_faction_id, contesting_faction_id)` | String, String, String | Globe View (#18) |
| `capital_conquered(territory_id, old_owner_faction_id, new_owner_faction_id)` | String, String, String | Win Condition Tracker (#16), UI Shell (#21) |
| `territory_state_initialized(territory_records)` | Array[TerritoryRecord] | Win Condition Tracker (#16), Globe View (#18) |
| `territory_state_cleared` | *(none)* | All subscribers |

All signal payloads carry complete data so subscribers never need to make a synchronous re-query inside a signal handler. A subscriber receiving `ownership_changed` has everything it needs to update its state without calling back into Territory State.

### Interactions with Other Systems

Territory State is a hub: it receives ownership outcomes from two upstream writers and broadcasts to four downstream readers. No system maintains its own independent copy of ownership data.

| System | Direction | What flows | Contract |
|---|---|---|---|
| **Map Data (#4)** | Upstream (read at init) | Territory roster, `is_capital`, `settlement_present`, neighbor IDs | Territory State reads Map Data once during `initialize_match()` to populate all TerritoryRecords. Map Data is never queried again during a match — all needed fields are cached in the record. |
| **Faction Data (#2)** | Upstream (read at init) | `is_player_faction` for invariant I-4 validation | Territory State checks that both player faction IDs satisfy `is_player_faction == true` before accepting them. Faction Data is not queried after initialization. |
| **Territory Claiming (#13)** | Upstream (write caller) | Calls `register_claim()` and `resolve_contest()` | Territory Claiming owns unit presence logic. It determines when enough units are present for a claim, resolves garrison combat outcomes, and then reports the result to Territory State via the write API. Territory State receives the *outcome*, never unit positions or counts. |
| **Combat System (#14)** | Upstream (write caller) | Calls `resolve_contest()` after PvP combat | Combat System determines the winner of contested territory combat and reports it. Territory State does not compute combat outcomes — it only records them. |
| **Settlement System (#15)** | Downstream (read + signal subscribe) | Reads `settlement_present`, `is_capital`; subscribes to `ownership_changed` | Settlement System reads cached settlement data from TerritoryRecord. It subscribes to `ownership_changed` to update settlement ownership when a territory changes hands. Settlement System never calls write methods. |
| **Win Condition Tracker (#16)** | Downstream (signal subscribe) | Subscribes to `ownership_changed`, `capital_conquered`, `territory_state_initialized` | Win Condition Tracker is a pure observer. It counts faction-owned territories and watches for capital captures to evaluate win conditions. It queries read API on `territory_state_initialized` to build its initial count, then maintains it via signals. It never calls write methods. |
| **Globe View (#18)** | Downstream (signal subscribe) | Subscribes to `ownership_changed`, `territory_contested`, `territory_state_initialized` | Globe View subscribes to ownership signals to drive the territory saturation shader: `SECURED` → full faction pigment, `CONTESTED` → desaturated grey-brown, `NEUTRAL` → flat paper. On `territory_state_initialized`, Globe View renders the starting board state. |
| **UI Shell (#21)** | Downstream (signal subscribe + on-demand read) | Subscribes to `ownership_changed` for live HUD territory counts per faction (UI Shell GUS-3 / GUS-4 delta protocol). Queries read API for ad-hoc inspection. Subscribes to `capital_conquered` for capital-loss UI notification. | UI Shell maintains both factions' running territory counters via the `ownership_changed` delta protocol — increments on `new_owner` match, decrements on `old_owner` match. |
| **Victory Screen (#33)** | Downstream (indirect, via Multiplayer transport) | Receives `ownership_changed` and `territory_state_initialized` indirectly through the client-side Territory State mirror (per Multiplayer #26). Used to display final territorial state behind the parchment overlay (Pillar 3 evidence). | Victory Screen does not subscribe directly to Territory State on the relay; it observes the mirror's signals on the client side. |
| **Multiplayer Networking (#26)** | Downstream (signal transport) | On the relay: Multiplayer subscribes to `ownership_changed`, `territory_contested`, `territory_state_initialized` and broadcasts each as `_rpc_*` to both clients (reliable). On clients: Multiplayer receives RPCs and applies them to the client-side Territory State mirror, then re-emits the equivalent local Godot signal so client-side subscribers (Globe View, UI Shell, etc.) work identically on relay and client. | Pure transport role per Multiplayer MN-5; the relay is the authoritative writer, the client mirror is read-only. |

## Formulas

Territory State performs no arithmetic calculations. All ownership transitions are deterministic state machine steps (see Section C). No probability, no resource math, no damage formulas — those belong to the systems that call into Territory State (Territory Claiming #13, Combat System #14).

**Named Constants**

| Constant | Value | Type | Description |
|---|---|---|---|
| `NEUTRAL_FACTION_ID` | `"neutral"` | String sentinel | The canonical owner ID for an unclaimed territory. Used in all ownership comparisons — no system may hardcode a different string. |
| `NO_CONTESTER_ID` | `""` | String sentinel | The canonical value of `contesting_faction_id` when no contest is active. Empty string, not null. |

**Behavioral Invariant — CONTESTED State Integrity**

The one formal constraint this system enforces:

> **INV-CONT**: For all territory records `r`, if `r.status == CONTESTED` then `r.contesting_faction_id != ""`. A CONTESTED territory must always have an identified contester. An orphaned CONTESTED — status CONTESTED with no valid `contesting_faction_id` — is an illegal state.

Expressed: `∀ r ∈ territory_records : r.status == CONTESTED ⇒ r.contesting_faction_id ≠ ""`

In real-time simultaneous play, CONTESTED is no longer a brief within-turn transient — it is a persistent presence state that may remain active across real time. The old invariant (no CONTESTED at `turn_ended`) is retired with the Turn State Machine. The new invariant enforces *internal consistency*: any CONTESTED territory must have a named contester that `resolve_contest()` can resolve against. Territory State validates this when setting CONTESTED — `register_claim()` always writes `contesting_faction_id` before emitting `territory_contested`. If `contesting_faction_id` is ever found empty on a CONTESTED record, it is a programming error (see Edge Cases, E-CONT-01). Territory State logs the violation but does not auto-resolve — the orphaned state is held for diagnosis.

**Cross-System Formula Dependencies**

No formulas in this system reference or produce values used by other systems' formulas. The entity registry has no formula entries for Territory State. The only values crossing boundaries are the `territory_id` string and `owner_faction_id` string — both are identity references, not computed outputs.

## Edge Cases

### E-CONT-01 — Orphaned CONTESTED territory (INV-CONT violation)

**Scenario**: A territory is in CONTESTED state but its `contesting_faction_id` is `""` — either because a programming error in `register_claim()` failed to set it, or because an internal state mutation corrupted the record. This violates INV-CONT.

**Expected behavior**: If Territory State detects an orphaned CONTESTED record (status CONTESTED, `contesting_faction_id == ""`), it logs a violation: `"INV-CONT violated: territory [id] is CONTESTED with no contesting_faction_id — internal state is corrupt"`. The record is **not** auto-resolved. The CONTESTED status is held so the bug is observable in Globe View (grey-brown display). No signals are emitted for the orphaned state itself. Any subsequent `resolve_contest()` call on this territory will fail the E-ID-01 guard (winner not recognized) and also log an error.

**Distinction from long-running CONTESTED**: A territory in CONTESTED state for minutes with a valid `contesting_faction_id` is **not** a bug — it is normal real-time play where Territory Claiming (#13) is evaluating the ongoing presence condition. E-CONT-01 applies only to the structurally invalid case (empty contester ID), not to duration.

**Implementation note**: `register_claim()` must atomically set both `status = CONTESTED` and `contesting_faction_id` before emitting `territory_contested`. Setting the status first and the ID second creates a brief window where INV-CONT could be violated if the emitted signal triggers a re-entrant read. Commit both fields together, then emit.

---

### E-CONT-02 — `register_claim()` on an already-CONTESTED territory

**Scenario**: `register_claim(territory_id, faction_b)` is called on a territory already in CONTESTED state because a prior `register_claim()` was not yet resolved.

**Expected behavior**: `register_claim()` rejects the call. Logs: `"register_claim called on already-CONTESTED territory [id] — resolve_contest() must be called before a new claim can be registered"`. No state change. No signals emitted. The existing `contesting_faction_id` is not overwritten.

---

### E-ID-01 — `resolve_contest()` with unrecognized winner ID

**Scenario**: `resolve_contest(territory_id, winner_faction_id)` is called where `winner_faction_id` does not match the territory's current `owner_faction_id`, does not match `contesting_faction_id`, and is not `"neutral"`.

**Expected behavior**: `resolve_contest()` validates that `winner_faction_id` is one of: `owner_faction_id`, `contesting_faction_id`, or `"neutral"`. If none match, logs an error naming the unrecognized ID and the territory. No state change. No signals emitted. Territory remains CONTESTED.

---

### E-ID-02 — `register_claim()` with `"neutral"` as claiming faction

**Scenario**: `register_claim(territory_id, "neutral")` is called — the sentinel string `"neutral"` is passed as the claimer.

**Expected behavior**: `register_claim()` validates that `claiming_faction_id != NEUTRAL_FACTION_ID` before processing. If the string is `"neutral"`, logs: `"register_claim called with NEUTRAL_FACTION_ID as claiming_faction_id — neutral cannot initiate a claim"`. No state change. No signals emitted.

---

### E-ID-03 — `resolve_contest()` on a non-CONTESTED territory

**Scenario**: `resolve_contest()` is called on a territory whose current status is NEUTRAL or SECURED — either because `register_claim()` was never called, the prior `resolve_contest()` already completed, or the territory hit the C.4.4 no-op path and never entered CONTESTED.

**Expected behavior**: `resolve_contest()` checks that `status == CONTESTED` before processing. If not, logs: `"resolve_contest called on territory [id] which is not CONTESTED — current status: [status]. Call ignored."` No state change. No signals emitted.

**Downstream correctness**: This guard is load-bearing for Win Condition correctness. Without it, a paired `register_claim()` / `resolve_contest()` caller that hits the no-op path would fire a spurious `ownership_changed` signal — and if the territory is a capital, a spurious `capital_conquered`. See also E-NOOP-01.

---

### E-INIT-01 — `initialize_match()` called twice without `reset_match()`

**Scenario**: `initialize_match()` is called while the system is already in INITIALIZED state.

**Expected behavior**: `initialize_match()` checks system state first. If already INITIALIZED, logs: `"initialize_match called while system is already INITIALIZED — call reset_match() first"`. Does not overwrite existing records. Does not re-emit `territory_state_initialized`. Existing match state is fully preserved.

---

### E-INIT-02 — `reset_match()` called while a territory is CONTESTED

**Scenario**: A session lifecycle event forces `reset_match()` before Territory Claiming or Combat System resolves an in-flight contest.

**Expected behavior**: `reset_match()` does not check territory states before executing. It unconditionally clears all records and transitions to NOT_INITIALIZED regardless of any territory being CONTESTED. Emits `territory_state_cleared` after clearing. Does **not** emit `ownership_changed` or `territory_contested` for in-flight contests — `territory_state_cleared` is the single broadcast that tells all subscribers to discard all territory data. Logs a warning for each CONTESTED territory cleared without resolution, naming the territory ID.

---

### E-READ-01 — Read API called in NOT_INITIALIZED state

**Scenario**: Any read method (`get_owner()`, `get_status()`, `get_record()`, `get_all_territory_ids()`, `get_territories_by_owner()`, `get_contested_territories()`, `is_capital()`) is called before `initialize_match()` has been called.

**Expected behavior**: Each read method checks `is_initialized()` first. If NOT_INITIALIZED, logs a warning (not an error — boot sequencing may trigger this legitimately) and returns a safe null value: `""` for String returns, `TerritoryStatus.NEUTRAL` for status returns, `null` for `get_record()`, empty `Array[String]` for array returns, `false` for `is_capital()`. Never crashes.

---

### E-POST-MATCH-READ — Read API between `match_ended` and `reset_match()`

**Scenario**: Game Session Lifecycle emits `match_ended`. Win Condition Tracker or UI Shell then calls `get_owner()` or `get_territories_by_owner()` to display end-game results — before `reset_match()` has been called.

**Expected behavior**: All read API methods return valid, accurate data reflecting the final ownership state. The system remains in INITIALIZED state until `reset_match()` is explicitly called. `is_initialized()` returns `true`. No data is cleared or invalidated by `match_ended` — that signal is a lifecycle event from outside Territory State and does not drive internal state.

**Why this matters**: The window between `match_ended` and `reset_match()` is when end-game screens display final territory ownership. If read methods returned null in this window, end-game UI would have no data to render.

---

### E-CAP-01 — Both capitals contested simultaneously (real-time simultaneous play)

**Scenario**: In real-time simultaneous play, both players can act at the same moment. Player A's units contest Player B's capital while Player B's units contest Player A's capital. Both `register_claim()` calls fire; both capitals enter CONTESTED. Both `resolve_contest()` calls then fire (in whatever order combat resolves). Both `capital_conquered` signals fire.

**Expected behavior**: Territory State fires `capital_conquered` independently for each conquest, in the order `resolve_contest()` calls arrive. It does not attempt to detect, suppress, or sequence the double-conquest — that is Win Condition Tracker's responsibility. Each `resolve_contest()` triggers exactly its own signals with no coordination between them.

**Cross-GDD dependency**: Win Condition Tracker (#16) GDD must explicitly specify how it handles receiving two `capital_conquered` signals in close temporal sequence (potentially within the same frame) and what tiebreak logic (if any) applies. In real-time play this is a realistic scenario, not a defensive edge case.

---

### E-WIN-01 — All 5 territories owned by one faction

**Scenario**: `ownership_changed` delivers the 5th territory to a faction. `get_territories_by_owner(winning_faction)` now returns all 5 IDs; `get_territories_by_owner("neutral")` and `get_territories_by_owner(other_faction)` both return empty arrays.

**Expected behavior**: Territory State returns accurate data. No special "all-territories-owned" signal is emitted. Win Condition Tracker (#16) detects the victory via `ownership_changed` and evaluates win conditions independently.

**Responsibility boundary**: Territory State is NOT responsible for win detection. Any code added here to detect total ownership would create dual responsibility with Win Condition Tracker and violates the single-responsibility of this system.

---

### E-SIG-01 — Subscriber signal handler crash

**Scenario**: Territory State emits `ownership_changed`. A subscriber (e.g., Globe View's shader update function) throws an unhandled error in its handler. In Godot 4, `emit_signal()` is synchronous — a crash in a handler can unwind to the emitter.

**Expected behavior**: Territory State's own state is already consistent — the TerritoryRecord was committed fully before `emit_signal()` was called. The crash in the subscriber is logged by Godot's runtime error handler; Territory State does not swallow it.

**Implementation constraint (mandatory)**: Every write method (C.4.1–C.4.5) must commit the TerritoryRecord fully *before* calling `emit_signal()`. Signal emission is notification, not transaction. If the record is mutated after or atomically during emission, a subscriber crash could leave the record in an internally inconsistent state (e.g., `status = CONTESTED` with `owner_faction_id` already changed to the winner). This commit-before-emit ordering is mandatory for all write methods.

---

### E-NOOP-01 — `resolve_contest()` called after a no-op `register_claim()`

**Scenario**: A caller wraps all claims in a `register_claim()` → `resolve_contest()` pair. It calls `register_claim("iberia", "faction_A")` on a territory already SECURED by `faction_A` (C.4.4 no-op). The territory stays SECURED. The caller then calls `resolve_contest("iberia", "faction_A")` expecting to confirm ownership.

**Expected behavior**: `resolve_contest()` finds the territory in SECURED state (not CONTESTED) and applies the E-ID-03 guard: logs the status mismatch, makes no state change, emits no signals.

**Why this matters**: Without the E-ID-03 guard, a spurious `ownership_changed` would fire with identical old and new owner values — Win Condition Tracker would re-evaluate territory counts on unchanged data. If the territory is a capital, a spurious `capital_conquered` could follow.

---

### E-FORCE-01 — `force_set_owner()` called on a CONTESTED territory

**Scenario**: The emergency override is used on a territory currently in CONTESTED state — e.g., to shortcut a stuck contest during test setup.

**Expected behavior**: `force_set_owner()` accepts the call (it is an emergency override by design), applies the new `owner_faction_id` and `status` directly, clears `contesting_faction_id = ""`, and logs a warning with territory ID, previous state, and new state. Emits `ownership_changed` with old and new owner. If the territory is a capital and the owner changed, additionally emits `capital_conquered`. Does NOT emit `territory_contested` (the contest is being overridden, not initiated).

---

### E-FORCE-02 — `force_set_owner()` called with `status = CONTESTED` as target

**Scenario**: `force_set_owner("anatolia", "faction_A", CONTESTED)` is called — attempting to force a territory into CONTESTED state via the emergency path.

**Expected behavior**: Rejected. Logs: `"force_set_owner called with status=CONTESTED — CONTESTED is only reachable via register_claim(). Call ignored."` No state change. `force_set_owner()` accepts only `NEUTRAL` or `SECURED` as valid target status values.

**Why this matters**: A territory forced to CONTESTED via this path would have: no `territory_contested` signal (Globe View shows wrong color), empty `contesting_faction_id` (so `resolve_contest()` has no valid winner to compare against), and no caller holding the resolution obligation. The resulting state is unresolvable without further emergency calls. Preventing CONTESTED as a `force_set_owner()` target is a categorical safeguard.

## Dependencies

### Upstream (systems Territory State depends on)

| System | ID | What Territory State needs | At what point |
|---|---|---|---|
| **Map Data** | #4 | Full territory roster (`territory_id`, `is_capital`, `settlement_present`, neighbor IDs for adjacency validation) | `initialize_match()` — read once, cached into TerritoryRecords, never queried again during a match |
| **Faction Data** | #2 | `is_player_faction` for both player faction IDs (invariant I-4 validation) | `initialize_match()` — read once for validation, not cached |
| **Game Session Lifecycle** | #1 | `match_ended` signal — Territory State takes no action but remains fully readable until `reset_match()` is called (E-POST-MATCH-READ). `player_disconnected(faction_id)` — Territory State does not act on this directly; Game Session calls `reset_match()` via the forfeit path if the grace period expires. `turn_ended` signal dependency **REMOVED** — the real-time model has no turn boundaries. | Ongoing during match |

**Map Data and Faction Data are read-only dependencies.** Territory State never writes to them. Map Data GDD (#4) and Faction Data GDD (#2) must list Territory State as a downstream dependent in their Dependencies sections.

### Downstream (systems that depend on Territory State)

| System | ID | What it needs from Territory State | How it accesses it |
|---|---|---|---|
| **Territory Claiming** | #13 | Write access to `register_claim()`, `resolve_contest()`. Reads ownership to validate claim preconditions. | Write API (only permitted write caller alongside #14). Read API. **Pillar 3 note**: Territory State is intentionally symmetric between a neutral-claim path and a PvP-attack path (both can produce CONTESTED; both resolve via `resolve_contest()`). Territory Claiming is responsible for delivering Pillar 3's patience-vs-aggression asymmetry through its own rules and costs. Territory State records outcomes only — it does not privilege either path. |
| **Combat System** | #14 | Write access to `resolve_contest()` after determining a contest winner. **Pillar 2 contract**: Combat System must call `resolve_contest()` atomically once a combat outcome is determined — the outcome must be committed to Territory State before any signal is emitted or any caller returns. Combat resolution is synchronous even in real-time play; a combat outcome that lingers unregistered is a caller contract violation. | Write API (only permitted write caller alongside #13). |
| **Settlement System** | #15 | `settlement_present` and `is_capital` from TerritoryRecord. Subscribes to `ownership_changed` to update settlement ownership when a territory changes hands. | Read API + signal subscription. |
| **Win Condition Tracker** | #16 | Initial territory ownership snapshot (via `territory_state_initialized`). Ongoing ownership changes (via `ownership_changed`). Capital captures (via `capital_conquered`). | Signal subscriptions (3 signals). No write access. |
| **Globe View** | #18 | Initial ownership state for board render (via `territory_state_initialized`). Ongoing status changes to drive saturation shader (via `ownership_changed`, `territory_contested`). Full board teardown (via `territory_state_cleared`). | Signal subscriptions (3 signals). No write access. |
| **UI Shell** | #21 | Per-territory ownership and status on user interaction (panel open, territory inspect). Capital conquest notification for UI event (via `capital_conquered`). | On-demand Read API queries + `capital_conquered` subscription. |

### Bidirectionality Requirement

Per design-doc standards, each downstream system's GDD must list Territory State (#8) in its own Dependencies section. Specifically:

- **Territory Claiming (#13) GDD**: Must state its write-caller contract — it must call `resolve_contest()` in the same action sequence that called `register_claim()` when a garrison or PvP contest is involved.
- **Combat System (#14) GDD**: Must state its write-caller contract — after determining a contest winner, it must call `resolve_contest()` before control returns to the session turn loop.
- **Win Condition Tracker (#16) GDD**: Must explicitly handle receiving two `capital_conquered` signals in a single turn (E-CAP-01) and specify tiebreak logic.
- **Globe View (#18) GDD**: Must handle `territory_state_cleared` as a full board teardown, resetting all shader state on this signal.

### Who calls `reset_match()`

Game Session Lifecycle (#1) is responsible for calling `reset_match()` as part of its match teardown sequence. The expected sequence:

1. Game Session Lifecycle emits `match_ended` (Territory State remains fully readable for end-game UI)
2. Game Session Lifecycle calls `territory_state.reset_match()` as part of session teardown
3. Territory State emits `territory_state_cleared`; transitions to NOT_INITIALIZED

This call sequencing must be documented in the Game Session Lifecycle GDD (#1) as part of its match teardown protocol.

## Tuning Knobs

Territory State contains no tunable gameplay values. All numeric values that affect ownership transitions (e.g., units required to claim, combat strength thresholds, starting gold) are owned by upstream systems. Territory State records outcomes — it does not determine them.

**TK-1 — MVP Territory Count**

| Knob | Current Value | Safe Range | Effect |
|---|---|---|---|
| `MVP_TERRITORY_COUNT` | 5 | 3–120+ | Total number of territories tracked in a live match. MVP hardcodes 5 (iberia, gaul, scandinavia, anatolia, egypt). Tier 3 scales to 120+ without structural change to TerritoryRecord or the state machine. |

This is a configuration constant, not a gameplay tuning value — increasing it does not change match dynamics, only map size. The TerritoryRecord schema and state machine are identical at 5 territories or 120.

**Non-tunable by design**: The two sentinel strings (`NEUTRAL_FACTION_ID = "neutral"`, `NO_CONTESTER_ID = ""`) are constants, not tunable knobs — changing them would require updating every system that constructs or compares faction ID strings. They are architectural commitments, not balance parameters.

## Visual/Audio Requirements

Territory State is the data source for the Globe View saturation shader (#18) — its `status` field per territory drives the primary visual grammar of the game. Territory State does not render anything itself; it emits signals that Globe View translates into visuals.

**Visual mapping (owned by Globe View #18, driven by Territory State signals):**

| Territory Status | Visual Representation | Signal that triggers it |
|---|---|---|
| `NEUTRAL` | Flat paper — uncolored, no faction pigment | `territory_state_initialized` (initial state) |
| `SECURED` | Full faction pigment at the owning faction's color | `ownership_changed` with `new_status = SECURED` |
| `CONTESTED` | Desaturated grey-brown — pigment receding or not yet established | `territory_contested` OR `ownership_changed` with `new_status = CONTESTED` |

**Ink spread animation**: When `ownership_changed` fires with `new_status = SECURED`, Globe View (#18) triggers the faction pigment spread animation originating from the point of incursion. The animation shape (coastal spread, mountain pooling) is determined by the territory's geometry in Map Data — Territory State carries only the ownership fact. Animation execution is a Globe View concern.

**Capital conquest**: When `capital_conquered` fires, a distinct visual + audio callout is expected. The specific callout (sound, screen flash, UI notification) is owned by UI Shell (#21) and the Audio system — Territory State fires the signal; it does not specify the presentation.

**Audio events** (fired in response to Territory State signals — all owned by Audio system):
- `ownership_changed` (NEUTRAL → SECURED): claim confirmed sound
- `territory_contested`: contest initiated sound
- `capital_conquered`: capital-loss sting (distinct, high weight)
- `territory_state_cleared`: match-end / board-reset sound (if any)

## UI Requirements

Territory State owns no UI elements. It is the data source; UI Shell (#21) owns all presentation.

**Data exposed to UI (via Read API):**

| UI Use Case | Method called | Display |
|---|---|---|
| Player inspects a territory | `get_record(territory_id)` | Owner faction name, status (Secured / Contested / Neutral), settlement present, capital flag |
| HUD territory count | `get_territories_by_owner(faction_id)` | "You control X / 5 territories" |
| End-game ownership summary | `get_territories_by_owner(faction_id)` × 2 | Final faction ownership counts per player |
| CONTESTED indicator | `get_contested_territories()` | List of territories currently in grey-brown (for any HUD badge or tooltip) |

**Capital conquest notification**: When `capital_conquered` fires, UI Shell (#21) subscribes and displays a capital-loss notification to the appropriate player. The content and timing of this notification are UI Shell's concern — Territory State fires the signal and carries the payload (territory ID, old owner, new owner).

**No player-facing error UI**: Territory State logs errors internally (invalid calls, INV-CONT violations) but never surfaces them to the player as dialogs or HUD alerts. All error output is developer-facing log entries only.

## Acceptance Criteria

*Story type: Logic — all criteria in AC-INIT, AC-STATE, AC-READ, AC-SIGNAL, and AC-EDGE require blocking automated unit tests in `tests/unit/territory-state/`. AC-IMPL criteria are verified by code inspection.*

### AC-INIT: Initialization

**H-1.** After `initialize_match(setup)` completes successfully, `is_initialized()` returns `true`.

**H-2.** After `initialize_match(setup)` completes, `get_all_territory_ids()` returns an array of exactly 5 IDs matching the territory roster provided in `setup` — no extras, no omissions.

**H-3.** After `initialize_match(setup)`, the player 1 capital territory has `owner_faction_id == setup.player_1_faction_id` and `status == SECURED`.

**H-4.** After `initialize_match(setup)`, the player 2 capital territory has `owner_faction_id == setup.player_2_faction_id` and `status == SECURED`.

**H-5.** After `initialize_match(setup)`, every non-capital territory has `owner_faction_id == "neutral"`, `status == NEUTRAL`, and `contesting_faction_id == ""`.

**H-6.** After `initialize_match(setup)`, both capital TerritoryRecords have `is_capital == true`. All non-capital TerritoryRecords have `is_capital == false`.

**H-7.** After `initialize_match(setup)`, `settlement_present` on each TerritoryRecord matches the value returned by Map Data for that territory ID — not left at a default.

**H-8.** `initialize_match(setup)` emits exactly one `territory_state_initialized` signal. The payload is an `Array[TerritoryRecord]` whose length equals the number of territories initialized.

**H-9.** When `initialize_match(setup)` is called with a capital territory ID that does not exist in Map Data (invariant I-1 violated), the call is rejected: no records are created, `is_initialized()` returns `false`, and no signal is emitted.

**H-10.** When `initialize_match(setup)` is called with a capital territory ID whose `is_capital` in Map Data is `false` (invariant I-2 violated), the call is rejected: no records are created, `is_initialized()` returns `false`, and no signal is emitted.

**H-11.** When `initialize_match(setup)` is called with `player_1_capital_id == player_2_capital_id` (invariant I-3 violated), the call is rejected with no partial initialization.

**H-12.** When `initialize_match(setup)` is called with a faction ID whose `FactionData.is_player_faction == false` (invariant I-4 violated), the call is rejected with no partial initialization.

**H-13.** When `initialize_match(setup)` is called with `player_1_faction_id == player_2_faction_id` (invariant I-5 violated), the call is rejected with no partial initialization.

**H-14.** After `reset_match()` is called on an INITIALIZED system, `is_initialized()` returns `false`, and all previously valid territory IDs return safe null values from the read API.

### AC-STATE: Ownership State Transitions

**H-15.** When `register_claim(territory_id, faction_a)` is called on a territory with `status == NEUTRAL` and no garrison present, the resulting TerritoryRecord has `owner_faction_id == faction_a`, `status == SECURED`, and `contesting_faction_id == ""`. (C.4.1)

**H-16.** When `register_claim(territory_id, faction_a)` is called on a territory with `status == NEUTRAL` and a garrison present, the resulting TerritoryRecord has `status == CONTESTED`, `contesting_faction_id == faction_a`, and `owner_faction_id == "neutral"` (owner unchanged). (C.4.2)

**H-17.** When `register_claim(territory_id, faction_b)` is called on a territory with `status == SECURED` and `owner_faction_id == faction_a` (different faction), the resulting TerritoryRecord has `status == CONTESTED`, `contesting_faction_id == faction_b`, and `owner_faction_id == faction_a` (unchanged). (C.4.3)

**H-18.** When `register_claim(territory_id, faction_a)` is called on a territory with `status == SECURED` and `owner_faction_id == faction_a` (same faction), the TerritoryRecord is unchanged — `owner_faction_id`, `status`, and `contesting_faction_id` are identical before and after the call. No signals are emitted. (C.4.4)

**H-19.** When `resolve_contest(territory_id, contesting_faction)` is called on a CONTESTED territory and the winner is the contesting faction (attacker wins), the resulting TerritoryRecord has `owner_faction_id == contesting_faction`, `status == SECURED`, and `contesting_faction_id == ""`. (C.4.5 — attacker wins)

**H-20.** When `resolve_contest(territory_id, owner_faction)` is called on a CONTESTED territory and the winner is the defending owner (defender wins), the resulting TerritoryRecord has `owner_faction_id == owner_faction` (unchanged), `status == SECURED`, and `contesting_faction_id == ""`. (C.4.5 — defender wins)

**H-21.** When `resolve_contest(territory_id, "neutral")` is called on a CONTESTED territory, the resulting TerritoryRecord has `owner_faction_id == "neutral"`, `status == NEUTRAL`, and `contesting_faction_id == ""`. (C.4.5 — revert to neutral)

**H-22.** When `resolve_contest()` is called on a capital territory (where `is_capital == true`) and the attacker wins, `capital_conquered` is emitted in addition to `ownership_changed`. When the defender wins or the territory reverts to neutral, `capital_conquered` is NOT emitted.

**H-23.** After `reset_match()` completes, `is_initialized()` returns `false` and `territory_state_cleared` has been emitted exactly once.

### AC-READ: Read API Correctness

**H-24.** `get_owner(territory_id)` returns the current `owner_faction_id` string from the TerritoryRecord for that ID. When called with an ID not in the roster, returns `"neutral"` (does not crash).

**H-25.** `get_status(territory_id)` returns the current `TerritoryStatus` enum value for that territory. When called with an ID not in the roster, returns `TerritoryStatus.NEUTRAL` (does not crash).

**H-26.** `get_record(territory_id)` returns the full TerritoryRecord object for valid IDs. When called with an ID not in the roster, returns `null` (does not crash).

**H-27.** `get_territories_by_owner(faction_id)` returns an array containing exactly the territory IDs whose `owner_faction_id` matches `faction_id`. When no territories match, returns an empty `Array[String]` (does not return null).

**H-28.** `get_contested_territories()` returns an array containing exactly the territory IDs whose `status == CONTESTED`. When no territories are contested, returns an empty `Array[String]` (does not return null).

**H-29.** `is_capital(territory_id)` returns the cached `is_capital` value from the TerritoryRecord. For a known non-capital territory, returns `false`; for a known capital territory, returns `true`.

**H-30.** After `match_ended` is signaled (by Game Session Lifecycle) but before `reset_match()` is called, all read API methods return valid data reflecting final match state. `is_initialized()` returns `true`. (E-POST-MATCH-READ)

### AC-SIGNAL: Signal Payload Correctness

**H-31.** `ownership_changed` emitted by a C.4.1 transition (NEUTRAL → SECURED) carries: `territory_id` matching the claimed territory, `old_owner_faction_id == "neutral"`, `new_owner_faction_id` matching the claiming faction, `new_status == SECURED`.

**H-32.** `territory_contested` emitted by a C.4.2 transition (NEUTRAL → CONTESTED) carries: `territory_id` matching the territory, `owner_faction_id == "neutral"`, `contesting_faction_id` matching the claiming faction. No `ownership_changed` signal is emitted for this transition.

**H-33.** `territory_contested` emitted by a C.4.3 transition (SECURED → CONTESTED) carries: `territory_id` matching the territory, `owner_faction_id` matching the defending faction, `contesting_faction_id` matching the attacking faction. No `ownership_changed` signal is emitted for this transition.

**H-34.** `ownership_changed` emitted by a C.4.5 `resolve_contest()` (attacker wins) carries: `territory_id` matching the territory, `old_owner_faction_id` matching the previous owner (not `""` and not the winner), `new_owner_faction_id` matching the winner, `new_status == SECURED`.

**H-35.** `capital_conquered` emitted when a capital territory changes ownership carries: `territory_id` matching the capital, `old_owner_faction_id` matching the deposed faction, `new_owner_faction_id` matching the conquering faction. `new_owner_faction_id` is never `"neutral"` in this signal (revert-to-neutral paths do not emit `capital_conquered`).

**H-36.** `territory_state_initialized` payload contains an `Array[TerritoryRecord]` of length 5 (MVP) where each record's `territory_id` is unique and matches an entry in the Map Data roster. The two capital records have `status == SECURED`; the remaining three have `status == NEUTRAL`.

**H-37.** `territory_state_cleared` is emitted with no payload arguments. Subscribers receive the signal with zero parameters.

### AC-EDGE: Edge Case Guards

**H-38.** When `register_claim()` is called on a territory with `status == CONTESTED`, the call is rejected: no field on the TerritoryRecord changes, no signal is emitted, and the existing `contesting_faction_id` is not overwritten. An error is logged. (E-CONT-02)

**H-39.** When a TerritoryRecord has `status == CONTESTED` and `contesting_faction_id == ""` (orphaned CONTESTED, INV-CONT violation), an error is logged naming the affected territory ID. The record's fields are unchanged — no auto-resolution occurs. Any subsequent `resolve_contest()` on this territory is rejected by the E-ID-01 guard (empty string does not match any valid winner). (E-CONT-01)

**H-40.** When `resolve_contest(territory_id, unknown_id)` is called where `unknown_id` does not match `owner_faction_id`, `contesting_faction_id`, or `"neutral"`, the call is rejected: no state change, no signals emitted, territory remains CONTESTED, and an error is logged naming the unrecognized ID. (E-ID-01)

**H-41.** When `register_claim(territory_id, "neutral")` is called, the call is rejected: no state change, no signal emitted, and an error is logged. (E-ID-02)

**H-42.** When `resolve_contest()` is called on a territory whose `status == NEUTRAL` or `status == SECURED`, the call is rejected: no state change, no signals emitted, and an error is logged naming the current status. (E-ID-03)

**H-43.** When `initialize_match()` is called while the system is already in INITIALIZED state, the call is rejected: existing TerritoryRecords are unchanged, `territory_state_initialized` is not re-emitted, and `is_initialized()` continues to return `true`. (E-INIT-01)

**H-44.** When `reset_match()` is called while one or more territories are in CONTESTED state, the reset executes unconditionally: all records are cleared, `territory_state_cleared` is emitted, `is_initialized()` returns `false`, and a warning is logged for each CONTESTED territory cleared. No `ownership_changed` or `territory_contested` signals are emitted for the in-flight contests. (E-INIT-02)

**H-45.** When any read method (`get_owner`, `get_status`, `get_record`, `get_all_territory_ids`, `get_territories_by_owner`, `get_contested_territories`, `is_capital`) is called while the system is NOT_INITIALIZED, the method returns its safe null value (`""`, `TerritoryStatus.NEUTRAL`, `null`, empty array, or `false` respectively) and does not throw a runtime error. (E-READ-01)

**H-46.** When `force_set_owner(territory_id, faction_id, CONTESTED)` is called with `status = CONTESTED` as the target, the call is rejected: no state change, no signal emitted, and an error is logged. (E-FORCE-02)

### AC-IMPL: Implementation Constraints

**H-47.** [INSPECTION] In every write method that modifies a TerritoryRecord and then emits a signal (C.4.1, C.4.2, C.4.3, C.4.5), all mutations to the TerritoryRecord fields (`owner_faction_id`, `status`, `contesting_faction_id`) are fully assigned before the first `emit_signal()` call in that method. No field assignment appears after any `emit_signal()` call in the same write path. (E-SIG-01)

**H-48.** [INSPECTION] The write methods `register_claim()`, `resolve_contest()`, and `force_set_owner()` are only invoked from Territory Claiming (#13) and Combat System (#14). No other system file contains a call to these methods.

**H-49.** [INSPECTION] The sentinel constant `NEUTRAL_FACTION_ID` is defined once in Territory State and used for all neutral-ownership comparisons throughout the system. No other file hardcodes the string `"neutral"` as an ownership value in a comparison or assignment context.

---

> **S1 Regression: H-15** — C.4.1 (NEUTRAL + no garrison → SECURED) is the most common ownership path. A regression here means every normal claim produces wrong state and Globe View renders incorrect colors for every secured territory.

> **S1 Regression: H-45** — Read API in NOT_INITIALIZED state must never crash. A regression means any system that calls read during boot or teardown throws an unhandled exception that can halt the engine.

> **S1 Regression: H-22** — `capital_conquered` emission on attacker-wins `resolve_contest()` is the sole trigger for Win Condition Tracker to detect player elimination. A regression means a capital can fall with no win detection, leaving the match permanently non-terminating.

> **S1 Regression: H-43** — If `initialize_match()` can overwrite an existing INITIALIZED state, a timing bug in Game Session Lifecycle silently resets mid-match territory state with no signal to downstream systems.

> **S1 Regression: H-47** [INSPECTION] — Commit-before-emit ordering. A subscriber crash mid-signal with uncommitted record state leaves TerritoryRecord internally inconsistent, producing wrong results from every subsequent read API call without any error log.

## Open Questions

The following questions are deferred to Architecture Decision Records before implementation begins. They are design-level questions whose answers will constrain the implementation but do not affect the GDD's behavioral specification.

**ADR-1 — Territory State Autoload Architecture**
Should Territory State be implemented as a Godot Autoload singleton (globally accessible, like `SaveLoadManager`) or as a scene-local node passed by dependency injection to each system that needs it? The write-caller restriction (only #13 and #14 may call write methods) is harder to enforce in an Autoload pattern where any code can call any method. Dependency injection would allow the reference to be passed only to permitted callers, making the restriction structurally enforced rather than convention-only.

**ADR-2 — Signal Bus vs. Direct Signal Connections**
Do Territory State signals connect directly to subscriber nodes (direct wiring), or route through a global signal bus (decoupled, observable from anywhere)? Direct connections require Territory State to hold references to all subscribers. A signal bus means any system can subscribe without Territory State knowing. Given that Territory State is a hub with 5+ subscribers, the connection pattern significantly affects testability and how `territory_state_cleared` tears down gracefully.

**ADR-3 — Write-Caller Enforcement**
The GDD specifies that only Territory Claiming (#13) and Combat System (#14) may call write methods. Should this restriction be:
- (A) Convention only — documented in GDD, enforced by code review
- (B) Runtime guard — write methods check caller identity (GDScript cannot easily introspect caller, so this may not be viable)
- (C) Structural — write methods only exposed via an interface passed specifically to permitted callers

The answer determines whether the restriction is testable (AC-IMPL H-48 is currently [INSPECTION]).

**ADR-4 — Match Initialization Protocol**
Who owns `MatchSetupData` construction and who calls `initialize_match()`? Game Session Lifecycle (#1) is the natural owner of match setup, but it currently has no specified dependency on Territory State in its GDD. The initialization sequence (which autoload starts first, which system calls which) needs to be locked before any of these systems are implemented. This ADR should be resolved jointly with the Game Session Lifecycle ADR on Match Initialization Protocol (already flagged in GDD #1).

**Open Design Question — Ink Spread Point of Incursion**
The Player Fantasy (Section B) describes "a single drop of faction pigment lands at the *point of their incursion* and spreads." For Globe View (#18) to implement this correctly, it needs to know *where the attacking unit was* at the moment of the claim — which is unit-position information owned by Unit Movement (#12), not Territory State. Territory State's `ownership_changed` signal correctly carries only the ownership fact (no unit position).

Resolution options for the Globe View GDD authoring session:
- **Option A (recommended)**: Globe View subscribes to both `ownership_changed` (from Territory State) and the unit's last-position event (from Unit Movement), and combines them to determine ink spread origin.
- **Option B**: Accept that ink spread originates from territory centroid (no point-of-incursion tracking). Section B's "point of incursion" language becomes aspirational rather than literal.
- **Option C**: Add a `point_of_incursion: Vector2` field to `ownership_changed`. Not recommended — pollutes Territory State with rendering concerns.

This question must be resolved when Globe View (#18) GDD is authored. Territory State's current signal design is correct for all options.
