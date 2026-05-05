# Pathfinding

> **Status**: Complete — CD-GDD-ALIGN REVISED 2026-05-02 (2 fixes: C1 Player Fantasy reframed as enablement; C2 P2 earned in Overview with global-optimality/fairness sentence)
> **Author**: User + Agents (systems-designer, ai-programmer, godot-specialist, creative-director, qa-lead)
> **Last Updated**: 2026-05-02
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 2 (Every Strategic Move Has Weight), Pillar 4 (Legible Complexity)

## Overview

The Pathfinding system is a cost-weighted route computation service. Given an origin cell, a destination cell, and the territory context, it returns an ordered sequence of cell IDs forming the lowest-cost path between them, along with the path's total traversal cost. It operates exclusively through the `GridProvider` abstract interface — reading `get_adjacent_cells()` for connectivity, `get_traversal_cost()` for intra-territory cell costs, and `get_border_cells()` for pre-computed cross-territory `BorderCellLink` records. Pathfinding owns no game state and maintains no persistent data structures between calls: it is a pure function applied to the immutable cell graph the Grid System generates at match start.

Cross-territory pathing is Pathfinding's primary design challenge. A unit routing from Iberia to Anatolia must traverse two territory graphs, connected at their shared boundary via `BorderCellLink` records. Pathfinding stitches these graphs at query time: intra-territory adjacency links are weighted by `GridCell.traversal_cost`; cross-territory links are weighted by `BorderCellLink.crossing_cost` (the pre-computed F1 formula product). The result is a unified weighted graph across which a single A\* search finds the globally optimal path, regardless of how many territory boundaries it crosses.

Pathfinding explicitly does NOT enforce movement budget limits, adjudicate unit occupancy, or produce any visual output. Movement budget enforcement — whether a unit has enough remaining movement points to execute a computed path — is Unit Movement (#12)'s responsibility. Occupancy (whether a cell is blocked by another unit) is a concern for a future Unit State system; Pathfinding treats all passable cells as traversable. Route visualization (the reachable-cell highlight and path preview) is Territory Entry View (#19)'s rendering responsibility. Pathfinding's contract is precisely: given a graph and two cell IDs, find the cheapest route.

By returning the globally cheapest path — not a greedy approximation — Pathfinding ensures the player's committed move reflects the true terrain cost. Without this guarantee, Pillar 2's irreversibility would punish players for the system's computational shortcuts rather than their own strategic choices.

## Player Fantasy

Pathfinding is invisible to the player — but its correctness is what makes geography feel real. Without an honest cost-weighted route, a coastal march and a mountain crossing feel identical, and Pillar 1 collapses into decoration. Pathfinding's specific contribution is returning the *globally cheapest* route, so every path the player sees is the path they'd compute themselves if they had perfect information: trustworthy, not approximate.

The experience this system enables — delivered through the full chain Grid System (#10) → Pathfinding (#11) → Unit Movement (#12) → Territory Entry View (#19):

The Carved Empire is a continent of jagged mountain spines, sun-bleached deserts, and long coastal roads — and the player feels every inch of it when they move. Before committing a unit, they trace its journey across the relief map and see the true cost of the terrain ahead: a coastal march that hugs Iberia's edge, or a punishing climb through the Pyrenees that drains movement points before the fight even begins. Geography becomes a visible negotiation rather than a hidden tax — the carved land itself proposes the route, and the player accepts, refuses, or pays the toll. Mountain passes feel like mountain passes; coastlines feel like invitations. The map doesn't just hold the game — it argues with the player about where armies can reasonably go.

## Detailed Design

### Core Rules

**CR-1.** Pathfinding exposes a single query function:
```
find_path(origin: int, destination: int, providers: Array[GridProvider]) → PathResult
```
`providers` is the full ordered array of all active GridProvider instances for the current match (5 at MVP). The function is pure and stateless — no data persists between calls.

**CR-2.** At query start, Pathfinding builds two in-memory maps from `providers`, both discarded at query end:
- `cell_owner: Dictionary[int, GridProvider]` — maps every passable cell_id to its provider (built via `get_all_cells()` on each provider)
- `border_link_map: Dictionary[int, Array[BorderCellLink]]` — maps each border cell's `local_cell_id` to its outbound BorderCellLink records (built by calling `get_border_cells(p_other.get_territory_id())` for all provider pairs; O(1) lookup during search)

**CR-3. Global cell_id uniqueness contract.** Cell_ids are globally unique within a match — no two territories share a cell_id. The `SimplifiedGridProvider` assigns IDs from a match-scoped counter starting at 0, incremented in territory generation order. This is an addendum to Grid System GDD C.2 (see Grid System GDD v2 note). Cross-territory `PathResult.cell_ids` is therefore unambiguous as a plain `Array[int]`.

**CR-4. Intra-territory edges.** For each cell popped from the open set, `cell_owner[cell_id].get_adjacent_cells(cell_id)` returns its passable intra-territory neighbors. Edge weight to enter neighbor `n` = `cell_owner[n].get_traversal_cost(n)`. Traversal cost is charged for *entering* a cell — never for leaving. The origin cell is never charged traversal cost.

**CR-5. Cross-territory edges.** For each cell popped from the open set, `border_link_map.get(cell_id, [])` returns its outbound BorderCellLink records. Edge weight to cross a border via link `L` = `L.crossing_cost` (pre-computed F1). `crossing_cost` is never recomputed at traversal time. ⚠️ `crossing_cost` is the *complete* cost for that border-crossing step — do not additionally charge `get_traversal_cost(L.remote_cell_id)`. Doing so double-counts: F1 already incorporates `remote_cell.traversal_cost`.

**CR-6. Heuristic.** `h(n) = distance(cell_owner[n].get_cell(n).center_position, cell_owner[destination].get_cell(destination).center_position) / CELL_SIZE`. Admissible: minimum traversal cost is 1.0 per cell and CELL_SIZE (64.0) is the minimum center-to-center distance between adjacent cells. Consistent: satisfies the triangle inequality, so no closed-node re-opening is required.

**CR-7. Same-cell shortcut.** If `origin == destination`, return `PathResult { cell_ids: [origin], total_cost: 0.0 }` immediately — no GridProvider methods are called.

**CR-8. Path result composition.** `PathResult.cell_ids` is an ordered `Array[int]` with `cell_ids[0] == origin` and `cell_ids[-1] == destination`, covering every step in traversal order. `PathResult.total_cost` is the sum of all edge weights from origin to destination. The origin cell's traversal cost is excluded from `total_cost`.

**CR-9. Unreachable destination.** When A* exhausts the open set without reaching the destination, return `PathResult { cell_ids: [], total_cost: INF }`. An empty `get_adjacent_cells()` result and an absent `border_link_map` entry are treated as non-traversable — not as errors.

**CR-10. Border cell traversal continuity.** A `remote_cell_id` from a BorderCellLink is a valid A* node. After crossing into it, its intra-territory neighbors are discovered normally via `cell_owner[remote_cell_id].get_adjacent_cells(remote_cell_id)`.

**CR-11. Read isolation.** Pathfinding calls only read-only GridProvider methods. No GridProvider data is mutated during or after a query.

**CR-12. Determinism.** Given identical GridProvider state, `find_path` returns identical PathResult values across all calls and sessions. Equal-cost path tie-breaking resolves by ascending cell_id — the same optimal path is always chosen when multiple optimal paths exist.

---

**Invariants**

| ID | Statement |
|---|---|
| **I-1 Optimality** | When `cell_ids` is non-empty, `total_cost` is the minimum achievable cost for any path from origin to destination through the current graph |
| **I-2 No cycles** | `cell_ids` contains no repeated cell_id — each cell enters the closed set at most once |
| **I-3 Cost decomposition** | `total_cost` = Σ `get_traversal_cost(c)` for each intra-territory step + Σ `BorderCellLink.crossing_cost` for each border step. No cell's cost is counted twice. |
| **I-4 Structural** | When `cell_ids` is non-empty: `cell_ids[0] == origin`, `cell_ids[-1] == destination` |
| **I-5 Read isolation** | GridProvider observable state is identical before and after any `find_path` call |
| **I-6 Determinism** | Identical GridProvider data → identical PathResult across calls and sessions |

---

### States and Transitions

Pathfinding is a stateless query service — no persistent state machine, no instance-level data between calls.

| Phase | Duration | Description |
|---|---|---|
| **Idle** | Between calls | No allocations. Instance reusable indefinitely. |
| **Active** | During `find_path()` | Open set, closed set, g_score, came_from, cell_owner, and border_link_map are allocated, used, and garbage-collected within the call. |

Invalid inputs (unknown cell_id, ungenerated provider) emit `push_error` and return `PathResult { cell_ids: [], total_cost: INF }` — no exceptions thrown.

---

### Interactions with Other Systems

| System | Relationship | Data Flow | GridProvider Methods Called |
|---|---|---|---|
| **Grid System (#10)** | Upstream data source | Reads all cell and border data at query time via GridProvider | `get_all_cells()`, `get_adjacent_cells()`, `get_traversal_cost()`, `get_border_cells()`, `get_cell()`, `get_territory_id()`, `is_generated()` |
| **Unit Movement (#12)** | Primary consumer (downstream) | Calls `find_path()`, receives PathResult; enforces movement budget; drives unit animation and commitment. Range flooding (reachable-cell highlight) uses GridProvider's `get_cells_within_range()` — not Pathfinding. | — (caller) |
| **Territory Entry View (#19)** | Secondary consumer (rendering) | Receives PathResult *from Unit Movement* to render path preview. Never calls Pathfinding directly. | — |
| **Game Session Lifecycle (#1)** | Match context provider | Supplies the `providers` array at match start. Pathfinding holds no reference to session state — `providers` is passed per-query. | — |

## Formulas

Pathfinding owns two formulas: the A\* heuristic and the priority score. All movement cost arithmetic (F1: border crossing cost, biome traversal cost table) is owned by Grid System (#10) — Pathfinding reads pre-computed values, never re-derives them.

**F-PATH-1 — A\* Heuristic (h)**
```
h(n) = distance(cell_n.center_position, cell_destination.center_position) / CELL_SIZE
```
| Variable | Type | Range | Description |
|---|---|---|---|
| `cell_n.center_position` | Vector2 | Within map bounds | World-space center of node n |
| `cell_destination.center_position` | Vector2 | Within map bounds | World-space center of destination cell |
| `CELL_SIZE` | float | 64.0 (constant) | World units per cell edge |
| **h(n)** | float | [0.0, ∞) | Estimated remaining cost from n to destination |

*Admissibility:* Euclidean distance / CELL_SIZE ≤ true minimum path cost because (1) adjacent cell centers are exactly CELL_SIZE apart, (2) minimum traversal cost per step is 1.0, therefore (distance / CELL_SIZE) ≤ true step count × 1.0 ≤ true cost. Consistent (satisfies triangle inequality) — no closed-node re-expansion required.

*Example:* Two cells 192.0 world units apart: `h = 192.0 / 64.0 = 3.0`. If the actual path through forest (1.5 cost) and mountain (3.0 cost) costs 4.5, h = 3.0 ≤ 4.5 ✓.

**F-PATH-2 — Accumulated Path Cost (g)**
```
g(n) = Σ edge_weight(step_i) for i in [origin → n]
```
Where:
- `edge_weight(step_i)` = `get_traversal_cost(to_cell_id)` for intra-territory steps
- `edge_weight(step_i)` = `BorderCellLink.crossing_cost` for cross-territory steps (F1, pre-computed by Grid System)

Origin cell contributes 0.0 to g (cost is charged on entry, not departure).

**F-PATH-3 — A\* Priority Score (f)**
```
f(n) = g(n) + h(n)
```
Nodes are expanded in ascending f order. Equal f scores are broken by ascending cell_id (determinism guarantee, I-6).

## Edge Cases

**E-PATH-01 — Same-Cell Query**
*Condition:* `origin == destination`.
*Behavior:* Return `PathResult { cell_ids: [origin], total_cost: 0.0 }` immediately. No GridProvider methods are called. This is not an error.
*Implication:* Unit Movement (#12) receives a single-cell path; no movement is committed.

**E-PATH-02 — Unknown Origin or Destination Cell_ID**
*Condition:* `origin` or `destination` is not found in `cell_owner` (does not exist in any provider's `get_all_cells()`).
*Behavior:* Emit `push_error`. Return `PathResult { cell_ids: [], total_cost: INF }`.
*Implication:* Caller treats as unreachable. This indicates a programming error (stale cell_id or mismatched provider set) — not a valid gameplay state.

**E-PATH-03 — Ungenerated Provider**
*Condition:* One or more providers in the `providers` array returns `false` from `is_generated()`.
*Behavior:* Emit `push_error`. Return `PathResult { cell_ids: [], total_cost: INF }`. Do not proceed with map-building.
*Implication:* Pathfinding should not be called before all GridProviders reach `GENERATED` state. Game Session Lifecycle (#1) is responsible for sequencing.

**E-PATH-04 — Destination Unreachable (Disconnected Graph)**
*Condition:* No path exists between origin and destination — the destination is on a disconnected island, behind a river, or isolated by missing border links.
*Behavior:* A* exhausts the open set. Return `PathResult { cell_ids: [], total_cost: INF }`. No error emitted — this is a valid gameplay state.
*Implication:* Unit Movement receives an empty path and shows "no valid path" feedback. Territory Entry View does not render a path preview.

**E-PATH-05 — Border Links Absent Between Adjacent Territories**
*Condition:* Map Data records territories A and B as adjacent, but `get_border_cells()` returns empty for that boundary (E-GEN-04 in Grid System GDD — usually caused by too-large CELL_SIZE preventing border cell detection).
*Behavior:* No cross-territory edge is created for that boundary. Pathfinding treats the boundary as non-traversable. A path may route around through a third territory if one exists, or return unreachable.
*Implication:* This is a map authoring issue. The game is not broken — Pathfinding correctly reflects the structural state of the graph. Map authors must verify border links exist for all intended crossings.

**E-PATH-06 — Multi-Territory Path (Transit Through Neutral Territory)**
*Condition:* Optimal path from A to C passes through B (all three are separate territories).
*Behavior:* A* discovers A→B border links, adds B's cells to the search space, discovers B→C border links from those cells, and finds the destination in C. Single unified search — no special handling needed.
*Implication:* Pathfinding is agnostic to territory ownership. A neutral, allied, or enemy territory is traversable as far as Pathfinding is concerned. Occupancy and entry restrictions are enforced by Unit Movement (#12), not here.

**E-PATH-07 — Border-Crossing Step Exceeds Movement Budget**
*Condition:* A `BorderCellLink.crossing_cost` (e.g., 6.0 for a mountain border with modifier 2.0) exceeds the unit's full `movement_range` (3.0 for Infantry).
*Behavior:* Pathfinding returns the path including that step at full cost. PathResult is valid and correct.
*Implication:* Unit Movement (#12) receives a path whose total_cost exceeds the movement budget and handles it accordingly. Pathfinding does not suppress valid paths because they are expensive.

**E-PATH-08 — Multiple Equally-Optimal Paths**
*Condition:* Two or more paths between origin and destination share the same minimum total_cost.
*Behavior:* Tie-breaking resolves by ascending cell_id when f-scores are equal. The same path is always chosen for identical GridProvider data (I-6 Determinism).
*Implication:* Replay determinism is preserved. The chosen path may not match visual intuition (e.g., it may favor the left-branching route over the right), but it is always consistent.

**E-PATH-09 — River / Water Boundary**
*Condition:* Two cells on opposite sides of a river boundary exist but have no adjacency link (E-WATER-01 in Grid System GDD). No BorderCellLink is generated across the river.
*Behavior:* No edge exists between the cells. Pathfinding treats the gap as non-traversable. No special water-type handling is needed.
*Implication:* Paths must route around rivers. Pathfinding and Grid System model this identically — no new behavior needed here.

**E-PATH-10 — Empty Providers Array**
*Condition:* `providers` passed to `find_path()` is empty.
*Behavior:* `cell_owner` and `border_link_map` are empty. Origin and destination cannot be found. Emit `push_error`. Return `PathResult { cell_ids: [], total_cost: INF }`.
*Implication:* Programming error — callers must pass the full provider set.

## Dependencies

### Upstream Dependencies

| System | Dependency Type | What Pathfinding Needs |
|---|---|---|
| **Grid System (#10)** | HARD — Pathfinding cannot function without this | `GridProvider` abstract interface; `GridCell` schema; `BorderCellLink` schema; all cell data and border data accessed at query time |
| **Map Data (#4)** | Indirect — via Grid System | Biome, shape, and adjacency data that Grid System uses to generate cells and BorderCellLinks. Pathfinding does not call Map Data directly. |

### Downstream Dependents

| System | Dependency Type | What They Need From Pathfinding |
|---|---|---|
| **Unit Movement (#12)** | HARD — Unit Movement's path-commit flow requires a valid PathResult | `find_path(origin, destination, providers) → PathResult`; empty result = no valid path |
| **Territory Entry View (#19)** | Indirect — consumes PathResult via Unit Movement | Path preview display; never calls Pathfinding directly |

### Future Dependencies (not in MVP scope)

| System | Anticipated Need |
|---|---|
| **Unit State system** (post-MVP) | If occupancy blocking is added, Unit State may need to filter or mark cells as impassable before Pathfinding runs, or Pathfinding may need an additional GridProvider method to check occupancy. This is a deferred design decision — Pathfinding currently treats all passable cells as traversable. |

### Architecture Decision Records Required

Before implementation, the following ADRs must be authored:

| ADR | Decision to Capture |
|---|---|
| **Pathfinding Architecture** | Custom GDScript A\* vs. Godot NavigationServer — record the rationale (NavigationServer designed for continuous navmesh worlds, not abstract cell graphs) and lock the custom A\* approach |
| **PathResult Schema** | `PathResult { cell_ids: Array[int], total_cost: float }` as the canonical cross-system interface between Pathfinding and Unit Movement — record the compound-identity conflict and global cell_id resolution |

### Bidirectionality Check

Grid System GDD C.5 (Interactions) lists Pathfinding (#11) as a downstream dependent. ✅ Confirmed bidirectional.

## Tuning Knobs

Pathfinding is primarily a pass-through consumer of cost values defined elsewhere. The significant tuning levers — biome costs, border crossing modifiers — are owned by Grid System (#10). Pathfinding's own knobs are narrow:

| Knob | Current Value | Safe Range | Effect | Notes |
|---|---|---|---|---|
| **TK-1: Heuristic weight (ε)** | 1.0 | Exactly 1.0 | `f(n) = g(n) + ε × h(n)`. At ε = 1.0, A\* is admissible and guarantees optimal paths (I-1). Any value > 1.0 produces "weighted A\*" — faster search at the cost of potentially suboptimal paths. | Do not raise above 1.0 without explicitly removing the optimality guarantee (I-1) from this GDD and notifying Unit Movement (#12). At ≤1280 nodes, speed is not a concern — leave at 1.0 for MVP and all foreseeable scale. |
| **TK-2: Tie-breaking direction** | Ascending cell_id | Ascending / Descending | When two nodes share equal f-score, which is popped first. Ascending = consistent, reproducible path; descending = slightly different route choice. | Changing this changes which path is returned among equally-optimal options — affects what the player sees in the path preview, but not correctness. Requires no other system changes. |
| **TK-3: Provider map rebuild** | Per-query | Per-query / Match-init cache | Whether `cell_owner` and `border_link_map` are built on every `find_path()` call or cached at match start. Per-query = stateless and always fresh; match-init cache = faster per-query at the cost of holding memory between calls. | At MVP scale (≤1280 cells, O(N) build cost ≈ microseconds), per-query rebuild is negligible. Promote to match-init cache only if profiling shows the rebuild is on the hot path. This is an implementation concern — does not require GDD revision. |

*Note: biome traversal costs, border crossing modifiers, and CELL_SIZE are tuned in Grid System GDD (#10) — not here.*

## Visual/Audio Requirements

Pathfinding owns no visual or audio output. It returns a `PathResult` and has no rendering or sound responsibilities.

| Concern | Owner | Notes |
|---|---|---|
| Path preview highlight (cells along route) | Territory Entry View (#19) | Receives PathResult from Unit Movement and renders the overlay |
| "No valid path" visual feedback | Unit Movement (#12) | Handles empty PathResult display |
| Movement confirmation audio | Unit Movement (#12) | Sound on path commit — Pathfinding is not involved |
| Reachable-cell highlight | Territory Entry View (#19) | Driven by `GridProvider.get_cells_within_range()` — not Pathfinding |

No audio events, no draw calls, no scene nodes, and no particle effects are owned by this system.

## UI Requirements

Pathfinding owns no UI elements. It has no HUD components, screens, dialogs, or input consumers.

| UI Concern | Owner |
|---|---|
| Path preview display | Territory Entry View (#19) |
| "No valid path" UI message | Unit Movement (#12) |
| Move confirmation button | Territory Entry View (#19) |

Unit Movement (#12) is the sole caller of Pathfinding at the UI interaction boundary. All player-facing feedback about path results is the responsibility of Unit Movement and Territory Entry View.

## Acceptance Criteria

43 acceptance criteria across 5 test files. 18 marked S1 (regression-blocking). Framework: GdUnit4.

**Test file split:**
- `tests/unit/pathfinding/test_pathfinding_basic.gd` — 9 ACs (001–006, 036–037, 042)
- `tests/unit/pathfinding/test_pathfinding_optimality.gd` — 8 ACs (007–011, 034–035, 040)
- `tests/unit/pathfinding/test_pathfinding_cross_territory.gd` — 11 ACs (012–018, 038, 041)
- `tests/unit/pathfinding/test_pathfinding_edge_cases.gd` — 11 ACs (019–028, 039)
- `tests/unit/pathfinding/test_pathfinding_determinism.gd` — 6 ACs (029–033, 043)

| AC ID | S1 | Test File | Given / When / Then |
|---|---|---|---|
| **AC-PATH-001** | S1 | `test_pathfinding_basic.gd` | Given `origin == destination`, When `find_path(origin, destination, providers)` is called, Then return `PathResult { cell_ids: [origin], total_cost: 0.0 }` and no GridProvider methods are called. |
| **AC-PATH-002** | S1 | `test_pathfinding_basic.gd` | Given two adjacent cells in the same territory with `get_traversal_cost(neighbor) = 2.0`, When `find_path(origin, neighbor, providers)` is called, Then return `cell_ids = [origin, neighbor]` and `total_cost = 2.0`. |
| **AC-PATH-003** | S1 | `test_pathfinding_basic.gd` | Given a 3-cell linear chain A→B→C with all traversal costs = 1.0, When `find_path(A, C, providers)` is called, Then return `cell_ids = [A, B, C]` and `total_cost = 2.0` (A contributes 0.0). |
| **AC-PATH-004** | S1 | `test_pathfinding_basic.gd` | Given a valid path exists, When `find_path` returns a non-empty result, Then `cell_ids[0] == origin` and `cell_ids[-1] == destination`. |
| **AC-PATH-005** | | `test_pathfinding_basic.gd` | Given a 3-cell path A→B→C with traversal costs B=1.5, C=3.0, When `find_path(A, C, providers)` is called, Then `total_cost = 4.5` (A not charged). |
| **AC-PATH-006** | S1 | `test_pathfinding_basic.gd` | Given `origin == destination` for a cell not present in any provider, When `find_path` is called, Then return `PathResult { cell_ids: [origin], total_cost: 0.0 }` — same-cell shortcut fires before cell validation. |
| **AC-PATH-007** | S1 | `test_pathfinding_optimality.gd` | Given two paths from A to C — direct (cost 5.0) and alternate via B (cost 3.0), When `find_path(A, C, providers)` is called, Then return the path with `total_cost = 3.0`. |
| **AC-PATH-008** | S1 | `test_pathfinding_optimality.gd` | Given any non-empty PathResult, When the returned `cell_ids` array is inspected, Then no cell_id appears more than once (no cycles). |
| **AC-PATH-009** | S1 | `test_pathfinding_optimality.gd` | Given a 4-cell path A→B→C→D with traversal costs B=1.0, C=2.0, D=1.5, When `find_path(A, D, providers)` is called, Then `total_cost = 4.5`. |
| **AC-PATH-010** | S1 | `test_pathfinding_optimality.gd` | Given a cell exactly 64.0 world units from destination (one `CELL_SIZE`), When `h(n)` is evaluated, Then `h = 1.0` — which is ≤ minimum traversal cost of 1.0 (admissibility confirmed). |
| **AC-PATH-011** | | `test_pathfinding_optimality.gd` | Given `g(n) = 3.0` and `h(n) = 2.0`, When the A\* priority score is computed, Then `f(n) = 5.0`. |
| **AC-PATH-012** | S1 | `test_pathfinding_cross_territory.gd` | Given a BorderCellLink `{ local_cell_id: L, remote_cell_id: R, crossing_cost: 4.0 }`, When `find_path(L, R, providers)` is called, Then `total_cost = 4.0` — `get_traversal_cost(R)` is not additionally charged. |
| **AC-PATH-013** | S1 | `test_pathfinding_cross_territory.gd` | Given a border step L→R (crossing_cost = 3.0) followed by R→R_next (traversal_cost = 1.5), When `find_path` is called, Then `total_cost = 4.5` — no double-counting at the border step. |
| **AC-PATH-014** | S1 | `test_pathfinding_cross_territory.gd` | Given `remote_cell_id` R reached via BorderCellLink, When A\* continues from R, Then `get_adjacent_cells(R)` is called on R's owning provider (the remote provider, not the local one). |
| **AC-PATH-015** | S1 | `test_pathfinding_cross_territory.gd` | Given a 3-territory chain A→B→C (origin in A, destination in C), When `find_path` is called, Then the path crosses two borders and `total_cost` = sum of all intra-territory steps + both crossing_costs — no territory cost is double-counted. |
| **AC-PATH-016** | | `test_pathfinding_cross_territory.gd` | Given two route options through territory B each with different total cost, When `find_path` is called, Then the lower-cost route is returned regardless of which crosses fewer territory boundaries. |
| **AC-PATH-017** | S1 | `test_pathfinding_cross_territory.gd` | Given `get_border_cells()` returns valid BorderCellLink records at query time, When `border_link_map` is built, Then an entry exists for each `local_cell_id` in the returned links with no contamination from unrelated providers. |
| **AC-PATH-018** | S1 | `test_pathfinding_cross_territory.gd` | Given providers with observable border link data, When `find_path` completes, Then all `get_border_cells()` return values from providers are unchanged (read isolation). |
| **AC-PATH-019** | S1 | `test_pathfinding_edge_cases.gd` | Given `origin` is not present in any provider's `get_all_cells()`, When `find_path` is called, Then `push_error` is emitted and `PathResult { cell_ids: [], total_cost: INF }` is returned. |
| **AC-PATH-020** | S1 | `test_pathfinding_edge_cases.gd` | Given `destination` is not present in any provider's `get_all_cells()`, When `find_path` is called, Then `push_error` is emitted and `PathResult { cell_ids: [], total_cost: INF }` is returned. |
| **AC-PATH-021** | S1 | `test_pathfinding_edge_cases.gd` | Given one provider returns `is_generated() == false`, When `find_path` is called, Then `push_error` is emitted, map-building is aborted, and `PathResult { cell_ids: [], total_cost: INF }` is returned. |
| **AC-PATH-022** | S1 | `test_pathfinding_edge_cases.gd` | Given `providers` is an empty array, When `find_path` is called, Then `push_error` is emitted and `PathResult { cell_ids: [], total_cost: INF }` is returned. |
| **AC-PATH-023** | S1 | `test_pathfinding_edge_cases.gd` | Given destination exists in the graph but is disconnected from origin (no adjacency or border link path), When `find_path` is called, Then return `PathResult { cell_ids: [], total_cost: INF }` with no `push_error` emitted. |
| **AC-PATH-024** | | `test_pathfinding_edge_cases.gd` | Given `get_border_cells()` returns empty for a boundary that Map Data records as adjacent, When `find_path` requests a path crossing that boundary, Then no cross-territory edge is created for it, and the path routes around or returns `[], INF`. |
| **AC-PATH-025** | | `test_pathfinding_edge_cases.gd` | Given a river boundary (no adjacency link, no BorderCellLink between X and Y) with no alternate route, When `find_path(X, Y, providers)` is called, Then return `PathResult { cell_ids: [], total_cost: INF }` with no error emitted. |
| **AC-PATH-026** | | `test_pathfinding_edge_cases.gd` | Given a river boundary between X and Y but an alternate path X→A→B→Y exists, When `find_path(X, Y, providers)` is called, Then the returned path avoids the river. |
| **AC-PATH-027** | | `test_pathfinding_edge_cases.gd` | Given `BorderCellLink.crossing_cost = 8.0` on the optimal route, When `find_path` is called, Then the path including that step is returned with `total_cost` correctly reflecting 8.0 — Pathfinding does not suppress paths based on cost magnitude. |
| **AC-PATH-028** | S1 | `test_pathfinding_edge_cases.gd` | Given `get_adjacent_cells()` returns empty for every non-origin cell (fully isolated destination), When `find_path(origin, destination, providers)` is called, Then return `PathResult { cell_ids: [], total_cost: INF }` with no error emitted. |
| **AC-PATH-029** | S1 | `test_pathfinding_determinism.gd` | Given identical GridProvider data, When `find_path(origin, destination, providers)` is called twice in sequence, Then both calls return bit-identical `PathResult` values. |
| **AC-PATH-030** | S1 | `test_pathfinding_determinism.gd` | Given two equally-optimal paths P1 = [A, B, D] and P2 = [A, C, D] where B < C as integers, When `find_path(A, D, providers)` is called, Then return `[A, B, D]` (ascending cell_id tie-break). |
| **AC-PATH-031** | S1 | `test_pathfinding_determinism.gd` | Given nodes 101 and 99 share equal f-scores in the open set, When the tie-break rule is applied, Then node 99 is expanded first (ascending cell_id). |
| **AC-PATH-032** | | `test_pathfinding_determinism.gd` | Given two providers with identical cell data but differing `get_all_cells()` iteration order, When `find_path` is called on each, Then both return the same `PathResult` (cell_id tie-break is insertion-order independent). |
| **AC-PATH-033** | | `test_pathfinding_determinism.gd` | Given three equally-optimal paths with tie decisions at multiple nodes, When `find_path` is called, Then the returned path matches the result of consistently applying ascending cell_id tie-breaking at every f-score tie. |
| **AC-PATH-034** | S1 | `test_pathfinding_optimality.gd` | Given a spy-style mock GridProvider recording every method call, When `find_path` completes, Then no mutating method has been called on any provider — only read methods were invoked (I-5). |
| **AC-PATH-035** | S1 | `test_pathfinding_optimality.gd` | Given provider state captured before and after a `find_path` call, When `find_path` completes, Then all provider observable state is identical to the pre-call snapshot (I-5). |
| **AC-PATH-036** | S1 | `test_pathfinding_basic.gd` | Given 5 providers with non-overlapping cell_id ranges, When `cell_owner` is built, Then every cell_id maps to exactly one provider — no cell is owned by two providers (CR-3 global uniqueness). |
| **AC-PATH-037** | | `test_pathfinding_basic.gd` | Given 5 providers each with N cells, When `cell_owner` is built, Then total entry count equals the sum of all providers' `get_all_cells()` sizes. |
| **AC-PATH-038** | | `test_pathfinding_cross_territory.gd` | Given a cross-territory path where multiple intra-A sub-paths reach the border, When `find_path` is called, Then only the minimum-cost intra-A sub-path is used (globally optimal, not greedy per-territory). |
| **AC-PATH-039** | | `test_pathfinding_edge_cases.gd` | Given all providers are generated but `get_all_cells()` returns empty for every provider, When `find_path` is called with any origin/destination, Then `push_error` is emitted and `PathResult { cell_ids: [], total_cost: INF }` is returned. |
| **AC-PATH-040** | S1 | `test_pathfinding_optimality.gd` | Given a graph where a greedy 2-hop path costs 6.0 and the true optimal 4-hop path costs 4.5, When `find_path` is called, Then `total_cost = 4.5` — A\* finds global optimum, not first-found. |
| **AC-PATH-041** | | `test_pathfinding_cross_territory.gd` | Given border cell L with two outbound BorderCellLinks (to B at cost 3.0, to C at cost 2.0), When `find_path` expands L, Then both links are added as candidate edges and the lower-cost C crossing is preferred if it leads to the destination more cheaply. |
| **AC-PATH-042** | S1 | `test_pathfinding_basic.gd` | Given two cells not listed as adjacent by `get_adjacent_cells()`, When `find_path(A, B, providers)` is called, Then no path edge is generated between A and B regardless of geometric proximity. |
| **AC-PATH-043** | | `test_pathfinding_determinism.gd` | Given a `find_path` call that completes, When the call returns, Then no per-call state (open set, closed set, g_score, came_from, cell_owner, border_link_map) persists on the Pathfinding instance. |

*Testing notes: All tests use a `MockGridProvider` inner class implementing the full interface with configurable return values. AC-PATH-034/035 require a spy-capable mock recording all method calls. AC-PATH-006 verifies the call log is empty after the same-cell shortcut. AC-PATH-032 requires two providers with identical cell data in different `get_all_cells()` iteration order.*

## Open Questions

**OQ-1 — Occupancy blocking at what system boundary?**
Pathfinding treats all passable cells as traversable. When the Unit State system is designed (post-MVP), how should it interact with Pathfinding? Options: (a) Unit State marks cells impassable in GridProvider before Pathfinding runs, (b) Unit Movement filters the PathResult after the fact, (c) a separate occupancy-aware pathfinding mode is added. This decision should be captured in the Unit State GDD when that system is designed.

**OQ-2 — Cross-territory range flooding (reachable-cell preview across borders)?**
GridProvider's `get_cells_within_range()` performs cost-bounded flooding within one territory. Unit Movement (#12) may eventually need a reachable-cell highlight spanning territory borders (e.g., "my unit has 2 MP — what cells across the border can I reach?"). Currently, Pathfinding does not own flooding — it computes single paths only. If cross-territory range preview is needed, who owns it: Pathfinding, Unit Movement, or GridProvider? Resolve when Unit Movement GDD is authored.

**OQ-3 — Heuristic admissibility at Tier 3 with non-axis-aligned BorderCellLinks?**
At MVP, BorderCellLinks connect cells approximately CELL_SIZE apart. At Tier 3 (ConformingGridProvider with irregular polygons), cell centers may be at arbitrary distances and links may span longer distances. Is the Euclidean/CELL_SIZE heuristic still admissible if cells can be smaller than CELL_SIZE? Validate when ConformingGridProvider design begins.

**OQ-4 — Performance at scale for TK-3 (per-query provider rebuild)?**
The per-query `cell_owner` and `border_link_map` rebuild is negligible at ≤1280 cells. If future tiers expand to 10+ territories with 500+ cells each (5000+ nodes), is the rebuild still acceptable? Profile when territory count scales beyond MVP. If caching is adopted, it becomes a match-init responsibility and must be invalidated on grid regeneration.

**OQ-5 — ADR authoring timing relative to implementation?**
Two ADRs are required before implementation: Pathfinding Architecture (custom A\* vs. NavigationServer) and PathResult Schema. When should these be authored — before or after Unit Movement GDD (#12) is designed? The PathResult schema is a shared contract — co-authoring both ADRs at Unit Movement design time is recommended.
