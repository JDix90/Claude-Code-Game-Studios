# Grid System

> **Status**: Complete — CD-GDD-ALIGN REVISED 2026-05-01 (6 fixes: C2 P2 framing precision; C3 MVP geographic identity note; C5 river/water edge case; C1 P4 dependency in UI Requirements; C4 COASTAL=PLAINS pillar checkpoint; C6 FOREST cost without concealment)
> **Author**: User + Agents (systems-designer, gameplay-programmer, godot-specialist, creative-director, qa-lead, art-director)
> **Last Updated**: 2026-05-01
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 2 (Every Strategic Move Has Weight), Pillar 4 (Legible Complexity)

## Overview

The Grid System overlays a navigable cell structure on each territory, creating the movement surface that players route units along and that Pathfinding and Unit Movement consume. Where Map Data provides the territory's shape and biome, Grid System provides the *movement geometry* layered on top: a set of cells, their adjacency relationships, and their traversal costs derived from terrain type. At match start, Grid System reads each territory's `shape_vertices`, `centroid`, and `biome` from Map Data and generates a cell array for that territory. Those cells — their positions, adjacency, and costs — are then immutable for the session. No other system writes to the grid during a match.

From the player's perspective, the Grid System is the translucent overlay they see in the Territory Entry View and plan routes across. Its cells are the spatial atoms of movement: a unit moves from cell to cell, and the path it takes is the strategic decision. Whether a route goes through a mountain pass (high cost), across a coastal plain (low cost), or around a river break (impassable) is determined by the cell types the path crosses. The grid is where geography becomes a movement puzzle.

**Two-tier design by contract**: The Grid System's public interface is authored against the Tier 3 requirement — geography-conforming irregular polygon cells that follow real terrain contours, align at territory borders, and respect rivers and ridgelines as natural cell breaks. The MVP implementation fulfills this same interface using a simplified regular grid (square or hex cells within each territory's bounding polygon). Pathfinding (#11), Unit Movement (#12), Territory Entry View (#19), and Geography-Conforming Grid Generation (#30) all call against the abstract interface; they are unaffected when the Tier 3 implementation replaces the Tier 1 one. This design constraint is the primary architectural property of the Grid System GDD — every section is written with both tiers in mind.

**MVP geographic identity note:** At MVP, geographic identity is communicated through *cost differentiation*, not cell shape. A mountain pass reads as "a cluster of MOUNTAIN-cost cells near a territory boundary"; a river reads as "missing adjacency links between cells on either bank." Players experience the strategic logic of these geographic features (high commitment to enter; cannot cross) without the visual fidelity of irregular terrain-following cells. Tier 3 upgrades the visual precision of these patterns; the underlying strategic logic is identical at both tiers. Playtest feedback about "the grid not looking like real terrain" at MVP is expected — it is not a signal to pull forward Tier 3, but a signal that the cost differentiation is working and visual polish is the remaining gap.

## Player Fantasy

Before you see the grid, a territory is just a beautiful carved shape on the globe — Iberia, Anatolia, a name and a silhouette. When the translucent overlay blooms across the relief, the territory becomes *legible*: the choke point at the mountain pass reveals itself, the coastal plain opens as soft and approachable, the river asserts itself as an uncrossable line. Geography stops being scenery and becomes strategy — the puzzle exposing its rules without ever telling you what to do. That small, satisfying click of recognition every time you enter a new territory — *ah, so this is how this place fights* — is what the Grid System exists to produce.

Routing units across those cells is where recognition becomes commitment. You trace a path cell by cell, each movement point spending itself like ink soaking into paper, and when the stroke is laid down it does not lift. The grid is the surface on which Pillar 2's weight becomes *legible* — Unit Movement (#12) enforces the commitment; Grid System makes its cost knowable in advance: the mountain pass costs more, the river is impassable — and you understood both of those facts before you committed, which means you own the choice.

*Pillar alignment: P1 (Geography Is Strategy) is the primary fantasy — the grid is the moment the land reveals its strategic logic. P2 (Every Strategic Move Has Weight) is the secondary fantasy — cell-by-cell routing makes commitment tangible. P4 (Legible Complexity) is served implicitly — the grid reveals rules through inspection, not through text.*

## Detailed Design

### Core Rules

#### C.1 — Abstract GridProvider Interface

The `GridProvider` is the behavioral contract all grid implementations must fulfill. It is not a concrete data structure — it is the set of named operations that all downstream systems (Pathfinding #11, Unit Movement #12, Territory Entry View #19) are permitted to call. The MVP concrete implementation (`SimplifiedGridProvider`) and the Tier 3 concrete implementation (`ConformingGridProvider`) both fulfill this contract identically.

**State precondition for all query methods (except `is_generated`):** GridProvider must be in `GENERATED` state. Methods called in `NOT_GENERATED` state return `null` or empty and emit one error log entry. They never crash.

| Method | Inputs | Return | Behavior summary |
|---|---|---|---|
| `generate(territory_id, shape_vertices, centroid, biome)` | String, Array[Vector2], Vector2, BiomeType | void | Builds cell array and adjacency graph. Assigns traversal costs from biome. Transitions to `GENERATED` on success; stays `NOT_GENERATED` on failure with error log. No-op if called in `GENERATED` state (error logged). |
| `get_cell(cell_id)` | int | GridCell or null | Returns the cell struct for `cell_id`, or `null` if not found. Null is not an error — use `is_cell_valid()` first to distinguish "not found" from "system not ready." |
| `get_all_cells()` | — | Array[GridCell] | Returns every passable cell. Impassable cells (absent from the array) are excluded. Territory Entry View (#19) calls this to draw the grid overlay. |
| `get_adjacent_cells(cell_id)` | int | Array[int] | Returns cell_ids of all passable cells adjacent to `cell_id` within this territory. Impassable neighbors are excluded. Returns empty array if `cell_id` is not found. |
| `get_traversal_cost(cell_id)` | int | float or -1.0 | Returns base traversal cost to enter this cell. Returns `-1.0` sentinel if `cell_id` is impassable or not found. Never returns `0.0` for a passable cell. |
| `get_cell_at_position(world_position)` | Vector2 | int or null | Returns the cell_id of the cell whose area contains `world_position`. Returns `null` if the point falls outside all cells (gap, outside boundary, impassable zone). Used by Unit Movement (#12) to resolve a unit's physical position to a cell. |
| `get_cells_within_range(origin_cell_id, movement_budget)` | int, float | Array[int] | Cost-bounded flood from `origin_cell_id`. Returns all cell_ids reachable within `movement_budget`, origin excluded. Impassable cells excluded from traversal. Empty array if `movement_budget ≤ 0`. Used by Unit Movement for range preview — NOT for pathfinding. |
| `get_border_cells(neighbor_territory_id)` | String | Array[BorderCellLink] | Returns pre-computed border link data for the boundary shared with `neighbor_territory_id`. Returns empty array if no adjacency exists. See C.4.7 for BorderCellLink schema. |
| `is_cell_valid(cell_id)` | int | bool | Returns `true` if `cell_id` exists and is passable. Safe to call in both states (returns `false` in `NOT_GENERATED` without logging). |
| `is_generated()` | — | bool | Returns `true` if state is `GENERATED`. Safe in both states. |
| `get_territory_id()` | — | String | Returns the `territory_id` this provider was generated for. Returns `""` in `NOT_GENERATED` state. |
| `clear()` | — | void | Discards all cells and adjacency data. Transitions to `NOT_GENERATED`. No-op in `NOT_GENERATED`. |

**Implementation note (LOW risk):** The `GridProvider` base class uses GDScript's `@abstract` decorator (confirmed present in Godot 4.5+, verified for 4.6). If edge-case enforcement behavior is found to differ from the spec at implementation time, the fallback is a `push_error("GridProvider: [method] not overridden")` guard in each method body. Downstream systems must hold references typed as `GridProvider` — never instantiate the base class directly.

**Immutability contract:** All query methods return references, not copies. Callers must treat returned `GridCell` values as read-only. This is a contractual rule — not engine-enforced in GDScript 4.6. The acceptance criteria include a mutation-isolation test (see Section H).

---

#### C.2 — Cell Schema

A `GridCell` is the atomic unit of the grid. Every passable position a unit can occupy is a cell. Impassable areas are represented by the *absence* of a cell — the grid array contains only navigable cells. (Pathfinding and Unit Movement iterate over cells; excluding impassable cells at generation time means all consumers get a clean traversable set with no filtering needed.)

**Cell identity:** Each cell is assigned an opaque integer `cell_id` at generation time. **Cell IDs are globally unique within a match** — no two territories share a cell_id. The `SimplifiedGridProvider` assigns IDs from a match-scoped global counter (starting at 0, incremented in territory generation order), so all downstream consumers (Pathfinding #11, Unit Movement #12, Territory Entry View #19) can use a plain `int` to identify any cell unambiguously across territory boundaries. The `SimplifiedGridProvider` maps its internal `(col, row)` coordinate pair to a global ID internally; the interface never exposes `(col, row)`. At Tier 3, the `ConformingGridProvider` also draws from the same match-scoped counter. *(Addendum from Pathfinding GDD #11 design — 2026-05-02: global uniqueness required for cross-territory PathResult.cell_ids to be unambiguous as plain Array[int].)*

| Field | Type | Valid Range | Description |
|---|---|---|---|
| `cell_id` | int | ≥ 0, globally unique within match | Opaque identifier assigned at generation. Immutable after generation. |
| `center_position` | Vector2 | Within territory bounding box | World-space center point of this cell. Used by Territory Entry View (#19) for rendering and by `get_cell_at_position()` for point-in-cell tests. |
| `traversal_cost` | float | (0.0, 4.0] — exclusive of zero | Base cost to enter this cell. Pre-computed from the territory's biome at generation (see C.3). Zero is forbidden on a passable cell. Higher cost = more movement points consumed per step. |
| `biome` | BiomeType | 0–5 enum | The territory's biome. All cells in a single territory carry the same biome in MVP. Stored per-cell for forward-compatibility: at Tier 3, sub-territory terrain variation gives different cells different biomes within one territory. |

**What GridCell does NOT carry:** Unit occupancy (Unit State system), faction ownership (Territory State #8), or pathfinding search state (Pathfinding #11 manages its own traversal data structures on top of the grid).

**Impassability representation:** A cell does not exist in the grid if its position is impassable. There is no `is_passable` flag. The absence of a cell at a coordinate is the complete representation of impassability. Callers use `is_cell_valid(cell_id)` or `get_cell(cell_id) == null` to test reachability.

---

#### C.3 — Biome Traversal Cost Table

Base traversal cost is assigned to every cell at generation time from the territory's biome. It represents the movement effort to *enter* that cell, normalized so `1.0` = one movement point on flat, unobstructed terrain.

| BiomeType | Value | Base Cost | Design rationale |
|---|---|---|---|
| `COASTAL_LOWLAND` | 0 | **1.0** | Reference terrain. Ports, coastal roads, flat approach — fastest movement. Reward for holding coastlines (P1). |
| `PLAINS_STEPPE` | 2 | **1.0** | Equally fast as coastal. Steppe's strategic penalty is legibility and exposure (no cover, high contestability), not movement cost. Both "accessible" biomes share cost 1.0; differentiation is expressed through settlement density and adjacency patterns. |
| `FOREST` | 3 | **1.5** | Moderate difficulty. Forest's concealment is the primary strategic value, not its cost. 1.5 makes forest routes slower without hard-blocking. (Unused at MVP — reserved for Tier 2 roster expansion.) |
| `TUNDRA_POLAR` | 5 | **2.0** | Cold, boggy, snow-covered — poor footing. Double normal cost. A 3-movement Infantry unit can enter two tundra cells in one turn, preserving navigability while making Scandinavia feel like a commitment (P2). |
| `DESERT` | 4 | **2.5** | Heat, loose sand, extreme distances. Most costly traversable biome. A 3-movement Infantry unit can enter only one desert cell per turn — deep-desert movement feels grinding and deliberate. Egypt's isolation is a core design narrative (P1 + P2). |
| `MOUNTAIN_HIGHLAND` | 1 | **3.0** | Narrow passes, altitude, broken terrain. Highest single-cell cost. A 3-movement Infantry unit entering a mountain cell exhausts nearly its full budget — it arrives committed and exposed. Near territory borders, combined with the Adjacency modifier, this can make the crossing take two full turns: the mountain pass IS the chokepoint (P1). |

**Border-crossing cost formula** (applied by Pathfinding #11 when a path crosses a territory boundary):

```
border_crossing_cost = destination_cell.traversal_cost × adjacency.traversal_cost_modifier
```

| Variable | Type | Range | Description |
|---|---|---|---|
| `destination_cell.traversal_cost` | float | (0.0, 3.0] | Base cost of the destination cell (from table above) |
| `adjacency.traversal_cost_modifier` | float | 0.5–3.0 | Per-border multiplier from Map Data Adjacency record |
| `border_crossing_cost` | float | (0.0, ∞) | Total cost charged for one border-crossing step |

**Output range:** Unbounded above (theoretical max: mountain at 3.0 × Adjacency modifier at 3.0 = 9.0). No hard cap — extreme combinations produce effective impassability without requiring an impassable flag. The `get_border_cells()` interface exposes the pre-computed `crossing_cost` per border link; Pathfinding does not recompute it at traversal time.

**Worked example:** Gaul (PLAINS_STEPPE, cost 1.0) → Anatolia border (traversal_cost_modifier = 2.0) → Anatolia cell (MOUNTAIN_HIGHLAND, cost 3.0): `border_crossing_cost = 3.0 × 2.0 = 6.0`. Infantry (movement_range = 3) cannot complete this in one turn. It must advance to the border on turn N, then cross on turn N+1 — the mountain pass demands deliberate commitment. That is the intended experience.

---

#### C.4 — Grid Generation Rules (MVP: SimplifiedGridProvider)

The `SimplifiedGridProvider` is the MVP concrete `GridProvider` implementation. It fills each territory's bounding polygon with a uniform square grid.

**C.4.1 — Square Cells (not hex)**

Square cells for MVP. Rationale: six-neighbor hex routing expressiveness is not strategically meaningful at MVP's coarse movement scale (Infantry movement_range = 3). Square cells map trivially to Godot's 2D draw API without angular offset complexity — lower implementation risk. The abstract interface is cell-topology-agnostic; switching to hex (Tier 2) or irregular polygons (Tier 3) requires only a new concrete `GridProvider` — no downstream changes.

**C.4.2 — Cell Size and Grid Density**

A single tuning parameter governs cell size: `CELL_SIZE: float` (default: 64.0 world units; safe range: 16.0–256.0).

Cell count before boundary clipping:
```
cell_count_estimate = floor(bbox_width / CELL_SIZE) × floor(bbox_height / CELL_SIZE)
```

Grid origin: the cell whose center is closest to the territory `centroid` is assigned internal coordinate `(0, 0)`. All other cells are offset by integer multiples of `CELL_SIZE`.

*Worked example (Iberia, approximate):* Bounding box 320 × 256 world units, CELL_SIZE = 64 → estimate = 5 × 4 = 20 cells. After boundary clipping: ~14–16 passable cells.

**C.4.3 — Boundary Inclusion Rule (center-point test)**

A candidate cell is included in the grid if and only if its `center_position` falls strictly inside the territory boundary polygon (interior side of all edges; points exactly on an edge are treated as inside). A candidate cell whose center falls outside the polygon is excluded — it does not appear in the cell array.

Cells are not shape-clipped to the boundary. Grid System outputs center positions; Territory Entry View (#19) clips the rendered overlay to the boundary shape using a mask or stencil — clipping is a rendering concern, not a data concern.

**C.4.4 — Biome Cost Assignment**

At generation time, every passable cell receives `traversal_cost = BIOME_COST[biome]` from the table in C.3. All cells in a single MVP territory carry the same `traversal_cost` (homogeneous biome per territory). At Tier 3, `ConformingGridProvider` assigns per-cell costs based on sub-territory terrain geometry — the interface is identical.

**C.4.5 — Generation Validation Rules**

`generate()` validates these conditions after building the cell array. Any violation: stay in `NOT_GENERATED`, log the error naming `territory_id` and the failed condition, abort match initialization.

| Condition | Rule | What it catches |
|---|---|---|
| Minimum cell count | Passable cells ≥ `MIN_CELLS_PER_TERRITORY` (8) | Territory too small or CELL_SIZE too large — data error in `shape_vertices` |
| Maximum cell count | Passable cells ≤ `MAX_CELLS_PER_TERRITORY` (256) | CELL_SIZE set too small — would overflow Web draw-call budget for overlay rendering |
| Isolated cells | Any cell with zero passable neighbors is silently dropped from the array (not a halt condition) | Normal artefact of center-point clipping at concave boundary corners — auto-corrected, not aborting |

**C.4.6 — Adjacency Graph Construction**

After the passable cell array is built:
1. Each passable cell is adjacent to its four cardinal neighbors (up, down, left, right). No diagonal adjacency at MVP.
2. An adjacency link exists between two cells only if both are in the passable set.
3. The adjacency graph is stored as a dictionary keyed on integer `cell_id`, with each value being the `Array[int]` of adjacent cell_ids. O(1) neighbor lookup for Pathfinding (#11).

(Diagonal adjacency may be enabled as a Tier 2 tuning toggle if playtest reveals routing variety is constrained — a single-parameter change to the concrete implementation, invisible to callers.)

**C.4.7 — Cross-Territory BorderCellLink Generation**

For each adjacent territory (from Map Data Adjacency records), `SimplifiedGridProvider` pre-computes border link data at generation time.

`BorderCellLink` schema:

| Field | Type | Description |
|---|---|---|
| `local_cell_id` | int | The cell in this territory that borders the adjacent territory |
| `neighbor_territory_id` | String | The adjacent territory's ID |
| `remote_cell_id` | int | The cell in the adjacent territory that this cell connects to |
| `crossing_cost` | float | Pre-computed: `remote_cell.traversal_cost × adjacency.traversal_cost_modifier` |

Border cell identification (MVP rule): the passable cells in this territory whose `center_position` is within `CELL_SIZE × 1.5` of the shared boundary edge are border candidates. From each, the nearest cell in the adjacent territory (by center-to-center distance) is the `remote_cell`. At Tier 3, `ConformingGridProvider` identifies border cells by shared polygon edges — same `BorderCellLink` schema, different detection method.

**C.4.8 — Generation Timing**

All 5 territory grids are generated synchronously in a single batch during match initialization, after Map Data reaches `LOADED` state and before any gameplay system runs. Grid generation is complete and immutable before the first frame renders. Lazy or on-demand generation is out of scope for MVP and Tier 2.

Caller: Game Session Lifecycle (#1). Order:
1. Map Data loaded.
2. Lifecycle iterates `Map Data.get_all_territory_ids()`.
3. For each territory: `GridProvider.generate(territory_id, shape_vertices, centroid, biome)`.
4. If any `generate()` fails: match initialization halts (no partial grids).
5. All grids `GENERATED`: proceed to next initialization phase.

No system other than Game Session Lifecycle may call `generate()` or `clear()` during a live match.

---

#### C.5 — Key Invariants

**INV-GRID-01:** Every passable cell has `traversal_cost > 0.0`. Zero cost on a passable cell is forbidden — it would allow Pathfinding to treat the cell as a free waypoint and break all movement budget calculations.

**INV-GRID-02:** Every passable cell's `center_position` falls strictly inside the territory boundary polygon. No passable cell center falls on or outside the polygon boundary.

**INV-GRID-03:** Adjacency is symmetric. If cell A lists cell B as a neighbor, cell B lists cell A. Asymmetric adjacency is a generation bug — it produces one-way passages that Pathfinding cannot handle.

**INV-GRID-04:** No cell lists itself as a neighbor. Self-adjacency is undefined behavior for all consumers.

**INV-GRID-05:** Total passable cells per territory ∈ [8, 256] (`MIN_CELLS_PER_TERRITORY`, `MAX_CELLS_PER_TERRITORY`). Validated at generation; immutable in `GENERATED` state.

**INV-GRID-06:** All cell data is read-only after `GENERATED` state is reached. No runtime system writes to cell fields during a match. Write attempts are logged and silently rejected.

**INV-GRID-07:** A cell not in the passable array (`get_cell(id) == null`) cannot be a valid unit position. Unit Movement (#12) must call `is_cell_valid(cell_id)` before committing any move. A unit position resolving to `null` is an illegal game state.

**INV-GRID-08:** Every `BorderCellLink.remote_cell_id` references a cell that exists and is passable in the named `neighbor_territory_id`'s grid. Dangling border links are dropped at generation time, not carried as stale data.

---

### States and Transitions

The Grid System uses the same 2-state pattern as Map Data (#4), Faction Data (#2), and Territory State (#8). Each `GridProvider` instance manages its own state independently. A match has one `GridProvider` instance per territory (5 at MVP).

| State | Description |
|---|---|
| `NOT_GENERATED` | Initial state. No cells in memory. All query methods return null/empty with error log. `is_generated()` returns `false`. |
| `GENERATED` | Cell array and adjacency graph fully built and immutable. All query methods available. `is_generated()` returns `true`. |

| From | Event | Condition | To | Side effects |
|---|---|---|---|---|
| `NOT_GENERATED` | `generate(...)` | Success: passable count ∈ [8, 256]; no invariant violated | `GENERATED` | Cell array + adjacency graph built; costs assigned; BorderCellLinks computed |
| `NOT_GENERATED` | `generate(...)` | Failure: degenerate polygon, count out of bounds | `NOT_GENERATED` | Error logged with territory_id; match init halts |
| `GENERATED` | `generate(...)` called again | — | `GENERATED` (unchanged) | Error logged; rejected. Call `clear()` first. |
| `GENERATED` | Match end / `clear()` | — | `NOT_GENERATED` | All cell data cleared |
| `GENERATED` | Any write to cell data | — | `GENERATED` (unchanged) | Error logged; write silently rejected |

---

### Interactions with Other Systems

| System | Direction | Data / Contract |
|---|---|---|
| **Map Data (#4)** | Upstream → Grid | Provides `shape_vertices`, `centroid`, `biome` per territory via `get_territory(id)`. Read once per territory at `generate()`. Grid System does not call Map Data at runtime — all needed data is captured into cell structs at generation. |
| **Game Session Lifecycle (#1)** | Orchestrates | Calls `generate()` for all territories at match init; calls `clear()` at match end. The only system permitted to call these mutating methods. |
| **Pathfinding (#11)** | Downstream → reads | Calls `get_adjacent_cells()` to build its traversal graph; `get_traversal_cost()` for edge weights; `get_border_cells()` to wire cross-territory connections. Pathfinding owns its own search data structures (g-score, came-from) — Grid System never holds them. |
| **Unit Movement (#12)** | Downstream → reads | Calls `get_cell_at_position()` to resolve a unit's position to a cell; `get_cells_within_range()` for movement range preview; `is_cell_valid()` to validate destination before committing. |
| **Territory Entry View (#19)** | Downstream → reads | Calls `get_all_cells()` to draw the grid overlay. Reads `center_position` for cell rendering. Responsible for masking the overlay to the territory boundary shape — Grid System does not clip rendered geometry. |
| **Geography-Conforming Grid Generation (#30)** | Tier 3 replacement | Provides `ConformingGridProvider`, a concrete `GridProvider` implementation using real-terrain polygon cells. Replaces `SimplifiedGridProvider` at Tier 3. All callers are unaffected — they call the same interface. |

## Formulas

Grid System has no randomized or arithmetic gameplay formulas — it is a pure spatial data system. The two formulas it owns govern generation and traversal cost, and both feed into downstream systems as read-only contracts.

---

**F1 — Border-Crossing Cost**

The total movement cost charged when a unit's path crosses a territory border. Applied by Pathfinding (#11) using data pre-computed by Grid System into `BorderCellLink.crossing_cost`.

```
border_crossing_cost = destination_cell.traversal_cost × adjacency.traversal_cost_modifier
```

| Variable | Source | Type | Range | Description |
|---|---|---|---|---|
| `destination_cell.traversal_cost` | Grid System (this GDD) | float | (0.0, 3.0] | Base cost of the destination territory's cell, derived from its biome (C.3 table) |
| `adjacency.traversal_cost_modifier` | Map Data (#4) | float | 0.5–3.0 | Per-border multiplier on the Adjacency record |
| `border_crossing_cost` | — | float | (0.0, 9.0] theoretical max | Total movement points spent to cross this border into this cell |

**Output range:** (0.0, 9.0] theoretical maximum (mountain cell at 3.0 × max adjacency modifier at 3.0). No cap — extreme combinations produce effective impassability without a special flag.

**Worked examples:**

| Path | Cell cost | Adj. modifier | Result | Infantry (mv=3) verdict |
|---|---|---|---|---|
| Gaul (PLAINS) → Iberia | 1.0 | 1.0 | **1.0** | Enters freely (1.0 ≤ 3) |
| Gaul (PLAINS) → Anatolia | 3.0 | 2.0 | **6.0** | Cannot cross in one turn (6.0 > 3) — two-turn commitment required |
| Iberia → Egypt (via hypothetical adj.) | 2.5 | 1.5 | **3.75** | Cannot cross in one turn — forces partial move to border first |

**Consumers:** Pathfinding (#11) — reads pre-computed `BorderCellLink.crossing_cost`; does not recompute F1 at traversal time.

---

**F2 — Cell Count Estimate**

The number of candidate cells to test before boundary clipping. Used at generation time by `SimplifiedGridProvider` to size the fill pass.

```
cell_count_estimate = floor(bbox_width / CELL_SIZE) × floor(bbox_height / CELL_SIZE)
```

| Variable | Type | Range | Description |
|---|---|---|---|
| `bbox_width` | float | > 0 | Width of the territory's axis-aligned bounding box (from `shape_vertices`) |
| `bbox_height` | float | > 0 | Height of the territory's axis-aligned bounding box |
| `CELL_SIZE` | float | 16.0–256.0 | Side length of each square cell in world units (tuning knob; default 64.0) |
| `cell_count_estimate` | int | ≥ 1 | Candidate cell count before clipping; actual passable count is lower after boundary exclusion |

**Output range:** With CELL_SIZE = 64 and typical MVP territory bounding boxes (≈250–400 × 200–300 world units), estimate ≈ 16–32 candidates per territory, yielding 10–20 passable cells after clipping. With CELL_SIZE = 16, a 400×300 territory estimates 450 candidates — this would violate `MAX_CELLS_PER_TERRITORY = 256` and halt generation.

**Consumer:** Internal to `SimplifiedGridProvider`. Documented here because CELL_SIZE is a cross-system constant used by Territory Entry View (#19) for overlay cell rendering dimensions.

---

**F3 — Biome Traversal Cost Lookup**

The base traversal cost assigned to every cell at generation time. A deterministic lookup, not computed arithmetic.

```
traversal_cost = BIOME_COST[biome]
```

| biome | BIOME_COST[biome] |
|---|---|
| COASTAL_LOWLAND (0) | 1.0 |
| MOUNTAIN_HIGHLAND (1) | 3.0 |
| PLAINS_STEPPE (2) | 1.0 |
| FOREST (3) | 1.5 |
| DESERT (4) | 2.5 |
| TUNDRA_POLAR (5) | 2.0 |

Full rationale in C.3. Listed here as a named formula because `BIOME_COST` is a cross-system constant table — Pathfinding (#11) and Unit Movement (#12) may surface these values in UI tooltips and range calculations.

---

*Registry candidates from this section:* `F1_border_crossing_cost` formula (crosses Grid → Pathfinding boundary); `CELL_SIZE` constant (Grid → Territory Entry View, Grid Gen #30); `MIN_CELLS_PER_TERRITORY` and `MAX_CELLS_PER_TERRITORY` constants (Grid → Grid Gen #30). Registry conflict check: no values contradict existing entries. `adjacency.traversal_cost_modifier` range (0.5–3.0) is defined in Map Data GDD — F1 references it without re-owning it. ✓

## Edge Cases

**E-GEN-01 — Degenerate Polygon**

*Condition:* `shape_vertices` has fewer than 3 vertices, or all vertices are collinear (zero-area polygon).
*Behavior:* `generate()` detects zero candidate cells, fails the `MIN_CELLS_PER_TERRITORY` check, logs the error naming `territory_id`, stays `NOT_GENERATED`, halts match initialization.
*Why this matters:* A future map authoring error or malformed Tier 3 GeoJSON import could produce this. The halt-on-any-territory-failure policy prevents a match from proceeding on a partially-generated board.

**E-GEN-02 — CELL_SIZE Too Large**

*Condition:* `CELL_SIZE` is set so large that every candidate cell's center falls outside the boundary polygon. Passable count = 0.
*Behavior:* Fails `MIN_CELLS_PER_TERRITORY`. Logged with territory_id and computed passable count (0). Match init halts.
*Safe range:* `CELL_SIZE` must be ≤ (shortest territory bounding box dimension / 3) to guarantee ≥ 3 candidate positions in the smaller axis. The tuning knob default of 64.0 is safe for all 5 MVP territories.

**E-GEN-03 — CELL_SIZE Too Small**

*Condition:* `CELL_SIZE` is set so small that passable cell count after clipping exceeds `MAX_CELLS_PER_TERRITORY` (256).
*Behavior:* Fails `MAX_CELLS_PER_TERRITORY` check after generation pass. Logged with territory_id and actual passable count. Match init halts.
*Note:* The check runs AFTER generation, not before — cells are built and then the count is checked. This is intentional: estimate-before-build could be wrong due to boundary clipping. Do not optimize to estimate-then-skip.

**E-GEN-04 — Isolated Cell After Clipping**

*Condition:* A concave boundary corner causes a passable cell to be surrounded by excluded (outside-boundary) cells on all four cardinal sides, making it unreachable.
*Behavior:* The isolated cell is silently dropped from the passable array during adjacency construction — the one auto-corrected exception to the halt-on-invariant-violation policy. After dropping, the count is re-validated against `MIN_CELLS_PER_TERRITORY`. If dropping isolated cells reduces passable count below 8, match init halts.
*Implication:* Concave territories (peninsulas, narrow straits) are likely to produce isolated cells near concavity tips. Map authors must verify MIN_CELLS is still satisfied after clipping.

**E-GEN-05 — Two-Pass Border Link Requirement**

*Condition:* Generating `BorderCellLink.remote_cell_id` for territory A requires territory B's cell array to be complete (to find the nearest passable cell in B).
*Behavior:* The batch generation algorithm in C.4.8 must be two-pass:
  - Pass 1: Call `generate()` for all territories → all `GridProvider` instances reach `GENERATED` with cells and intra-territory adjacency built.
  - Pass 2: Iterate all territories again and compute `BorderCellLink` arrays using each territory's now-complete neighbor grids.

Game Session Lifecycle (#1) is responsible for this two-pass sequence. Territory A's Pass 2 may safely read cells from territory B's `GridProvider` (already `GENERATED` from Pass 1).

**E-GEN-06 — No Passable Border Cells**

*Condition:* Two territories are adjacent per Map Data Adjacency, but after boundary clipping, no passable cells in territory A fall within `CELL_SIZE × 1.5` of the shared boundary edge.
*Behavior:* `get_border_cells(neighbor_territory_id)` returns an empty array. Per INV-GRID-08, no dangling BorderCellLinks are created.
*Implication:* This adjacency is structurally blocked at the grid level — units cannot path between these territories even though Map Data says they are neighbors. Pathfinding (#11) must treat empty `get_border_cells()` as a non-traversable border. Map authors should verify all intended borders produce at least one border link; reduce CELL_SIZE if needed.

**E-QUERY-01 — Wrong GridProvider Called**

*Condition:* Caller passes a `cell_id` that belongs to territory B's grid to territory A's `GridProvider`.
*Behavior:* `get_cell()` returns `null`; `get_traversal_cost()` returns `-1.0`. No error logged — `null` return is the "not found" signal. Caller is responsible for routing queries to the correct `GridProvider` by `territory_id`.
*Why no error:* Distinguishing "wrong provider" from "valid absence query" would require global cell ID coordination across all territories — unnecessary complexity. The caller contract requires knowing which territory a cell belongs to.

**E-QUERY-02 — `get_cells_within_range` With Zero or Negative Budget**

*Condition:* `movement_budget ≤ 0` passed to `get_cells_within_range()`.
*Behavior:* Returns empty array immediately. Emits one warning log entry. Does not include the origin cell in the result.
*Note:* A unit with zero remaining movement is not unreachable — it is un-moveable this turn. Unit Movement (#12) should check `movement_budget > 0` before calling.

**E-QUERY-03 — Position Exactly on Cell Edge**

*Condition:* `get_cell_at_position(world_position)` is called with a point that lies exactly on the shared edge between two cells.
*Behavior:* Deterministic tie-break: the cell with the smaller `cell_id` (lower integer) wins. Callers must not rely on which specific cell is returned for edge-point queries, but CAN rely on a deterministic non-null result if the point is inside the boundary polygon.
*Note:* Edge-exact positions arise primarily in test fixtures, not normal gameplay (real click/touch positions land in cell interiors).

**E-QUERY-04 — `get_adjacent_cells` for a Border Cell**

*Condition:* A cell near the territory boundary is queried for adjacency.
*Behavior:* `get_adjacent_cells()` returns ONLY intra-territory passable neighbors. Cross-territory connections are NOT exposed here — use `get_border_cells(neighbor_territory_id)` for those. This separation is deliberate: Pathfinding (#11) handles the two cost types differently.

**E-QUERY-05 — `get_border_cells` for Non-Adjacent Territory**

*Condition:* `get_border_cells("egypt")` called on Scandinavia's `GridProvider` (not adjacent).
*Behavior:* Returns empty array. Not an error — callers may probe for border links and treat empty-return as "no crossing possible."

**E-STATE-01 — `generate()` Called in GENERATED State**

*Condition:* `generate()` is called on an already-`GENERATED` `GridProvider`.
*Behavior:* Error logged with territory_id. Call is rejected — existing cell data is NOT modified. Caller must call `clear()` first to reset before regenerating.
*Protection:* Prevents accidental mid-match re-generation from silently overwriting the board Pathfinding has cached.

**E-STATE-02 — Match Reset While Downstream Caches Exist**

*Condition:* Match ends, `clear()` is called on all `GridProvider` instances. Pathfinding (#11) still holds a reference to adjacency data built from the now-cleared grid.
*Behavior:* Grid System emits no signal on `clear()`. Pathfinding (#11) must detect `is_generated() == false` on its next query and discard its cache. Pathfinding's own GDD is responsible for specifying this guard — noted here as a known coupling point.

**E-WATER-01 — Rivers and Water Boundaries**

*Condition:* A river or coastal water boundary runs along or through a territory's interior, separating cells that should not be adjacent.
*Behavior:* Rivers and water boundaries are modeled as *missing adjacency links* in MVP — no `BorderCellLink` is generated between cells on opposite banks, and no intra-territory adjacency link exists across the water edge. There is no separate RIVER or AQUATIC `BiomeType` at MVP. The absence of a cell-to-cell connection is the complete representation of "uncrossable." Pathfinding (#11) and Unit Movement (#12) must treat zero-result `get_adjacent_cells()` and empty `get_border_cells()` as non-traversable — they must not assume a connection exists simply because two cells are physically close in world-space.
*Tier 3 note:* Geography-Conforming Grid Generation (#30) may introduce explicit AQUATIC or RIVER terrain with associated crossing costs and crossing-point mechanics. If so, AQUATIC would be registered as a new `BiomeType` value and the cost table would be extended. This does not require any interface change to `GridProvider`.

**E-TUNING-01 — BIOME_COST Tuned to Zero**

*Condition:* A developer sets a `BIOME_COST` value to `0.0` (intending "free movement").
*Behavior:* INV-GRID-01 fires at generation time — any cell with `traversal_cost ≤ 0.0` violates the invariant. Generation halts for that territory.
*Rule:* The minimum legal traversal cost for a passable cell is any float > 0.0. Free movement is not a valid design state — it breaks Pathfinding's cost-minimization logic. Use `0.1` as a practical "nearly free" sentinel if ever needed.

## Dependencies

**Upstream (Grid System reads from these):**

| System | What Grid System needs | When |
|---|---|---|
| **Map Data (#4)** | `shape_vertices: Array[Vector2]`, `centroid: Vector2`, `biome: BiomeType` per territory via `get_territory(id)`. Also reads Adjacency record `traversal_cost_modifier` for BorderCellLink cost calculation. | Once per territory at `generate()` — all data is captured into cell structs; Map Data is not called again at runtime. |
| **Game Session Lifecycle (#1)** | Orchestrates `generate()` at match start (Pass 1 then Pass 2 per E-GEN-05) and `clear()` at match end. Grid System makes no timing decisions — it responds to the calls Lifecycle issues. | At match initialization and match teardown. |

**Downstream (these systems read from Grid System):**

| System | What they consume | Interface |
|---|---|---|
| **Pathfinding (#11)** | Intra-territory adjacency graph; traversal costs per cell; cross-territory `BorderCellLink` data. Pathfinding uses this to build its own traversal graph — it does not store live references to Grid System cells. | `get_adjacent_cells()`, `get_traversal_cost()`, `get_border_cells()` |
| **Unit Movement (#12)** | Current cell for a unit at a given world position; reachable cell set for movement range preview; validity check before committing a move. | `get_cell_at_position()`, `get_cells_within_range()`, `is_cell_valid()` |
| **Territory Entry View (#19)** | All passable cells (positions) to render the translucent grid overlay. Responsible for visual clipping to territory boundary — Grid System provides center positions only. | `get_all_cells()` |
| **Geography-Conforming Grid Generation (#30)** | At Tier 3, this system provides `ConformingGridProvider` — a concrete `GridProvider` implementation that replaces `SimplifiedGridProvider`. No interface change to any caller. Grid System GDD defines the interface contract; #30 fulfills it. | GridProvider abstract contract (this GDD) |

**Design contract direction:**
- Grid System depends on Map Data being `LOADED` before any `generate()` call. Sequencing is enforced by Game Session Lifecycle, not by Grid System.
- Grid System does NOT call Territory State (#8), Faction Data (#2), or Unit Type Data (#3) — those are independent data layers. Any coupling introduced between Grid System and ownership or faction data is a boundary violation.
- Grid System does NOT call Territory Entry View, Pathfinding, or Unit Movement — dependency arrows are strictly one-directional (Grid System is the provider; those systems are consumers).

**Bidirectionality note:** Map Data GDD (#4) already lists Grid System as a downstream consumer — no update needed. Pathfinding (#11), Unit Movement (#12), Territory Entry View (#19), and Geography Grid Generation (#30) are not yet designed; their GDDs must list Grid System as an upstream dependency when authored.

**ADRs required before implementation:**
1. **GridProvider Architecture ADR** — abstract base class vs. duck-typed interface in GDScript; singleton vs. per-territory instances; ownership / access pattern (autoload, factory, or injected reference)
2. **Grid Generation Pass Sequencing ADR** — how Game Session Lifecycle orders the two-pass generation (E-GEN-05); whether it uses an explicit `finalize_borders()` call or an implicit second `generate()` loop
3. **Cell ID Stability ADR** — whether cell_ids must be deterministic across sessions (required if save/load ever needs to store a unit's cell position) — noted as a known Tier 2+ concern; MVP saves no unit positions to disk

## Tuning Knobs

Seven tuning knobs across two groups: grid density and biome costs. Both groups interact — changing cell density changes how many cells a movement budget spans, which changes how cost values feel.

---

**Group 1 — Grid Density**

| Knob | Default | Safe Range | Gameplay effect | Who owns it |
|---|---|---|---|---|
| `CELL_SIZE` | 64.0 (world units) | 32.0–128.0 | Controls movement granularity. Smaller = more routing choices per territory, finer-grained positioning, higher cell count. Larger = coarser movement, fewer position options, lower cell count. At 32.0, MVP territories yield ~40–60 passable cells (rich routing); at 128.0, territories yield ~4–8 cells (very coarse, P4 risk). | Game Designer |
| `MIN_CELLS_PER_TERRITORY` | 8 | 4–20 | The floor on how small a territory's navigable area can be. Below 4: borderline degenerate — fewer than 4 cells cannot support meaningful unit routing. Above 20: rejects all CELL_SIZE configurations that produce coarse grids, effectively mandating fine movement. | Technical Designer |
| `MAX_CELLS_PER_TERRITORY` | 256 | 64–512 | The ceiling on navigable area before generation halts. Protects Web memory and draw-call budget for Territory Entry View overlay. At 512, an 80-territory Tier 3 map renders 40,960 cells — beyond Web budget. Do not reduce below 128 without measuring Tier 3 cell counts. | Technical Director |

**Tuning relationship — CELL_SIZE and Movement:**
Infantry has `movement_range = 3` (movement points per turn). With CELL_SIZE = 64 and COASTAL_LOWLAND cost 1.0, Infantry crosses 3 cells per turn in open terrain. Halving CELL_SIZE to 32 halves effective travel distance per turn. The **felt travel speed across a territory** depends on both `CELL_SIZE` (physical scale) and `BIOME_COST` values (movement budget consumption). Tune them together, not independently.

**Pillar protection:** CELL_SIZE below 32 risks P4 violation (Legible Complexity) — grid becomes visually cluttered, cell selection error-prone on touch/web. Above 128 risks P1 violation — with 4–6 cells per territory, terrain differences between biomes are barely expressed in routing.

---

**Group 2 — Biome Traversal Costs**

| Biome | Default | Safe Range | Gameplay effect | P1 constraint |
|---|---|---|---|---|
| `BIOME_COST[COASTAL_LOWLAND]` | 1.0 | 0.5–1.5 | Reference terrain. Lower = coastlines feel faster, encouraging coastal play. Keep at or below PLAINS_STEPPE to preserve the "two equally accessible open biomes" design intent. | Below 0.5: disproportionate P1 incentive toward coastal starting positions. |
| `BIOME_COST[PLAINS_STEPPE]` | 1.0 | 0.5–1.5 | Gaul's movement profile. Should match COASTAL_LOWLAND unless a design decision is made to differentiate them. | Raising above 1.5: Gaul changes from "fast corridor" to "moderately costly" — strategic hub identity shifts. Requires CD review. |
| `BIOME_COST[FOREST]` | 1.5 | 1.0–2.5 | Unused at MVP; reserved for Tier 2. Concealment is the primary forest value — cost should NOT be the primary deterrent. | Raising above TUNDRA_POLAR (2.0) inverts the terrain hierarchy — forest harsher than tundra. Requires CD review. |
| `BIOME_COST[TUNDRA_POLAR]` | 2.0 | 1.5–3.0 | Scandinavia's movement profile. Lower = capital more accessible; higher = Scandinavia fortress position is stronger. At 3.0, tundra matches mountain cost — extreme isolation. | Do not raise to match or exceed MOUNTAIN_HIGHLAND (3.0) without intent to make Scandinavia near-impassable. Requires playtest of Scandinavia opening-turn tempo. |
| `BIOME_COST[DESERT]` | 2.5 | 1.5–3.5 | Egypt's isolation narrative. At 1.5, Egypt approaches steppe speed — isolation breaks. At 3.5, Egypt becomes nearly as impassable as mountains. | Do not reduce below 2.0 (Egypt stops feeling isolated vs. tundra). Do not raise above 3.5 (exceeds Infantry's practical movement budget at borders). |
| `BIOME_COST[MOUNTAIN_HIGHLAND]` | 3.0 | 2.0–4.0 | Anatolia's chokepoint cost. At 3.0, Infantry exhausts its full movement_range entering one mountain cell. At 4.0, mountain entry exceeds Infantry's full budget — effectively impassable without preemptive positioning. | Raising above 3.0 is a design decision to create near-impassable terrain, not a tuning tweak. Requires CD sign-off and testing that Anatolia has at least one border with `crossing_cost ≤ movement_range`. |

**Inter-knob constraint — biome cost ordering:**
The intended terrain hierarchy (easiest to hardest) is:
```
COASTAL_LOWLAND ≈ PLAINS_STEPPE < FOREST < TUNDRA_POLAR < DESERT < MOUNTAIN_HIGHLAND
```
Tuning that reverses adjacent entries (e.g., DESERT cheaper than TUNDRA) requires a deliberate design rationale and CD review before committing. This ordering is P1's primary terrain differentiation mechanism.

**Tier 2 knob (not active at MVP):**

| Knob | Default | Description |
|---|---|---|
| `DIAGONAL_ADJACENCY_ENABLED` | `false` | When `true`, cells have 8 neighbors (4 cardinal + 4 diagonal). Diagonal cost = `traversal_cost × 1.414`. Adds routing variety at the cost of increased Pathfinding traversal time. Evaluate after MVP playtest reveals whether routing feels constrained. |

## Visual/Audio Requirements

### V.1 Grid Overlay Appearance

The grid overlay is a surveyor's ruling drawn on parchment — not a digital HUD painted over the scene, not a glowing navigation aid. It is the visual evidence that a craftsperson measured this territory and partitioned it into legible spatial units before the player arrived. That purpose governs every line-weight and opacity decision below.

**Material character.** Grid lines are fine incised channels, not painted strokes floating on top of the territory surface. At rendering time they must read as if the surface itself was scored — the line is a shadow event (ambient light falling into a narrow groove) rather than a mark laid on top of the terrain. This is the art bible's "line material: incised, not painted-on" principle applied at territory-entry zoom. The result is that the grid does not compete with the carved relief beneath it; it is part of the same physical object.

**Line weight and opacity at territory-entry zoom:**

- Line rendered width: 1.5–2 screen pixels at the territory-entry camera distance. This resolves to 2–4 source texels on the 512×512 per-territory overlay tile.
- Base opacity: **40–55%** against the territory's diffuse surface — translucent enough that the carved relief, biome grain, and terrain color remain dominant; present enough that cell partitions are legible without active focus.
- Line color: **not a fixed hex**. The grid line is a darkening pass on local terrain — it takes its hue from the biome beneath it and darkens by a fixed relative amount (see V.3 for per-biome darkening values). This keeps the line in material family with its context and prevents it from reading as an external UI element imposed on the scene.
- No glow, no emissive treatment, no rim light on grid lines under any state.

**What the grid must NOT look like:**
- A bright luminous or semi-opaque colored overlay (reads as holographic — forbidden by art bible Section 1).
- A uniform dark rule against all terrain types (would flatten biome identity — violates Geography Has Grain).
- A dashed or dotted line (communicates "not decided" or "provisional" — the grid is a permanent fact of the territory, not a preview).

---

### V.2 Cell Highlight States

Three distinct states govern how individual cells appear within the grid overlay. All three are achieved through material property variation (color modulation, opacity shift) on the single per-territory overlay mesh — no additional draw calls. See V.5 for the batch constraint.

**Default (unselected, unreachable):**
- Cells in the default state are the invisible substrate — grid lines alone are visible. The cell interior carries no fill; terrain shows through at full fidelity.
- No cell badge, no count indicator, no hover highlight unless the player's unit is selected.
- The grid at rest is the quietest visual layer in the territory view — present but silent.

**Reachable (range preview — unit is selected, cell falls within movement budget):**
- Cell interior receives a **very low opacity warm parchment wash**: approximately `#D4C49A` (parchment warm from terrain palette) at **15–20% opacity**.
- Line weight on reachable-cell borders: unchanged. Do not embolden or brighten grid lines for reachable cells.
- The wash is a terrain-adjacent color — not faction color, not UI green. It communicates "accessible" by warmth and presence, not by affordance convention from a different visual register.
- Unreachable cells within the same territory: no fill. The contrast between washed and unwashed cells is the reachability signal.
- Cost-gradient visualization (optional, Tier 1.5): darken the parchment wash slightly for higher-cost cells (`#C4B080` approx at the same opacity). Low-cost cells lightest; high-cost cells darkest. Impassable cells carry no wash regardless.

**Selected (destination cell chosen, pending confirmation):**
- Cell interior receives a **slightly more opaque warm wash**: same parchment hue at **30–35% opacity**.
- The line weight on this cell's border increases to 2.5–3 screen pixels and the line color shifts to the active faction's secured hex at **50% opacity**. This is the single instance where faction color appears on the grid — muted (50%) to communicate "chosen but not yet committed."
- This is a pre-confirmation UI state. After the player confirms the move, the unit token moves and the cell returns to default state — the grid never carries faction color post-commitment.
- Single-selection only in MVP.

---

### V.3 Biome Visual Adaptation

The grid overlay adapts its darkening pass per biome to remain in material family with each territory type. This is not a different grid per biome — it is the same incised-channel logic with a locally-appropriate color value. The adaptation is a single uniform parameter (`grid_line_tint: Color`) passed to the territory overlay shader. Territory Entry View (#19) reads the territory's `biome` from Map Data at initialization and sets this parameter once — no per-frame recalculation.

**Per-biome grid line color:**

| Biome | BiomeType | Grid line tint | Rationale |
|---|---|---|---|
| Coastal Lowland | 0 | Warm dark umber `#6B5A3A` approx, 50% opacity | Line darkens the parchment-warm surface; same material family as aged vellum crease |
| Mountain Highland | 1 | Cool dark gray-blue `#4A5A62` approx, 45% opacity | Cooler to match stone-blue substrate; lower opacity because existing facet grain already reads as complex — adding heavy grid would create noise. (Art bible §6: mountain terrain receives 15% lower grid contrast.) |
| Plains / Steppe | 2 | Warm ochre-brown `#7A6240` approx, 50% opacity | Similar to lowland but slightly warmer; dryer character |
| Forest | 3 | Dark earth `#3A3028` approx, 40% opacity | Darkest terrain already; lower opacity to avoid grid overwhelming dense texture cluster |
| Desert | 4 | Deep sand-brown `#8A6030` approx, 50% opacity | Grid line reads as wind-scored furrow — consistent with directional grain striations of the desert surface |
| Tundra / Polar | 5 | Cool gray `#5A6268` approx, 45% opacity | Cold neutral line against cold neutral terrain; slightly less opacity because the near-featureless tundra surface needs the least line reinforcement to read as partitioned |

**Mountain note:** The 45% opacity value above already incorporates the art bible §6 15% reduction relative to the 50–55% default. Territory Entry View must not apply an additional contrast pass on mountain tiles.

**Uniform adaptation, not per-cell:** The grid line tint is a single uniform for the full territory overlay. Individual cells do not adapt to local sub-tile terrain variation — this is both a performance decision and an aesthetic one (per-cell variation would make the grid feel procedurally busy rather than deliberately surveyed).

---

### V.4 Territory Ownership State

The grid overlay's visual character changes across the three TerritoryStatus values (NEUTRAL, SECURED, CONTESTED) from Territory State System (#8). These are modulations of the base grid spec above — not new visual languages.

**NEUTRAL territory:**
The territory is unclaimed. The grid here is at its quietest — it barely announces itself.
- Base opacity: **30–40%** (lower than the standard 40–55% range). The grid is present but subdued.
- Line tint: biome-appropriate darkening per V.3, held at the lower end of each biome's opacity range.
- Cell fills: none. No range preview, no selection highlight unless a unit is inside the territory.
- Art bible alignment: a neutral territory is "unbleached linen" — the grid has been drawn on the parchment but no hand has claimed it.

**SECURED territory (active player's territory):**
This is the player's active planning surface. The grid becomes legible and purposeful.
- Base opacity: **45–55%** (full standard range, upper half preferred).
- Full range preview and selection highlight available per V.2.
- The secured grid does not display faction color on grid lines — the territory's interior already carries the faction's full pigment wash (Earned Color). The grid is neutral-tinted against that saturated ground; the faction color on the surface beneath is sufficient ownership signal.

**SECURED territory (opponent's territory — non-active view):**
Renders identically to the active player's SECURED state but without range preview capability for the current player's units.

**CONTESTED territory:**
During the within-turn contested window, something is at risk. The grid reflects active tension, not panic.
- Base opacity: **45–55%** (same as SECURED — Committed Weight: the grid does not thin or weaken under contest).
- **No pulsing fill on the grid overlay itself.** Pulsing and flicker are explicitly forbidden by art bible Section 5. The contested state's visual tension is communicated by the territory's interior desaturation (grey-brown wash per Earned Color) and cool lighting shift. The grid overlay sits on top of that desaturated ground at normal opacity.
- Optional contested indicator: if additional visual emphasis is needed, express it as a **slight cool-tinting of the grid line color** — shift the biome-appropriate tint approximately 10–15% toward a cooler temperature. This is a material property change, not motion or flicker.

---

### V.5 Performance Constraint — Single Draw Call

**The grid overlay for an entire territory must render in a single `CanvasItem` draw call.**

Under the Godot 4.6 Compatibility renderer, each `CanvasItem.draw_*` call within a single `_draw()` override is batched as one GPU call. Territory Entry View must build the complete grid — all N cell boundary lines for the territory — inside a single `_draw()` function on a single `CanvasItem` node.

- All cell outlines are accumulated into a single `PackedVector2Array` and submitted via a single `draw_polyline()` or `draw_multiline()` call.
- The reachable-cell fill (V.2, parchment wash) is submitted as a single batched call separate from the line call — two calls total if fills are present, one if not. Both remain within the same `_draw()` scope on the same `CanvasItem`.
- The selected-cell highlight is a third call if a cell is selected. **Maximum three `draw_*` calls total per `_draw()` invocation** — one for all grid lines, one for all reachable fills, one for the selected cell.
- The biome tint uniform (V.3) is passed as a `modulate` or `Color` parameter to the draw call, not as a per-cell material override.

**What this prohibits:** N individual `draw_rect()` or `draw_line()` calls per cell. Territory Entry View must build arrays of all lines and all fills before any draw call is made, then submit each array once.

**What this permits:** Multiple `draw_*` calls within one `_draw()` scope (Godot batches these). The constraint is: never spawn a separate `CanvasItem` child node per cell.

This is a hard requirement that Territory Entry View (#19) must design around from the first line of implementation — not a post-launch optimization.

---

### V.6 Audio Requirements

The Grid System has no direct audio output. All audio is the responsibility of Territory Entry View (#19) in response to player interactions it mediates. The following specifies required cues and their character — not their implementation.

**Cell hover (cursor enters a new cell while a unit is selected):**
A cue is required. Character: dry, short, period-appropriate — the feeling of a surveyor's pencil touching parchment or a navigator's divider point pressing the map. No electronic beep. No UI click. Duration: ≤80ms. Single non-looping transient. Without it, hovering across the grid feels like sliding across a featureless surface.

**Cell selection (player designates a cell as movement destination):**
A cue is required, distinctly heavier than the hover cue. Character: the weight of a decision being placed — a heavier parchment press, a wax seal beginning, a compass foot being fixed. Duration: ≤150ms. Non-looping. Distinguishes selection from hover for players not watching the screen closely (accessibility).

**Route preview commit (player confirms a multi-cell route — if route preview is present in the current tier):**
A cue is required. Character: a sequence-resolved sound — the feeling of ink completing a stroke across paper, or a rule being drawn from point to point. Not a victory sound, not a dramatic stab — a purposeful, quiet completion. Duration: ≤200ms. This is Pillar 2's weight made audible: the route is laid, the decision is made, something real just happened.

**Move confirmation:** See Unit Movement GDD (#12) — that is a game-state event owned by higher systems, not a grid-system-level event. The grid's audio responsibility ends at the route-preview-commit cue.

**Silence states (no cue required):**
- Entering Territory Entry View (grid appearing): no audio from the grid — camera transition and territory-reveal audio is a Globe View concern (#18).
- Cursor entering/leaving territory boundary: no audio.
- Range preview updating due to a unit spending a move point: no audio — this is a visual recalculation, not a player interaction.
- Grid opacity shifting between NEUTRAL/SECURED/CONTESTED states: no audio from the grid — state transition audio belongs to the territory-state event itself.

**Audio design note:** The three required cues form a graduated intensity sequence (hover → select → route-commit) from quietest to weightiest. All three must use the same material vocabulary — no hover cue from one instrument family and route-commit from another. Dry, period-appropriate, tactile. Reference: ink-and-parchment, wax, ruled brass instruments. Not wood percussion, not electronic. The hover cue must be quiet enough to hear 8–15 times across a territory without fatigue; the route-commit cue must land with enough presence to punctuate the decision.

## UI Requirements

The Grid System owns no UI components. All visual presentation of the grid is the responsibility of Territory Entry View (#19). This section specifies what UI systems downstream of Grid System must provide, and what constraints Grid System places on their implementation.

**What Territory Entry View (#19) must provide:**

| UI feature | Data source (Grid System API) | Rendering responsibility |
|---|---|---|
| Translucent grid overlay (all passable cell boundaries) | `get_all_cells()` → `center_position` per cell | Territory Entry View — single `CanvasItem`, batched draw (see Visual/Audio V.5) |
| Movement range preview (parchment wash on reachable cells) | `get_cells_within_range(origin, budget)` | Territory Entry View — second batched draw call |
| Selected-cell highlight (pre-confirmation) | `is_cell_valid(cell_id)` to confirm selection is legal before highlight | Territory Entry View — third batched draw call |
| Biome cost tooltip (if implemented) | `get_traversal_cost(cell_id)` | Territory Entry View or UI Shell — text label only; the traversal cost float is the raw data |
| Boundary clipping of the overlay to territory polygon shape | `shape_vertices` is NOT provided by Grid System at runtime | Territory Entry View reads `shape_vertices` from Map Data (#4) independently for masking — Grid System does not expose boundary geometry at runtime |

**Constraints Grid System places on UI authors:**

1. **No per-cell UI nodes.** Territory Entry View must not instantiate one node (e.g., `Sprite2D`, `Panel`, `Label`) per grid cell. All cell state must be expressed through batched drawing within a single `CanvasItem._draw()` scope. A 200-cell territory producing 200 nodes would blow through the Compatibility renderer draw-call budget and freeze on Web.

2. **No grid state polling.** Territory Entry View must not call `get_all_cells()` or `get_cells_within_range()` every frame. The cell array is immutable after generation — call once on territory entry, cache the result, and update only when the player's selection or unit position changes.

3. **No error UI.** Grid System errors are developer-facing (logged to the Godot console). No player-facing error state, no "grid failed to load" dialog, no retry prompt. If generation fails, match initialization halts before the player ever sees the territory view — the failure surface is match setup, not the territory UI.

4. **Biome cost display is UI Shell's authoring decision.** Whether traversal costs are shown to the player at all (e.g., in a cell tooltip, a legend, or not at all) is a UI design decision for UI Shell (#21) and UX design. Grid System exposes `get_traversal_cost()` to support it; whether to call it for display is downstream.

   **P4 dependency (Legible Complexity):** Grid System's P4 contribution — that players understand terrain cost *before* committing a move — is only verifiable if Territory Entry View (#19) surfaces that cost to the player in some form. If cost is never shown (no hover tooltip, no biome legend, no range-preview color gradient), the movement range preview (reachable vs. unreachable cells) is the fallback P4 signal. Territory Entry View GDD (#19) must make an explicit decision on this. See also OQ-5.

**No HUD ownership.** Grid System contributes no persistent HUD elements. The grid overlay appears only in Territory Entry View, not on the Globe View (#18) or any menu screen.

## Acceptance Criteria

**Story type:** Logic — requires BLOCKING automated unit tests in `tests/unit/grid-system/`
**Test framework:** GdUnit4
**S1 regression targets** are marked inline. These are the hard path: if any fail, a match cannot be played.

---

### AC-INIT — Initialization, State Machine, Generate/Clear Lifecycle

**H-1** [S1]
Given a freshly instantiated `SimplifiedGridProvider`,
When `is_generated()` is called before any other method,
Then it returns `false` and the provider is in `NOT_GENERATED` state.

**H-2** [S1]
Given a `GridProvider` in `NOT_GENERATED` state,
When `generate(territory_id, shape_vertices, centroid, biome)` is called with valid inputs that produce a passable cell count in [8, 256],
Then the provider transitions to `GENERATED` state, `is_generated()` returns `true`, and no error is logged.

**H-3** [S1]
Given a `GridProvider` in `GENERATED` state,
When `clear()` is called,
Then the provider transitions to `NOT_GENERATED` state, `is_generated()` returns `false`, and all cell data is discarded (subsequent `get_all_cells()` returns an empty array).

**H-4**
Given a `GridProvider` in `NOT_GENERATED` state,
When `clear()` is called,
Then the call is a no-op — no error is logged and state remains `NOT_GENERATED`.

**H-5** [S1]
Given a `GridProvider` in `NOT_GENERATED` state,
When any query method other than `is_generated()`, `is_cell_valid()`, or `get_territory_id()` is called,
Then the method returns `null` or empty array (per the method's contract), exactly one error log entry is emitted, and the provider does not crash.

**H-6**
Given a `GridProvider` in `NOT_GENERATED` state,
When `is_cell_valid(any_id)` is called,
Then it returns `false` without logging any error.

**H-7**
Given a `GridProvider` in `NOT_GENERATED` state,
When `get_territory_id()` is called,
Then it returns `""` (empty string) without logging any error.

**H-8** [S1]
Given all 5 territory `GridProvider` instances in `GENERATED` state after a successful batch generation,
When `generate()` is called again on any of them (simulating a lifecycle error),
Then the call is rejected as a no-op, one error log entry is emitted naming the `territory_id`, and the existing cell data is unchanged (per E-STATE-01).

**H-9** [S1]
Given a batch generation sequence over 5 territories,
When any single territory's `generate()` fails (degenerate polygon, count out of bounds),
Then that territory's provider remains `NOT_GENERATED`, no other territory's provider is modified, and the caller (Game Session Lifecycle) receives the failure signal to halt match initialization.

---

### AC-CELL — Cell Schema, ID Uniqueness, Biome Cost Assignment

**H-10** [S1]
Given a `GridProvider` in `GENERATED` state,
When `get_all_cells()` is called,
Then every returned `GridCell` has a `cell_id` that is unique within the returned array (no two cells share the same integer ID).

**H-11** [S1]
Given a `GridProvider` in `GENERATED` state,
When `get_all_cells()` is called,
Then every `GridCell.cell_id` is a non-negative integer (≥ 0).

**H-12** [S1]
Given a `GridProvider` generated with biome `COASTAL_LOWLAND`,
When `get_all_cells()` is called,
Then every cell's `traversal_cost` equals `1.0`.

**H-13** [S1]
Given a `GridProvider` generated with biome `MOUNTAIN_HIGHLAND`,
When `get_all_cells()` is called,
Then every cell's `traversal_cost` equals `3.0`.

**H-14**
Given a `GridProvider` generated with each of the six biome types (one test per biome),
When `get_all_cells()` is called,
Then the `traversal_cost` on all cells matches the lookup table exactly:
- `COASTAL_LOWLAND` → `1.0`
- `PLAINS_STEPPE` → `1.0`
- `FOREST` → `1.5`
- `TUNDRA_POLAR` → `2.0`
- `DESERT` → `2.5`
- `MOUNTAIN_HIGHLAND` → `3.0`

**H-15** [S1]
Given a `GridProvider` in `GENERATED` state,
When any cell's `traversal_cost` is read,
Then its value is strictly greater than `0.0` (INV-GRID-01). No passable cell may carry a zero or negative traversal cost.

**H-16**
Given a `GridProvider` in `GENERATED` state,
When `get_all_cells()` is called,
Then every `GridCell.biome` matches the `biome` argument that was passed to `generate()` (all cells in an MVP territory share the territory biome).

**H-17** [S1]
Given a `GridProvider` in `GENERATED` state,
When `get_cell(cell_id)` is called with a valid cell_id,
Then the returned `GridCell`'s fields (`cell_id`, `center_position`, `traversal_cost`, `biome`) exactly match the corresponding entry in `get_all_cells()` — there is one authoritative cell record, not a copy.

---

### AC-QUERY — Interface Method Behaviors (Happy Path + Null/Empty Returns)

**H-18** [S1]
Given a `GridProvider` in `GENERATED` state and a known valid `cell_id`,
When `get_cell(cell_id)` is called,
Then a non-null `GridCell` is returned with the correct `cell_id`.

**H-19**
Given a `GridProvider` in `GENERATED` state,
When `get_cell(cell_id)` is called with an ID that does not exist in this provider,
Then `null` is returned and no error is logged (null is the "not found" signal, not an error).

**H-20** [S1]
Given a `GridProvider` in `GENERATED` state,
When `get_all_cells()` is called,
Then the returned array contains only passable cells and its count is in [8, 256].

**H-21**
Given a `GridProvider` in `GENERATED` state and a valid `cell_id`,
When `get_adjacent_cells(cell_id)` is called,
Then the returned array contains only integer `cell_id` values that exist in the passable cell set of this provider.

**H-22**
Given a `GridProvider` in `GENERATED` state,
When `get_adjacent_cells(cell_id)` is called with an ID not in the passable set,
Then an empty array is returned.

**H-23** [S1]
Given a `GridProvider` in `GENERATED` state and a valid `cell_id`,
When `get_traversal_cost(cell_id)` is called,
Then the returned float is strictly greater than `0.0` and equals the biome cost from the lookup table.

**H-24**
Given a `GridProvider` in `GENERATED` state,
When `get_traversal_cost(cell_id)` is called with a `cell_id` that is not passable or not found,
Then `-1.0` is returned (sentinel) and no error is logged.

**H-25** [S1]
Given a `GridProvider` in `GENERATED` state and a world position known to be strictly inside a cell's area,
When `get_cell_at_position(world_position)` is called,
Then the `cell_id` of the containing cell is returned (not null).

**H-26**
Given a `GridProvider` in `GENERATED` state and a world position outside all passable cells (outside boundary, in a gap, or in an impassable zone),
When `get_cell_at_position(world_position)` is called,
Then `null` is returned.

**H-27** [S1]
Given a `GridProvider` in `GENERATED` state, a valid origin cell with sufficient neighbors, and a positive `movement_budget`,
When `get_cells_within_range(origin_cell_id, movement_budget)` is called,
Then the returned array contains all and only the cell_ids reachable from origin within cost `movement_budget`, and the origin cell itself is NOT included in the result.

**H-28**
Given a `GridProvider` in `GENERATED` state,
When `get_border_cells(neighbor_territory_id)` is called with a territory_id that is adjacent per Map Data,
Then the returned array contains `BorderCellLink` records each having non-empty `local_cell_id`, `neighbor_territory_id`, `remote_cell_id`, and a `crossing_cost > 0.0`.

**H-29** [S1]
Given a `GridProvider` in `GENERATED` state and a known valid `cell_id`,
When `is_cell_valid(cell_id)` is called,
Then `true` is returned.

**H-30**
Given a `GridProvider` in `GENERATED` state,
When `is_cell_valid(cell_id)` is called with an ID absent from the passable set,
Then `false` is returned.

**H-31**
Given a `GridProvider` in `GENERATED` state generated with `territory_id = "iberia"`,
When `get_territory_id()` is called,
Then `"iberia"` is returned exactly.

---

### AC-ADJ — Adjacency Correctness

**H-32** [S1]
Given a `GridProvider` in `GENERATED` state,
When the full adjacency graph is traversed for every cell in `get_all_cells()`,
Then for every pair (A, B) where B appears in `get_adjacent_cells(A)`, A also appears in `get_adjacent_cells(B)` — adjacency is symmetric (INV-GRID-03). Zero asymmetric pairs permitted.

**H-33** [S1]
Given a `GridProvider` in `GENERATED` state,
When `get_adjacent_cells(cell_id)` is called for every cell in the passable set,
Then no cell's own `cell_id` appears in its returned neighbor list (INV-GRID-04).

**H-34** [S1]
Given a `SimplifiedGridProvider` in `GENERATED` state (MVP square grid, `DIAGONAL_ADJACENCY_ENABLED = false`),
When any passable cell's adjacency list is inspected,
Then every neighbor is exactly one `CELL_SIZE` away in a cardinal direction (up, down, left, right) — no diagonal neighbors are present, and no neighbor is further than `CELL_SIZE` distance away.

**H-35**
Given a `GridProvider` in `GENERATED` state,
When `get_adjacent_cells(cell_id)` is called for every cell,
Then every returned neighbor `cell_id` is present in the passable set (no adjacency reference points to an excluded or impassable cell).

---

### AC-BORDER — BorderCellLink Generation, Cross-Territory Adjacency, Two-Pass Sequencing

**H-36** [S1]
Given two adjacent territories A and B (adjacent per Map Data), both in `GENERATED` state after a correct two-pass generation sequence,
When `get_border_cells("B")` is called on A's provider,
Then every `BorderCellLink.remote_cell_id` in the result exists as a passable cell in B's `GridProvider` (INV-GRID-08). No dangling remote references are present.

**H-37**
Given a `BorderCellLink` returned from `get_border_cells(neighbor_territory_id)`,
When `crossing_cost` is read,
Then it equals `remote_cell.traversal_cost × adjacency.traversal_cost_modifier` (formula F1), with `adjacency.traversal_cost_modifier` sourced from the Map Data Adjacency record between the two territories.

**H-38**
Given two adjacent territories A and B and a valid `BorderCellLink` from A → B,
When `get_border_cells("A")` is called on B's provider,
Then a corresponding `BorderCellLink` from B → A exists with the correct `local_cell_id` = the original `remote_cell_id` (border links are bidirectionally established during Pass 2).

**H-39** [S1]
Given a generation sequence where Pass 1 has completed (all territories `GENERATED` with cells and intra-territory adjacency) but Pass 2 has not yet run,
When `get_border_cells(neighbor_territory_id)` is called on any territory's provider,
Then the result is empty or reflects only Pass-2-completed data — not stale or partial cross-territory data from a single-pass generation (per E-GEN-05). Pass 2 must be complete before `get_border_cells()` is considered authoritative.

**H-40**
Given two territories that are NOT adjacent per Map Data,
When `get_border_cells(non_adjacent_territory_id)` is called,
Then an empty array is returned and no error is logged (per E-QUERY-05, E-GEN-06).

---

### AC-EDGE — Edge Case Behaviors

**H-41** [S1] *(E-GEN-01)*
Given `generate()` is called with `shape_vertices` having fewer than 3 vertices OR all vertices collinear (zero-area polygon),
When generation runs,
Then the provider remains in `NOT_GENERATED` state, one error log entry is emitted naming the `territory_id` and the failed condition, and match initialization is expected to halt.

**H-42** [S1] *(E-GEN-02)*
Given `CELL_SIZE` is set so large that every candidate cell center falls outside the territory boundary polygon (passable count = 0),
When `generate()` runs,
Then it fails the `MIN_CELLS_PER_TERRITORY` check, logs the territory_id and passable count of 0, and stays in `NOT_GENERATED`.

**H-43** [S1] *(E-GEN-03)*
Given `CELL_SIZE` is set so small that the passable cell count after boundary clipping exceeds `MAX_CELLS_PER_TERRITORY` (256),
When `generate()` runs (the full generation pass completes before the count check),
Then it fails the `MAX_CELLS_PER_TERRITORY` check, logs the territory_id and actual passable count, and stays in `NOT_GENERATED`. The check occurs AFTER generation, not before (count is real, not estimated).

**H-44** *(E-GEN-04)*
Given a concave territory polygon that produces one or more cells with zero passable cardinal neighbors after boundary clipping,
When `generate()` runs,
Then those isolated cells are silently dropped from the passable array. If the post-drop count is still ≥ `MIN_CELLS_PER_TERRITORY`, generation succeeds; if post-drop count falls below 8, generation halts and logs the failure.

**H-45** [S1] *(E-GEN-05)*
Given a batch generation sequence for 5 territories,
When Pass 1 completes (all 5 providers `GENERATED` with cells and intra-territory adjacency),
Then Pass 2 (BorderCellLink computation) may safely read any territory's passable cell array from its `GridProvider` without encountering a `NOT_GENERATED` state or null cell lookups.

**H-46** *(E-GEN-06)*
Given two territories marked adjacent in Map Data, but after boundary clipping no passable cells in either territory fall within `CELL_SIZE × 1.5` of their shared boundary edge,
When `get_border_cells(neighbor_territory_id)` is called,
Then an empty array is returned. No `BorderCellLink` records are created, and INV-GRID-08 is satisfied trivially (no dangling links).

**H-47** *(E-QUERY-01)*
Given territory A's `GridProvider` is queried with a `cell_id` that belongs to territory B's grid,
When `get_cell(cell_id)` is called on A's provider,
Then `null` is returned and no error is logged. When `get_traversal_cost(cell_id)` is called on A's provider with the same ID, `-1.0` is returned with no error logged.

**H-48** [S1] *(E-QUERY-02)*
Given a `GridProvider` in `GENERATED` state and a valid origin cell,
When `get_cells_within_range(origin_cell_id, 0.0)` is called,
Then an empty array is returned and one warning log entry is emitted. When called with a negative budget (e.g. `-1.0`), the same behavior applies. The origin cell is NOT included in either result.

**H-49** *(E-QUERY-03)*
Given two adjacent cells with `cell_id = 3` and `cell_id = 7`, sharing an edge,
When `get_cell_at_position(world_position)` is called with a point exactly on their shared edge,
Then the cell with `cell_id = 3` (lower integer) is returned — deterministically, every time this test is repeated with the same inputs.

**H-50** *(E-QUERY-04)*
Given a passable cell in territory A that is also a border cell adjacent to territory B,
When `get_adjacent_cells(that_cell_id)` is called on A's provider,
Then only intra-territory neighbors (cells within A's passable set) are returned. The remote cell in territory B does NOT appear in this result.

**H-51** [S1] *(E-STATE-01)*
Given a `GridProvider` already in `GENERATED` state with 15 passable cells,
When `generate(...)` is called a second time with different shape data,
Then the call is rejected (no-op), one error log entry is emitted naming the territory_id, and `get_all_cells()` still returns the original 15 cells unchanged.

**H-52** *(E-STATE-02)*
Given a `GridProvider` in `GENERATED` state with downstream code holding a reference to the adjacency data,
When `clear()` is called on the provider,
Then no signal or notification is emitted by the Grid System. After `clear()`, `is_generated()` returns `false`. Downstream code (Pathfinding) must detect this on its next query — documented caller responsibility, not a Grid System behavior.

**H-53** [S1] *(E-TUNING-01)*
Given any `BIOME_COST` value is set to `0.0` in the configuration,
When `generate()` is called for a territory with that biome,
Then generation halts (INV-GRID-01 fires), one error log entry is emitted naming the territory and violated invariant, and the provider remains in `NOT_GENERATED`.

---

### AC-INV — Invariant Verification

**H-54** [S1] *(INV-GRID-01)*
Given a `GridProvider` in `GENERATED` state,
When `traversal_cost` is read for every cell in `get_all_cells()`,
Then all values are strictly greater than `0.0`. The count of cells with `traversal_cost ≤ 0.0` must be zero.

**H-55** [S1] *(INV-GRID-02)*
Given a `GridProvider` in `GENERATED` state and the territory's `shape_vertices` polygon,
When `center_position` is read for every cell in `get_all_cells()`,
Then every `center_position` passes a point-in-polygon test against `shape_vertices` (center is strictly inside or on the boundary edge). Zero cells may have a center outside the polygon.

**H-56** [S1] *(INV-GRID-03)*
Given a `GridProvider` in `GENERATED` state,
When every cell in `get_all_cells()` is iterated and `get_adjacent_cells(cell_id)` is called for each,
Then for every (A → B) adjacency found, `get_adjacent_cells(B)` also contains A. The count of asymmetric pairs must be exactly zero.

**H-57** [S1] *(INV-GRID-04)*
Given a `GridProvider` in `GENERATED` state,
When `get_adjacent_cells(cell_id)` is called for every cell in the passable set,
Then no returned list contains the queried `cell_id` itself. The count of self-referential entries must be exactly zero.

**H-58** [S1] *(INV-GRID-05)*
Given a `GridProvider` in `GENERATED` state,
When `get_all_cells()` is called,
Then the array length is in the range [8, 256] inclusive.

**H-59** *(INV-GRID-06)*
Given a `GridProvider` in `GENERATED` state and a reference to a specific `GridCell`,
When any field on that cell (`cell_id`, `center_position`, `traversal_cost`, `biome`) is modified by a caller,
Then the write is silently rejected (the field value is unchanged when re-read) and one error log entry is emitted. The provider remains in `GENERATED` state with all other cells unaffected.
*(Note: GDScript 4.6 does not enforce this at the engine level; the implementation must use a guard mechanism — tested via attempted assignment followed by read-back assertion.)*

**H-60** [S1] *(INV-GRID-07)*
Given a `cell_id` for which `get_cell(cell_id)` returns `null` (absent from passable set),
When `is_cell_valid(cell_id)` is called,
Then `false` is returned. Verify the contract: `(get_cell(id) == null) == (is_cell_valid(id) == false)` for all tested IDs.

**H-61** [S1] *(INV-GRID-08)*
Given all 5 territory `GridProvider` instances in `GENERATED` state after a correct two-pass batch generation,
When every `BorderCellLink` in every territory's `get_border_cells(neighbor_id)` result is examined,
Then every `remote_cell_id` exists as a passable cell in the named `neighbor_territory_id`'s provider (`get_cell(remote_cell_id) != null` on the neighbor's provider). The count of dangling remote references must be exactly zero.

---

### AC-IMPL — Implementation Constraints

**H-62** [S1]
Given the `GridProvider` base class definition,
When the class is inspected,
Then every query method is decorated with `@abstract` (Godot 4.5+/4.6 confirmed) or has a `push_error("GridProvider: [method] not overridden")` guard in its body. The base class must not be directly instantiable and used as a functional provider.

**H-63**
Given any downstream system (Pathfinding, Unit Movement, Territory Entry View) holding a reference to a `GridProvider`,
When the concrete type is inspected at the call site,
Then the reference is typed as `GridProvider` (the abstract base), not as `SimplifiedGridProvider` or `ConformingGridProvider`. No downstream code should instantiate or type-check against a concrete implementation class.

**H-64** [S1]
Given a match initialization sequence for 5 territories,
When the grid generation batch runs,
Then all 5 `generate()` calls complete synchronously before the first gameplay frame is processed. No lazy or deferred generation occurs. After batch completion, all 5 providers report `is_generated() == true`.

**H-65**
Given a `GridProvider` in `GENERATED` state,
When `get_cell(cell_id)` is called multiple times for the same ID,
Then the returned `GridCell` references reflect the same immutable data on every call. The cell object is not re-created or re-computed on each call (generation is a one-time batch).

**H-66**
Given a `GridProvider` in `GENERATED` state,
When `get_adjacent_cells(cell_id)` is called,
Then the returned array contains only IDs belonging to cells within this provider's own territory, and the adjacency structure is backed by a dictionary keyed on `cell_id` (O(1) lookup, not a linear scan).

**H-67**
Given a `GridProvider` that has been generated and then cleared,
When `generate()` is called again with valid inputs,
Then the provider reaches `GENERATED` state cleanly, `get_all_cells()` returns the new cell set, and no stale data from the previous generation cycle leaks into the result.

**H-68** [S1]
Given a `SimplifiedGridProvider` with `CELL_SIZE = 64.0` and an Iberia-approximate bounding box (320 × 256 world units),
When generation completes,
Then the passable cell count is within the range [14, 20] (worked example from C.4.2: estimate 20 candidates, ~14–16 passable after clipping, with tolerance for shape variation). This is a smoke-level sanity check on F2.

---

### Summary

| Category | Criteria | S1 Targets |
|---|---|---|
| AC-INIT | H-1–H-9 | H-1, H-2, H-3, H-5, H-8, H-9 |
| AC-CELL | H-10–H-17 | H-10, H-11, H-12, H-13, H-15, H-17 |
| AC-QUERY | H-18–H-31 | H-18, H-20, H-23, H-25, H-27, H-29 |
| AC-ADJ | H-32–H-35 | H-32, H-33, H-34 |
| AC-BORDER | H-36–H-40 | H-36, H-39 |
| AC-EDGE | H-41–H-53 | H-41, H-42, H-43, H-45, H-48, H-51, H-53 |
| AC-INV | H-54–H-61 | H-54, H-55, H-56, H-57, H-58, H-60, H-61 |
| AC-IMPL | H-62–H-68 | H-62, H-64, H-68 |
| **Total** | **68** | **31** |

**Suggested test file organization** (`tests/unit/grid-system/`):
- `grid_state_machine_test.gd` — AC-INIT
- `grid_cell_schema_test.gd` — AC-CELL
- `grid_query_api_test.gd` — AC-QUERY
- `grid_adjacency_test.gd` — AC-ADJ + INV-GRID-03/04
- `grid_border_link_test.gd` — AC-BORDER + INV-GRID-08
- `grid_edge_cases_test.gd` — AC-EDGE
- `grid_invariants_test.gd` — AC-INV
- `grid_impl_constraints_test.gd` — AC-IMPL

All 31 S1 criteria must pass before the Grid System story can be marked Done.

## Open Questions

**OQ-1 — Cell ID Stability Across Sessions (ADR candidate)**

If Tier 2+ save/load needs to persist a unit's cell position to disk (e.g., mid-match save), `cell_id` values must be deterministic and reproducible across separate `generate()` calls with the same inputs. MVP saves no unit positions, so this is deferred — but the architectural commitment must be made before any mid-match serialization is designed. The Cell ID Stability ADR (listed in Dependencies) covers this decision.

*Decision needed before:* Tier 2 save/load design begins. Flagged in ADRs required.

**OQ-2 — `@abstract` Decorator Syntax in Godot 4.6 (Verification Required)**

The GDD specifies the `GridProvider` base class uses GDScript's `@abstract` decorator (introduced Godot 4.5). Exact syntax and enforcement behavior (does it prevent instantiation? does it enforce overrides at parse time?) must be verified against Godot 4.6 release notes before implementation begins. The fallback (`push_error` guards in method bodies) is documented in C.1 and H-62. This is a MEDIUM-risk knowledge gap — mark as verified or downgraded to fallback in the GridProvider Architecture ADR.

*Decision needed before:* GridProvider Architecture ADR is written.

**OQ-3 — CELL_SIZE Changes During Development Workflow**

Changing `CELL_SIZE` invalidates all existing `BorderCellLink` pre-computations. In production this is a non-issue (regenerated every match). During development, a designer changing `CELL_SIZE` in the project config must run a full match initialization to see effects — there is no hot-reload of grid data. This should be documented in the implementation story's developer notes, not as a design change.

*Action:* Note in implementation story. Closed here.

**OQ-4 — Diagonal Adjacency Evaluation Metric**

The Tuning Knobs section defers `DIAGONAL_ADJACENCY_ENABLED` to post-MVP playtest. Proposed trigger: evaluate after 5+ playtests if ≥3 testers independently report feeling "routed into the same path every time" for a given territory. Feel-based trigger — playtesting, not instrumentation, drives the decision.

*Action:* Add to the playtesting debrief template when that artifact is created. Not a GDD blocker.

**OQ-5 — P4 Legibility: Traversal Cost Must Be Surfaced by Territory Entry View**

Grid System's P4 (Legible Complexity) contribution — that players understand terrain cost *before* committing a move — is only verifiable if Territory Entry View (#19) surfaces traversal cost to the player. Without per-cell hover cost display, a biome legend, or equivalent legibility mechanism, Grid System provides the cost data but the player never receives it, and P4 fails for this system. Territory Entry View GDD (#19) must explicitly specify how biome traversal cost is communicated to the player. If it is not shown at all, a CD sign-off is required confirming that the movement range preview (reachable vs. unreachable cell highlight) is sufficient P4 signal without explicit numeric cost display.

*Action:* Flag as a required decision in Territory Entry View GDD (#19) authoring session. Not a Grid System blocker.

**OQ-6 — P1 Checkpoint: COASTAL and PLAINS Share Cost 1.0**

`BIOME_COST[COASTAL_LOWLAND]` and `BIOME_COST[PLAINS_STEPPE]` are both 1.0, with differentiation deferred to settlement density, income rates, and adjacency patterns in other systems (Economy #9, Settlement #15, Map Data adjacency rules). If those differentiating systems slip in scope or fail to produce meaningful strategic asymmetry between COASTAL and PLAINS territories, two of the six biomes collapse to a single strategic identity — a P1 violation (fewer distinct geographic experiences). Schedule a CD review checkpoint when the first differentiating system (Settlement #15 or Economy #9) completes its GDD, to verify that COASTAL-vs-PLAINS strategic identity is real and tested.

*Action:* Add to the GDD authoring session for Settlement (#15) or Economy (#9), whichever comes first.

**OQ-7 — FOREST Cost Without Concealment System**

`BIOME_COST[FOREST]` is 1.5 — justified by "concealment is the primary strategic value, not movement cost." Concealment requires a future Unit Visibility / Fog of War system that is not in scope at MVP or Tier 1.5. Until that system ships, FOREST territories play as "slightly slower PLAINS" with no concealment offset — strategically uninteresting relative to other biomes. Consider temporarily raising FOREST cost to 1.75–2.0 until concealment ships, then re-evaluating. Decision should be made during post-MVP Tier 2 scope planning with CD sign-off.

*Action:* Revisit FOREST cost when concealment / unit visibility system enters design. Flag for Tier 2 scope planning session.

**OQ-8 — Grid Re-render on Territory Re-entry**

When a player exits and re-enters Territory Entry View for the same territory, the cell array is already `GENERATED` — Territory Entry View should re-render from cached cell data without calling `generate()`. Territory Entry View's GDD (#19) must explicitly document that it caches the cell array reference at territory entry and invalidates it only on `clear()` or match reset.

*Action:* Flag for Territory Entry View GDD (#19) authoring session.

---

*ADRs required before implementation (summary):*
1. **GridProvider Architecture ADR** — abstract base class vs. duck-typed; singleton vs. per-territory instances; ownership pattern (autoload, factory, injected reference)
2. **Grid Generation Pass Sequencing ADR** — how Game Session Lifecycle orders two-pass generation (E-GEN-05); explicit `finalize_borders()` call vs. implicit second loop
3. **Cell ID Stability ADR** — whether cell_ids must be deterministic across sessions (Tier 2+ concern; MVP does not require this)
