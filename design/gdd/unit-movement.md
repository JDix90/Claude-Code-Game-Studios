# Unit Movement System

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-05-02
> **Author**: User + Agents (game-designer, gameplay-programmer, systems-designer, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 2 (Every Strategic Move Has Weight), Pillar 4 (Legible Complexity)

## Overview

The Unit Movement System converts player-issued move orders into continuous real-time unit movement along the optimal grid path. When a player selects a unit and clicks a destination cell, Unit Movement calls `Pathfinding.find_path(origin_cell_id, destination_cell_id)` to obtain the optimal route, then animates the unit token along the returned `cell_ids` sequence at the unit type's `movement_speed` (cells/second), adjusted per cell by `traversal_cost_modifier`. A unit crossing a PLAINS cell (`cost = 1.0`) at Infantry speed (1.0 cells/sec) spends 1 second on that cell; the same unit on a FOREST cell (`cost = 2.0`) spends 2 seconds. Movement is continuous — there are no turns, no per-unit movement budgets, and no "spend" to track. Both players issue movement orders simultaneously throughout a `PLAYING` match.

At each cell boundary crossing, Unit Movement emits `unit_cell_entered(unit_id, cell_id)`. When the new cell belongs to a different territory than the prior cell — detected by comparing `GridProvider.get_territory_id(new_cell_id)` against the previous value — Unit Movement additionally emits `unit_territory_entered(unit_id, new_territory_id, previous_territory_id, faction_id)`. This is the signal Territory Claiming (#13), Combat System (#14), and Settlement System (#15) subscribe to for their resolution logic. Unit Movement owns no claiming, combat, or settlement logic; it emits the entry event and the downstream systems respond independently.

Orders are immediately redirectable: a new move order on a unit in motion discards the prior path, computes a fresh `find_path()` from the unit's current position, and begins following the new route without snapping to a cell boundary. Units with `movement_speed = 0.0` (Neutral Garrison) reject all move orders silently — they are stationary by design. Territory borders require no confirmation — units cross freely. The strategic consequence of border crossing is evaluated entirely by downstream systems; Unit Movement is the physical position-change layer only.

Unit Movement also provides a **path preview** on destination hover: before clicking, the proposed route is highlighted cell-by-cell with an estimated traversal time (`Σ traversal_cost_modifier / movement_speed` across the path). This is a read-only query; no order is issued until the player clicks.

## Player Fantasy

*Type: Direct — players actively feel this system on every move order*

In Empire Globe, distance is not abstracted into action points — it is time you feel passing. When you order a unit toward a forest border, you watch it walk there. The seconds are the cost: an Infantry crossing open plains at honest pace, arc-lifting over each cell, deliberate rather than floaty; the same unit slogging through highland terrain at half speed, each cell taking twice as long. You already know, from the path preview's estimated traversal time, what you are committing. You click anyway — the order is alive.

What distinguishes this from a generic click-to-move is what happens to the world while your unit is in transit. Your opponent's pieces are walking too, on their own trajectories across the same geography. A flank that takes twelve seconds to develop is twelve seconds they have to notice, react, redirect. The patient satisfaction of a piece in motion: committing to a trajectory, then watching your other fronts shift around it, reading the enemy's tokens crawling through their terrain, the geography asserting itself between your intent and your unit's arrival. The small thrill of this system is catching an opponent out of position because your forces were *already walking* — the earlier click is paying off in real time, before they had time to read what you were doing.

The arc-lift is this system's one moment of tactile ceremony. The token rises slightly off the board, steps forward, settles. No flourish — the weight of the game piece is in the motion itself. When it crosses a territory boundary and the board's state updates, the move has meant something. The player feels not "I gave a command" but "I moved my forces across the world, and the world accepted them."

*Pillars served*: Pillar 1 (Geography Is Strategy — terrain cost is the price of every order, felt in elapsed time); Pillar 2 (Every Strategic Move Has Weight — the commitment is not the order, which is redirectable, but the territory entry events the order will produce when the unit arrives); Pillar 4 (Legible Complexity — path preview, arc-lift, and territory boundary signals give the player clear legibility of movement state at all times).

## Detailed Design

### Core Rules

**C.1 — Move Order Issuance**
A player issues a move order by selecting a unit and clicking a destination cell. Input System delivers the order to Unit Movement as `(unit_id, destination_cell_id)`. Unit Movement calls `Pathfinding.find_path(current_cell_id, destination_cell_id)`. If a valid path is returned (non-empty array of cell_ids), the unit enters MOVING state. If no path exists, the order is silently dropped and a "no valid path" indicator is shown to the issuing player. The opponent does not see failed orders.

**C.2 — Continuous Movement Advance**
Each `_process(delta)` tick, all MOVING units advance along their path. A unit's position within its current cell segment is tracked by `path_progress: float (0.0–1.0)`. When `path_progress` reaches 1.0, the unit has crossed the cell boundary:
- `unit_cell_entered(unit_id, cell_id)` is emitted for the new cell.
- If the new cell's `territory_id` differs from `last_known_territory_id`, `unit_territory_entered(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` is emitted and `last_known_territory_id` is updated.
- `path_progress` resets to 0.0 and the unit begins the next cell segment.

**C.3 — Cell Traversal Time**
Time to cross a non-border cell = `cell.traversal_cost_modifier / unit.movement_speed` seconds. For a border cell (a cell straddling two territories), the crossing time is derived from `BorderCellLink.crossing_cost / unit.movement_speed`. Unit Movement never computes traversal cost itself — it reads the value from Grid System per cell as the unit enters that cell.

**C.4 — Territory Entry Detection Guard**
`last_known_territory_id` is initialized at `register_unit()` time to the initial cell's territory_id. It is updated only when `unit_territory_entered` is emitted. This guards against double-fire within a single `_process(delta)` frame if floating-point progress causes a cell boundary to be crossed twice in rapid succession.

**C.5 — Immediate Redirect**
A new move order on a MOVING unit discards the current path without waiting for a cell boundary. `find_path()` is called from the unit's current cell (`cell_id` in its `UnitMovementState`). `path_progress` for the abandoned segment is discarded. The unit begins the new path immediately. No snap-to-boundary occurs. This means a unit may visually be partway across a cell when a redirect fires — it will appear to turn back from that position.

**C.6 — Stationary Units**
Units with `movement_speed = 0.0` (currently: Neutral Garrison) reject all move orders silently. No error, no path preview, no animation. This check occurs before any `find_path()` call.

**C.7 — Free Border Crossing**
Units cross territory borders freely — no confirmation modal, no entry cost beyond normal cell traversal time. The strategic consequence of crossing is evaluated entirely by downstream systems (Territory Claiming #13, Combat System #14, Settlement System #15) upon receiving `unit_territory_entered`. Unit Movement has no visibility into or authority over those consequences.

**C.8 — Path Preview (Read-Only)**
Hovering over a destination cell triggers a preview query: `Pathfinding.find_path(current_cell_id, hover_cell_id)`. Unit Movement calculates `estimated_seconds = total_path_cost / movement_speed` (where `total_path_cost = Σ traversal_cost_modifier` across all cells in the path) and returns the path cell sequence and estimated time to the UI layer for rendering. No order is issued. The preview is discarded when the cursor leaves the cell or when the player clicks (at which point the real order is issued). Stationary units (`movement_speed = 0.0`) have no path preview.

**C.9 — Match Lifecycle Integration**
Unit Movement subscribes to Game Session Lifecycle signals:
- On `match_started`: begin accepting move orders (`match_state == PLAYING`).
- On `match_cancelled` or `player_disconnected`: immediately clear all active paths, transition all MOVING units to IDLE, reject all further move orders.
- On `match_ended` (normal end): same as above.
Move orders are only accepted when `GameSessionLifecycle.match_state == PLAYING`.

**C.10 — Unit Registry Handshake**
Game Session Lifecycle calls `register_unit(unit_id, unit_type_id, faction_id, initial_cell_id)` on Unit Movement before any move orders are valid for that unit. Unit Movement stores the unit's `movement_speed` (looked up from Unit Type Data via the registry) in `UnitMovementState` at registration time. When a unit is destroyed (Combat System or other system fires a death event), the owning system calls Unit Movement's `deregister_unit(unit_id)` — Unit Movement removes the `UnitMovementState` entry and silently cancels any in-progress movement.

---

### States and Transitions

Unit Movement maintains one `UnitMovementState` record per registered unit.

**`UnitMovementState` fields:**

| Field | Type | Description |
|-------|------|-------------|
| `unit_id` | String | Unique unit identifier (from Game Session Lifecycle registry) |
| `unit_type_id` | String | Unit type (e.g. `"Infantry"`) — used in signal payloads |
| `movement_speed` | float | Cached at registration from Unit Type Data; 0.0 = stationary |
| `cell_id` | String | Current cell (last fully-entered cell) |
| `path` | Array[String] | Remaining cell_ids to traverse; empty when IDLE |
| `path_progress` | float | 0.0–1.0 interpolation progress across current cell segment |
| `last_known_territory_id` | String | Territory of the last cell that triggered `unit_territory_entered`; guards double-fire |
| `faction_id` | String | Owner faction; included in `unit_territory_entered` payload |
| `state` | Enum | `IDLE` or `MOVING` |

**State Transition Table:**

| From | Event | To | Side Effects |
|------|-------|----|--------------|
| *(none)* | `register_unit()` | IDLE | Create `UnitMovementState`; set `last_known_territory_id` = initial cell's territory_id |
| IDLE | Valid move order | MOVING | Call `find_path()`; populate `path`; `path_progress = 0.0` |
| IDLE | Invalid move order (no path) | IDLE | Show "no valid path" indicator; drop order |
| IDLE | Move order on stationary unit (`speed == 0.0`) | IDLE | Silent drop; no indicator |
| MOVING | Destination reached | IDLE | Clear `path`; emit `unit_cell_entered` for final cell; emit `unit_territory_entered` if territory changed |
| MOVING | Redirect order received | MOVING | Discard current path; call `find_path()` from current `cell_id`; `path_progress = 0.0` |
| MOVING | `deregister_unit()` called | *(removed)* | Remove `UnitMovementState`; cancel path silently |
| IDLE | `deregister_unit()` called | *(removed)* | Remove `UnitMovementState` |
| MOVING | `match_cancelled` / `player_disconnected` / `match_ended` | IDLE | Clear `path`; halt interpolation; reject future orders |
| IDLE | `match_cancelled` / `player_disconnected` / `match_ended` | IDLE | Reject future orders |

---

### Interactions with Other Systems

**Upstream dependencies — what Unit Movement consumes:**

| System | What Unit Movement receives |
|--------|-----------------------------|
| **Pathfinding (#11)** | `find_path(origin_cell_id, dest_cell_id) → Array[String]` — Unit Movement is a pure consumer; all path logic lives in Pathfinding |
| **Grid System (#7)** | `get_traversal_cost(cell_id) → float` (non-border cells); `get_border_link_cost(cell_id) → float` (border cells via `BorderCellLink`); `get_territory_id(cell_id) → String` |
| **Unit Type Data (#3)** | `movement_speed: float` per unit type — read at `register_unit()` time and cached in `UnitMovementState` |
| **Game Session Lifecycle (#1)** | Authoritative unit registry owner; calls `register_unit()` and orchestrates `deregister_unit()`; emits `match_started`, `match_cancelled`, `player_disconnected`, `match_ended`; Unit Movement only accepts orders when `match_state == PLAYING` |
| **Input System (#6)** | Delivers move orders `(unit_id, destination_cell_id)` and hover events `(unit_id, hover_cell_id)` from player input; Unit Movement does not read raw input |

**Downstream — signals emitted by Unit Movement:**

| Signal | Payload | Primary Subscribers |
|--------|---------|---------------------|
| `unit_cell_entered` | `(unit_id, cell_id)` | Territory Entry View (#19) for token position updates |
| `unit_territory_entered` | `(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` | Territory Claiming (#13), Combat System (#14), Settlement System (#15) |

**Ownership boundary:** Unit Movement emits the entry event and advances position. It does not call into Territory Claiming, Combat, or Settlement. The decision to claim, fight, or trigger a settlement event is entirely downstream. Unit Movement has no return value from these systems and does not wait on them.

**Cross-system entity — registry candidate:**
`UnitMovementState` (struct) is read by Territory Entry View (#19) for path overlay rendering and arc-lift animation. If formalized in the entity registry, it should be owned by this system (source GDD: `unit-movement`).

## Formulas

**F1 — Cell Traversal Time**

```
time_for_cell = traversal_cost_modifier / movement_speed
```

| Variable | Type | Source | Range |
|----------|------|--------|-------|
| `traversal_cost_modifier` | float | Grid System (#7), from Map Data (#4) | 0.5–3.0 |
| `movement_speed` | float | UnitMovementState (from Unit Type Data #3) | 0.1–3.0 (non-zero for moving units) |
| **Result** | float (seconds) | — | 0.17–30.0 |

*Precondition: `movement_speed > 0.0`. Stationary units (`movement_speed = 0.0`) never enter traversal calculation.*

Example calculations:
- Infantry (1.0 cells/sec) on PLAINS (cost = 1.0): `1.0 / 1.0 = **1.0 sec**`
- Infantry (1.0 cells/sec) on FOREST (cost = 2.0): `2.0 / 1.0 = **2.0 sec**`
- Cavalry (2.0 cells/sec) on HIGHLANDS (cost = 2.5): `2.5 / 2.0 = **1.25 sec**`
- Scout (1.5 cells/sec) on COASTAL (cost = 1.0): `1.0 / 1.5 = **0.67 sec**`
- Settler (0.7 cells/sec) on FOREST (cost = 2.0): `2.0 / 0.7 = **2.86 sec**`

---

**F2 — Border Cell Traversal Time**

```
time_for_border_cell = BorderCellLink.crossing_cost / movement_speed
```

| Variable | Type | Source | Range |
|----------|------|--------|-------|
| `BorderCellLink.crossing_cost` | float | Grid System (#7) via `get_border_link_cost(cell_id)` | Per registry entry `F1_border_crossing_cost` |
| `movement_speed` | float | UnitMovementState | 0.1–3.0 |
| **Result** | float (seconds) | — | Variable |

Border cells straddle two territories. Their crossing cost is set by `BorderCellLink.crossing_cost` (registered as `F1_border_crossing_cost` in the entity registry, owned by Grid System #10). This value may differ from the standard `traversal_cost_modifier` of either adjacent territory's cells. Unit Movement reads this value from Grid System at traversal time — it does not compute or store it.

---

**F3 — Path Total Traversal Time (Preview)**

```
estimated_seconds = Σ cost_i / movement_speed
```

where `cost_i` for cell `i` in the path =
- `BorderCellLink.crossing_cost` if cell `i` is a border cell
- `cell.traversal_cost_modifier` otherwise

| Variable | Type | Source | Range |
|----------|------|--------|-------|
| `cost_i` | float per cell | Grid System (#7) | 0.5–3.0 per cell |
| `movement_speed` | float | UnitMovementState | 0.1–3.0 |
| **Result** | float (seconds) | — | 0.17–(30.0 × path_length) |

This is the value displayed in the path preview UI before the player clicks. It is computed by Unit Movement on hover, using the same path returned by `find_path()`. It is not authoritative — actual traversal time may differ if the unit is redirected mid-path.

Example: Infantry (1.0 cells/sec), 5-cell path across PLAINS (all cost = 1.0):
`(1.0 + 1.0 + 1.0 + 1.0 + 1.0) / 1.0 = **5.0 sec**`

Example: Infantry (1.0 cells/sec), 4-cell path with 2 FOREST cells (cost = 2.0) and 2 PLAINS (cost = 1.0):
`(2.0 + 2.0 + 1.0 + 1.0) / 1.0 = **6.0 sec**`

---

**F4 — Unit Token World Position**

```
position = lerp(cell_center[cell_id], cell_center[next_cell_id], path_progress)
```

| Variable | Type | Source | Range |
|----------|------|--------|-------|
| `cell_center[cell_id]` | Vector3 | Grid System (#7) | World-space cell centroid |
| `next_cell_id` | String | `UnitMovementState.path[0]` | Next cell in path |
| `path_progress` | float | `UnitMovementState.path_progress` | 0.0–1.0 |
| **Result** | Vector3 | — | World-space unit position |

Linear interpolation between cell centers. The Y component is further modified by F5 to produce the arc-lift. This formula drives the unit token's rendered position each frame.

---

**F5 — Arc-Lift Y Offset (Visual)**

```
y_offset = arc_height × sin(π × path_progress)
```

| Variable | Type | Source | Range |
|----------|------|--------|-------|
| `arc_height` | float | TK-4 (tuning knob) | 0.05–0.5 world units |
| `path_progress` | float | `UnitMovementState.path_progress` | 0.0–1.0 |
| **Result** | float | — | 0.0–arc_height |

Applied as: `final_position.y += y_offset`

| path_progress | sin(π × path_progress) | y_offset |
|---------------|----------------------|---------|
| 0.0 (cell entry) | 0.0 | 0.0 |
| 0.25 | 0.707 | 0.707 × arc_height |
| 0.5 (midpoint) | 1.0 | arc_height |
| 0.75 | 0.707 | 0.707 × arc_height |
| 1.0 (cell exit) | 0.0 | 0.0 |

The result is a smooth parabolic arc that peaks at the cell midpoint and returns to the board surface at each boundary crossing — the tactile ceremony described in the Player Fantasy. Default `arc_height` = 0.15 world units.

## Edge Cases

**E-1 — Unit destroyed mid-movement**
If a unit is destroyed while MOVING (death event triggers `deregister_unit()`), its `UnitMovementState` is immediately removed. The unit token disappears at its interpolated position. No `unit_territory_entered` signal fires for the cell being crossed at the moment of destruction. Downstream systems that destroy units (Combat System #14) are responsible for emitting their own death signals — Unit Movement does not.

**E-2 — Move order to current cell**
If the destination cell equals the unit's current `cell_id`, Unit Movement silently drops the order before calling `find_path()`. No indicator, no path computation. Rationale: a zero-distance order produces no strategic value and could trigger spurious `unit_territory_entered` signals if mishandled.

**E-3 — Move order to unreachable cell**
`find_path()` returns an empty array (no valid path). Unit Movement shows a "no valid path" indicator to the issuing player and drops the order. If the unit was MOVING (redirect attempt to an unreachable cell), it continues on its current path uninterrupted.

**E-4 — `match_cancelled` or `player_disconnected` fires mid-cell**
`path_progress` is between 0.0 and 1.0. Unit Movement transitions all MOVING units to IDLE. Tokens remain frozen at their interpolated positions. No `unit_territory_entered` fires for incomplete crossings. Move orders are rejected until the match resumes or ends.

**E-5 — Floating-point overshoot of `path_progress`**
Due to delta-time accumulation, `path_progress` may exceed 1.0 in a single `_process(delta)` tick. Unit Movement clamps to 1.0, processes the boundary crossing (emitting `unit_cell_entered` and `unit_territory_entered` if applicable), then advances the excess time into the next cell segment. No cells are skipped.

**E-6 — Multi-cell advance in one tick (fast unit, low framerate)**
A unit with high `movement_speed` on a low-cost cell may advance past multiple cell boundaries in a single tick. Unit Movement iterates through all crossed boundaries in order, emitting `unit_cell_entered` and `unit_territory_entered` for each. Signals are emitted in path sequence — no cell is skipped.

**E-7 — Path preview while unit is MOVING**
Hovering over a destination for a MOVING unit shows the preview computed from the unit's current `cell_id` (the last fully-entered cell), not the interpolated midpoint. The visual result is that the preview path may appear to originate "behind" the token's on-screen position. This is correct — `cell_id` is the movement system's canonical position; visual position is the interpolated render state.

**E-8 — Two units redirected to each other's current cells simultaneously**
Two units may be redirected in the same frame such that each will enter the other's starting cell. Unit Movement processes both paths independently; both `unit_territory_entered` events fire normally. Combat System (#14) evaluates the resulting presence. Unit Movement does not detect, prevent, or resolve "swaps."

**E-9 — `get_territory_id()` returns empty string for a cell**
If Grid System returns `""` for a cell's territory_id (unassigned or invalid map data), `last_known_territory_id` is not updated and `unit_territory_entered` is not emitted. A warning is logged. This should not occur in valid authored map data; treat as a data integrity issue, not a recoverable runtime case.

**E-10 — `register_unit()` called for an already-registered unit**
No-op with a warning logged. The existing `UnitMovementState` is not reset or overwritten. A unit in motion continues unaffected.

**E-11 — `deregister_unit()` called for an unknown unit**
No-op with a warning logged.

**E-12 — Path preview or move order outside PLAYING state**
If `match_state != PLAYING` (i.e., PRE_MATCH, CONNECTING, or MATCH_OVER), both move orders and path preview queries are rejected silently. No `find_path()` call is made. No indicator is shown.

**E-13 — Multiple units of the same faction in the same cell**
Unit Movement does not prevent co-location. Multiple units may share a cell simultaneously. The movement layer is agnostic to stacking. Capacity limits or presence rules, if any, are owned by Territory Claiming (#13) or Combat (#14).

**E-14 — Unit reaches destination in the same frame as a redirect order**
If a unit reaches its final cell and a redirect order arrives in the same `_process` tick, the destination-reached transition takes precedence (IDLE), and the redirect is then immediately processed as a new IDLE → MOVING order. The final cell's signals fire before the redirect begins.

## Dependencies

### Upstream (Unit Movement depends on these)

| System | What This System Needs | Interface |
|--------|----------------------|-----------|
| **Pathfinding (#11)** | Path from origin to destination | `find_path(origin_cell_id: String, dest_cell_id: String) → Array[String]` |
| **Grid System (#7)** | Cell traversal costs, border crossing costs, territory IDs, cell world positions | `get_traversal_cost(cell_id)`, `get_border_link_cost(cell_id)`, `get_territory_id(cell_id)`, `cell_center(cell_id)` |
| **Unit Type Data (#3)** | `movement_speed: float` per unit type | Read at `register_unit()` time; cached in `UnitMovementState` |
| **Game Session Lifecycle (#1)** | Unit registry handshake; match state; lifecycle signals | `register_unit(unit_id, unit_type_id, faction_id, initial_cell_id)` called by Lifecycle; `deregister_unit(unit_id)` called by consumers; `match_state` readable; signals `match_started`, `match_cancelled`, `player_disconnected`, `match_ended` |
| **Input System (#6)** | Move orders and path preview hover events from the player | Calls Unit Movement's order API: `issue_move_order(unit_id, dest_cell_id)` and `request_path_preview(unit_id, hover_cell_id)` |
| **Map Data (#4)** | Terrain types and `traversal_cost_modifier` values (indirect) | Unit Movement does not read Map Data directly — Grid System serves as the data access layer |

### Downstream (these systems depend on Unit Movement)

| System | What It Needs | Signal / Interface Used |
|--------|--------------|------------------------|
| **Territory Claiming (#13)** | Notification when a unit enters a new territory | `unit_territory_entered(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` |
| **Combat System (#14)** | Same — to evaluate hostile unit entry | `unit_territory_entered` (same signal) |
| **Settlement System (#15)** | Same — to evaluate settlement-proximity triggers | `unit_territory_entered` (same signal) |
| **Territory Entry View (#19)** | Per-frame unit token world position; path overlay data; arc-lift state | `unit_cell_entered(unit_id, cell_id)` for position snapshots; reads `UnitMovementState` (cell_id, path, path_progress) for rendering |
| **Multiplayer Networking (#26)** | Synchronized movement state across clients | Authoritative movement position and path must be replicated; exact replication strategy TBD in #26 GDD — Unit Movement assumes a server-authoritative model |

### Dependency Notes

- Unit Movement owns **no claiming, combat, or settlement logic.** It emits signals; downstream systems respond. This is an explicit ownership boundary that must not be violated.
- The `UnitMovementState` struct is a candidate for the entity registry (read by Territory Entry View). If formalized, it is owned by this system.
- #26 Multiplayer Networking is an upstream constraint at runtime (`match_state` must be `PLAYING`), but its GDD is not yet written. The movement model assumes server authority — how `UnitMovementState` is synchronized is deferred to #26 design.

## Tuning Knobs

**TK-1 — Global movement speed scale factor**
`movement_speed_scale: float` — A multiplier applied to all unit `movement_speed` values before traversal time is calculated. Default: **1.0**. Safe range: 0.5–2.0.

`effective_speed = unit.movement_speed × movement_speed_scale`

*Gameplay effect*: Scales overall match tempo. Values < 1.0 slow all units (longer crossing times, more deliberate pacing); values > 1.0 accelerate all units (faster territory control, snappier feel). This is the primary lever for adjusting match length without editing per-unit data. Unit Type Data (#3) should not be modified for pace tuning — use this knob instead.

*Playtest trigger*: If first-time players consistently report feeling like units are "too slow" or "too fast," adjust this knob before touching individual unit speeds.

---

**TK-2 — Arc-lift height**
`arc_height: float` — Peak vertical displacement at the midpoint of each cell-to-cell movement (F5). Default: **0.15 world units**. Safe range: 0.05–0.5.

*Gameplay effect*: Controls the tactile "step" feel of unit token movement. Too low (< 0.05): movement feels flat and slide-y, losing the ceremony of each cell crossing. Too high (> 0.3): units appear to "hop" rather than march — reads as floaty or unrealistic. The default is calibrated to feel weighty and deliberate without being exaggerated.

*Playtest trigger*: If first-time players don't notice units moving in distinct steps (feel confused about cell-by-cell movement), increase slightly. If units feel too bouncy, decrease.

---

**TK-3 — Path preview hover debounce**
`path_preview_debounce_seconds: float` — Minimum time (in seconds) the cursor must remain over a hover cell before the path preview query fires. Default: **0.05 sec**. Safe range: 0.0–0.3.

*Gameplay effect*: Prevents path preview flicker when the player moves the cursor quickly across multiple cells. A small debounce (0.05 sec) is imperceptible to deliberate hovering but eliminates rapid-sweep preview spam. Values > 0.15 sec may make the preview feel sluggish to respond.

*Playtest trigger*: If players report the path preview as "laggy" or if rapid cursor movement causes visual noise, adjust this value.

---

*Note: Per-unit `movement_speed` values (Infantry = 1.0, Cavalry = 2.0, etc.) are defined in Unit Type Data (#3) and are the primary unit-level tuning surface. The knobs above are Unit Movement's own configuration layer, distinct from unit-type data.*

## Visual/Audio Requirements

### Visual

**V-1 — Unit token arc-lift**
Token position is driven by F4 (linear lerp between cell centers) + F5 (arc-lift Y offset). The token rises smoothly to a peak at cell midpoint and returns to board level at each boundary. No keyframe animation is needed for the arc — the math computes it per frame. The visual effect reads as a deliberate, measured step: weighty, not floaty. No exaggerated bounce or trail at cell edges.

**V-2 — Path preview highlight**
When hovering a destination, all cells in the proposed path are highlighted cell-by-cell. Highlight style must be visually distinct from territory ownership coloring. Proposed: a semi-transparent pulsing overlay in the issuing faction's secondary color (or a neutral off-white). Estimated traversal time (F3 result, rounded to 0.1 sec) is displayed near the destination cell or as a cursor-adjacent label.

**V-3 — "No valid path" indicator**
A brief visual cue when a move order is silently dropped (E-3). Proposed: a 0.3–0.5 sec red flash on the destination cell, or a small "X" icon near the cursor. Must be legible without being alarming — this is a soft rejection, not an error. Exact art form TBD by Art Director; function must be present at MVP.

**V-4 — Token at rest**
When IDLE, the token sits flat on the cell center at ground level (y_offset = 0). No idle animation required for MVP. Future tiers may add a subtle idle bob or breathing animation.

**V-5 — Territory border crossing**
No special crossing VFX owned by Unit Movement — the token simply continues its path through the border cell at the same arc-lift rhythm. Territory State System and Settlement System own any ink-spread or border-flash effects triggered by `unit_territory_entered`. Unit Movement's visual responsibility ends at token position.

**V-6 — Multiple units in same cell**
When two or more unit tokens share a cell, they are offset slightly to avoid z-fighting (small lateral spread from cell center). The exact offset and stacking pattern is owned by Territory Entry View (#19). Unit Movement provides `cell_id` and `path_progress` for each unit — the view layer handles visual de-collision.

### Audio

**A-1 — Step sound (per `unit_cell_entered`)**
One audio event fires per cell crossing. The sound: a discrete, satisfying game piece "step" — a light wooden knock or stone-on-board contact. Conveys weight and physicality without volume. The step sound should feel like placing a chess piece.
- Infantry: heavier footfall — slightly lower frequency, more resonant
- Cavalry: hoofbeat — brisk, two-part (1-2 cadence)
- Scout: light step — quieter, shorter decay
- Settler: shuffling — warm, unhurried
- Artillery: heavy roll — lower, with a brief rumble

*Exact audio assets TBD by Audio Director. This system fires `unit_cell_entered` — Audio Director decides which variant plays per unit type.*

**A-2 — Territory entry sound (per `unit_territory_entered`)**
A distinct secondary audio event on territory crossing. The tone: a subtle ambient swell or soft harmonic shift, lower than the step sound, signaling that the game state has meaningfully changed. Should be noticeable but not startling — crossing a border is strategic, not dramatic. Does not play simultaneously with combat resolution sounds (those are owned by Combat System #14).

**A-3 — Move order confirmation**
A brief, crisp confirmation sound when a valid move order is issued (before the unit begins moving). The sound acknowledges the player's intent. Quiet — supportive of click feedback, not commanding. Should not be identical to step sounds.

**A-4 — No-valid-path feedback (audio)**
A short, neutral audio cue (not an error beep — something closer to a soft "dismissed" tone) accompanying V-3 when a move order is dropped due to no valid path.

**A-5 — Path preview audio**
Optional soft cue as the path preview appears (on first hover trigger, not on every cursor movement). If present, it should be nearly subliminal — barely audible. May be omitted at MVP if it causes noise during rapid cursor movement.

## UI Requirements

**UI-1 — Unit selection and move targeting**
When a unit is selected (owned by Input System #6 / Territory Entry View #19), clicking any valid cell issues a move order to Unit Movement. Right-click (or tap-release on mobile) cancels selection without issuing an order. Unit Movement does not own the selection state — it only consumes the `(unit_id, destination_cell_id)` order that Input System delivers.

**UI-2 — Path preview rendering**
Territory Entry View (#19) renders the path preview based on data provided by Unit Movement. Unit Movement exposes per-hover:
- `preview_path: Array[String]` — ordered cell_ids to highlight
- `estimated_seconds: float` — F3 result, to display as traversal time

Display format for estimated time: **`~{N}s`** (rounded to nearest 0.1 sec; no decimals shown if whole number, e.g. `~5s` not `~5.0s`). Displayed adjacent to the destination cell or in a cursor-proximate tooltip. Must remain visible if the cursor is stationary on the destination cell.

**UI-3 — "No valid path" indicator**
Unit Movement triggers a brief visual rejection cue (V-3) when a move order is dropped due to no valid path. The UI layer owns the rendering (red flash or X icon per Art Director's spec). Unit Movement signals the rejection — the exact presentation is not owned by this system.

**UI-4 — MOVING state indicator**
While a unit is MOVING, Territory Entry View (#19) displays a subtle motion indicator on the token (e.g., a direction arrow or animated border). This is derived from `UnitMovementState.state == MOVING`. Unit Movement does not render this — it exposes the state; the view reads it.

**UI-5 — Path-in-progress overlay**
While a unit is MOVING, the remaining path (`UnitMovementState.path`) may optionally be shown as a projected route on the board, allowing the player to see where their unit is headed and anticipate arrival. This overlay uses the same highlight style as the path preview (V-2) but is distinct from it (active path vs. proposed path). Activation of the in-motion overlay is a player preference (toggle or always-on); TBD in UI Shell (#21) design.

**UI-6 — Stationary unit feedback**
If a player attempts to issue a move order to a unit with `movement_speed = 0.0`, Unit Movement silently drops it (C.6). No visual indicator is required from Unit Movement. However, the selection cursor should ideally communicate "this unit cannot be ordered to move" via Territory Entry View before the player clicks. Unit Movement's contract: the dropped order. UI layer responsibility: communicating non-moveability through selection state — TBD in Territory Entry View (#19).

**UI-7 — Touch/mobile equivalents (deferred to Tier 3)**
On mobile (touch input):
- Tap unit to select → tap destination to issue move order (equivalent to click-to-select, click-to-move)
- Tap-and-hold destination to preview path (equivalent to hover)
- Double-tap to cancel pending order or deselect

Full touch input specification is deferred until mobile tier begins. Unit Movement's API is input-agnostic — Input System handles the translation from touch events to `issue_move_order()` calls.

## Acceptance Criteria

### AC-ORD — Order Issuance

**AC-ORD-01**: Given a selected unit at cell A, when the player clicks a reachable cell B, then the unit enters MOVING state and begins traversing the path to B within the next `_process` tick.

**AC-ORD-02**: Given a selected unit at cell A, when the player clicks a cell unreachable by any path, then the unit's state does not change, a "no valid path" cue is shown, and `find_path()` is not called again until the next distinct order.

**AC-ORD-03**: Given a selected unit at cell A, when the player clicks cell A (the unit's current cell), then no move order is issued and no `find_path()` call is made.

**AC-ORD-04**: Given a unit with `movement_speed = 0.0`, when any move order is issued, then the order is silently dropped, no state change occurs, and no indicator is shown.

**AC-ORD-05**: Move orders are only accepted when `GameSessionLifecycle.match_state == PLAYING`. Orders issued in any other state are silently dropped.

---

### AC-MOV — Traversal Timing

**AC-MOV-01**: Given an Infantry unit (`movement_speed = 1.0`) traversing a PLAINS cell (`traversal_cost_modifier = 1.0`), the unit reaches the next cell boundary in **1.0 ± 0.1 seconds** (tolerance accounts for frame timing).

**AC-MOV-02**: Given an Infantry unit (`movement_speed = 1.0`) traversing a FOREST cell (`traversal_cost_modifier = 2.0`), the unit reaches the next cell boundary in **2.0 ± 0.1 seconds**.

**AC-MOV-03**: Given a border cell, the unit's traversal time uses `BorderCellLink.crossing_cost / movement_speed`, NOT `cell.traversal_cost_modifier / movement_speed`. These must produce different results for at least one border cell in the test map to verify the distinction.

**AC-MOV-04**: Given a Cavalry unit (`movement_speed = 2.0`) traversing a PLAINS cell (`traversal_cost_modifier = 1.0`), the unit reaches the next cell boundary in **0.5 ± 0.1 seconds**.

**AC-MOV-05**: `TK-1` global `movement_speed_scale = 2.0` halves all traversal times proportionally across all unit types simultaneously.

---

### AC-SIG — Signal Integrity

**AC-SIG-01**: `unit_cell_entered(unit_id, cell_id)` fires exactly once for each cell the unit fully enters (including the final destination cell).

**AC-SIG-02**: `unit_territory_entered` fires when and only when the unit enters a cell whose `territory_id` differs from `last_known_territory_id`. It must NOT fire for same-territory cell crossings.

**AC-SIG-03**: `unit_territory_entered` does not fire twice for the same territory boundary in a single `_process(delta)` frame, even if floating-point progress causes the boundary to be crossed twice in sequence.

**AC-SIG-04**: The `unit_territory_entered` payload `(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` contains correct values. `previous_territory_id` matches the territory_id of the cell the unit was in before crossing. `unit_type_id` matches the type registered at `register_unit()` time.

**AC-SIG-05**: No `unit_cell_entered` or `unit_territory_entered` signals fire when a stationary unit receives and drops a move order.

**AC-SIG-06**: No `unit_territory_entered` fires for a cell crossing that occurs at the moment of `deregister_unit()` (E-1).

---

### AC-RED — Immediate Redirect

**AC-RED-01**: Given a MOVING unit, when a new valid move order is issued, the unit abandons its current path and begins the new path from its current `cell_id` without waiting for the next cell boundary.

**AC-RED-02**: After a redirect, the unit does not snap to a cell boundary — `path_progress` resets to 0.0 from current `cell_id`, which may not align with the token's visual position.

**AC-RED-03**: Given a MOVING unit, when a redirect order is issued to an unreachable destination, the unit continues its current path uninterrupted.

---

### AC-PRV — Path Preview

**AC-PRV-01**: Hovering over a reachable destination cell shows a highlighted path matching the path `find_path()` would return for that origin-destination pair.

**AC-PRV-02**: The estimated traversal time displayed equals `Σ cost_i / movement_speed` (F3) for the preview path, within ±0.1 sec.

**AC-PRV-03**: No move order is issued until the player clicks. Hovering is purely read-only.

**AC-PRV-04**: No path preview is shown for stationary units (`movement_speed = 0.0`).

**AC-PRV-05**: No path preview is shown when `match_state != PLAYING`.

---

### AC-LIFE — Match Lifecycle

**AC-LIFE-01**: On `match_cancelled` or `player_disconnected`, all MOVING units transition to IDLE and all paths are cleared within one `_process(delta)` tick. No `unit_territory_entered` fires for incomplete crossings at that moment.

**AC-LIFE-02**: After `match_cancelled`, no further move orders are accepted even if the player attempts to issue them.

**AC-LIFE-03**: `register_unit()` called before `match_state == PLAYING` (i.e., during CONNECTING) creates a valid `UnitMovementState` with `state = IDLE`, ready to receive orders once PLAYING begins.

---

### AC-EDGE — Edge Cases

**AC-EDGE-01**: Given a MOVING unit destroyed mid-traversal (`deregister_unit()` called while `path_progress` is between 0.0 and 1.0), its `UnitMovementState` is removed and no signals fire for the in-progress cell.

**AC-EDGE-02**: Given a unit whose `path_progress` overshoots 1.0 in a single tick, no cell is skipped — the boundary crossing is processed and the remainder of the tick is applied to the next cell.

**AC-EDGE-03**: Given a fast unit (`movement_speed = 3.0`) on a low-cost cell (`traversal_cost = 0.5`) with an artificially large `delta` (e.g., 500ms), all crossed boundaries emit `unit_cell_entered` in order — none are skipped.

## Open Questions

**OQ-1 — Multiplayer replication strategy (deferred to #26)**
Unit Movement assumes a server-authoritative model but does not specify how `UnitMovementState` is synchronized across clients. Two candidate approaches exist: (a) replicate the full path + timestamp and let clients simulate locally (low bandwidth, but clients can drift); (b) replicate per-tick position updates (high fidelity, higher bandwidth). The answer depends on #26 Multiplayer Networking's latency targets and bandwidth budget. This GDD must be reviewed against #26's design when #26 is authored.

**OQ-2 — Redirect visual transition at arc midpoint**
When a unit is mid-arc (path_progress ≈ 0.5, token at peak Y offset) and receives a redirect, the current spec resets `path_progress = 0.0` immediately — the token snaps back to ground level abruptly. A smoother approach would add a brief easing arc from the current Y position back to ground before starting the new path. This has no gameplay consequence but affects feel quality. Evaluate during visual polish; keep current spec for MVP.

**OQ-3 — "No valid path" indicator server-client ownership (deferred to #26)**
In a multiplayer context, does the server determine path validity and send the rejection to the client, or does the client run a local `find_path()` speculatively and show the indicator before server confirmation? The current spec shows the indicator on order-drop — this may create a visible delay if the server is authoritative. Resolve during #26 Multiplayer design.

**OQ-4 — Multiple rapid clicks (same-frame redirects)**
If the Input System delivers two click events in a single `_process` tick (e.g., due to event queue), Unit Movement will process both in order and the second redirect wins. Is this the correct behavior? Should Input System debounce clicks before delivering to Unit Movement? Currently assumed to be Input System's responsibility; document the expectation explicitly when Input System (#6) is revisited.

**OQ-5 — Unit stacking capacity**
Unit Movement does not prevent multiple units from occupying the same cell simultaneously (E-13). There is no specified limit. If Territory Claiming or Combat intend to enforce a max-units-per-cell rule, that constraint must be surfaced in their GDDs and coordinated with Unit Movement's `register_unit()` flow. Currently unresolved.

**OQ-6 — `UnitMovementState` entity registry formalization**
`UnitMovementState` is referenced by Territory Entry View (#19) for rendering. It should be added to `design/registry/entities.yaml` (owned by unit-movement) before #19 is designed, to ensure the struct interface is locked and cross-system consistent. Flag for pre-#19 authoring work.

**OQ-7 — Unit token frozen at interpolated position on match halt**
On `match_cancelled`, units freeze at their interpolated position (potentially mid-cell). Is this the intended UX, or should units animate back to their current `cell_id` center before freezing? Current spec: freeze in place. Revisit during UI Shell (#21) or visual polish pass.
