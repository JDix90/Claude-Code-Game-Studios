# Map Data System

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-04-28
> **Author**: game-designer (orchestrator) + specialist agents
> **Last Updated**: 2026-04-28
> **Implements Pillar**: Pillar 1 (Geography Is Strategy) — provides the board itself; supports Pillar 4 (Legible Complexity) by providing schema other systems read state from

## Summary

The Map Data System is the Foundation-tier data layer that defines the world: territories, their adjacency, capital status, and terrain biome. It is read by 15+ downstream systems and never modified at runtime — the data is loaded at match start and remains a stable reference until the match ends. Without Map Data, no other system has a board to operate on.

> **Quick reference** — Layer: `Foundation` · Priority: `MVP` · Key deps: `None (Foundation)`

## Overview

Empire Globe's Map Data System is a read-only Foundation system that holds every piece of static, structural information about the game world: which territories exist, which territories border which others, which territories are capitals at the start of a match, and what terrain biome each territory carries. It does not hold *runtime* state (ownership, units present, contested status) — that lives in the Territory State System (#8) which reads its schema from Map Data. The system is loaded once at match start from a static asset and exposes typed query methods to consumers (e.g., "get all territories adjacent to N", "is this a capital?", "what biome does this territory have?").

Players never interact with Map Data directly. They see its outputs: the 5 hand-authored real-world named regions in MVP (e.g., "Iberia," "Anatolia") rather than abstract grid cells, the adjacency that determines which borders units can cross, and the terrain biome that drives the visual identity (parchment lowlands vs. stone-blue mountains per the Carved Empire art bible). The system exists because every other gameplay, AI, and rendering system needs a stable schema to read from — designing 15+ systems against ad-hoc data structures would create cascading inconsistencies.

The schema is **forward-compatible with Tier 3's real geography pipeline (#29)**: when GeoJSON-derived shapes replace hand-authored ones, only the *territory shape data* changes — territory IDs, adjacency, capital flags, and biomes remain in the same fields. This was a deliberate design constraint surfaced during TD-SYSTEM-BOUNDARY review and is the single most important architectural property of the MVP-tier schema.

## Player Fantasy

The patient architect's foresight only works if the board rewards reading it. Borders, biomes, and capitals have to mean the same thing to the player every time they look — a mountain is always a mountain, Iberia is always Iberia, this border is always *that* border. The Map Data System's job is to make the world **trustworthy as a strategic surface**: stable enough that a plan made on turn 3 still holds on turn 30, legible enough that *"I'll come in through the north"* is a thought a player can actually have.

This fantasy is **indirect**. Players never engage with Map Data; they engage with what its stability enables. When a player commits ten minutes to building a defensive cluster around a chokepoint, they are trusting that the chokepoint *exists* and *will exist* for the duration of the match. When they read the globe and decide "the Carpathians are my eastern wall," they are trusting that the adjacency graph reflects what they see. Map Data's success is measured by what *doesn't* happen: territory IDs don't shift, adjacencies don't surprise, biomes don't contradict the visual — the world holds still while the player thinks. Every direct fantasy in this game (ownership, conquest, route-planning) sits on top of this stability.

## Detailed Design

### Core Rules

**Entity Inventory.** Map Data owns three entity types: `Territory`, `Adjacency`, and the `BiomeType` enumeration. All three are loaded once at match start and treated as immutable for the lifetime of the session.

#### BiomeType Enum (closed set)

Aligned with Art Bible §6 biome vocabulary. The Real Geography Pipeline (#29) maps GeoJSON climate zones onto this enum at Tier 3 — it does NOT extend it. Any future biome additions require a schema version bump and an ADR.

| Value | Name | Art Bible Material Read | Strategic Implication |
|---|---|---|---|
| `0` | `COASTAL_LOWLAND` | Smooth polished vellum, parchment-warm | Buildable, accessible, traversable |
| `1` | `MOUNTAIN_HIGHLAND` | Rough broken facets, stone-blue | Resistant; narrow valley corridors = chokepoints |
| `2` | `PLAINS_STEPPE` | Fine matte even, raw linen | Fast, exposed, contested |
| `3` | `FOREST` | Dense uneven cluster, dark green-brown | Concealing |
| `4` | `DESERT` | Smooth with directional grain striations | Costly, isolating |
| `5` | `TUNDRA_POLAR` | Flat near-uniform, cold blue-white | Marginal, harsh |

#### Territory Entity

Each `Territory` represents a discrete named region. It is the atomic unit of ownership, control, and geography.

| Field | Type | Range / Valid Values | Required | Description |
|---|---|---|---|---|
| `id` | `String` | snake_case, 1–32 chars (e.g. `"iberia"`) | Yes | **Stable string identifier**. Never reused or reassigned. Anchor for all cross-system references. Forward-compatible across the Tier 3 GeoJSON swap. |
| `name` | `String` | 1–64 UTF-8 chars | Yes | Human-readable display name (e.g., "Iberia"). Shown in Globe View tooltips. |
| `biome` | `BiomeType` | 0–5 (enum) | Yes | Terrain class. Drives Grid System tile weights and Globe View visual identity. |
| `is_capital` | `bool` | `true` / `false` | Yes | If `true`, this territory is a player's capital at match start. Capital conquest of this territory eliminates that player. |
| `starting_settlement_tier` | `int` | 0–3 | Yes | Settlement size present at match start. `0` = no settlement, `1` = Village, `2` = Town Hall, `3` = City. *(Variant axis — capturable / non-capturable / capital — is owned by Settlement System #15, not Map Data.)* |
| `shape_vertices` | `Array[Vector2]` | ≥3 points, wound clockwise | Yes | Simplified polygon defining the territory boundary on the globe surface. **Replaced wholesale by System #29 — no other fields change.** |
| `centroid` | `Vector2` | Derived from `shape_vertices` | Yes | Pre-computed center point. Used by Globe View for label placement and by Grid System as the grid origin. Recomputed if shape is replaced. |
| `neighbor_ids` | `Array[String]` | 1–N valid territory IDs; no self-reference | Yes | Denormalized read cache of adjacent territory IDs (mirrors Adjacency table; both must be consistent — see invariants). Provides O(1) neighbor lookup. |

#### Adjacency Entity

Stored as a flat undirected edge table. Each edge appears once. The `neighbor_ids` list on each Territory is a denormalized read cache derived from this table; both must remain consistent.

| Field | Type | Range / Valid Values | Required | Description |
|---|---|---|---|---|
| `territory_a_id` | `String` | Valid territory ID | Yes | Lexicographically lower-ID endpoint (enforced: `territory_a_id < territory_b_id`) — prevents duplicate edges. |
| `territory_b_id` | `String` | Valid territory ID | Yes | Lexicographically higher-ID endpoint. |
| `is_coastal` | `bool` | `true` / `false` | Yes | `true` if this border is a sea crossing. Reserved for Tier 2 naval mechanics — no runtime effect at MVP, but must be authored now to avoid schema breaks later. |
| `traversal_cost_modifier` | `float` | 0.5–3.0 | Yes | Scalar applied to base movement cost for crossing this border. `1.0` = neutral; `2.0` default for highland-lowland transitions. Read by Pathfinding (#11). |

#### MVP Territory Roster (5 hand-authored regions)

| ID | Name | Biome | Capital? | Tier | Rationale |
|---|---|---|---|---|---|
| `iberia` | Iberia | `COASTAL_LOWLAND` | no | 2 (Town Hall) | Atlantic-facing peninsula. Distinct shape, isolated by Pyrenees — clean adjacency boundary. Western anchor. |
| `gaul` | Gaul | `PLAINS_STEPPE` | no | 1 (Village) | Central connector. High adjacency count → natural strategic hub. Plains read = high-movement corridor. |
| `scandinavia` | Scandinavia | `TUNDRA_POLAR` | **yes** | 3 (City) | Northern peninsula. Capital here rewards expansion into a harsh biome. Few natural neighbors = defensible but isolated. |
| `anatolia` | Anatolia | `MOUNTAIN_HIGHLAND` | no | 2 (Town Hall) | Crossroads between west and Persia. Highland chokepoint. Critical adjacency node mid-game. |
| `egypt` | Egypt | `DESERT` | **yes** | 3 (City) | Southern anchor. Isolated by desert (low adjacency). Capital here under Anatolia pressure is a recurring strategic narrative. |

`FOREST` biome is unused at MVP; available when the roster expands at Tier 2. *(`strategic_weight` field deliberately omitted — out of scope per CD-SYSTEMS no-weighted-score-victory decision.)*

#### Schema Invariants (validated at load time; halt-on-failure)

| # | Invariant |
|---|---|
| I-1 | Every territory ID in `neighbor_ids` must exist in the territory table. |
| I-2 | The adjacency table and `neighbor_ids` on each territory must be mutually consistent: if A lists B, an edge `(A,B)` or `(B,A)` must exist. |
| I-3 | No territory is its own neighbor (own `id` must not appear in `neighbor_ids`). |
| I-4 | Every territory has at least one neighbor (no isolated territories). |
| I-5 | The `BiomeType` value on every territory is within the closed enum range (0–5). |
| I-6 | At match start, the number of capital territories equals the number of player start positions (MVP 2-player: exactly 2 capitals). *(Match-config validation, not schema.)* |
| I-7 | No two adjacency edges share the same `(territory_a_id, territory_b_id)` pair (deduplicated). |
| I-8 | Every territory's `shape_vertices` contains at least 3 points. |
| I-9 | `territory_a_id < territory_b_id` (lexicographic) on every adjacency edge (normalization for deduplication). |

#### Loading Rules

1. Load raw map data from source (file format TBD in ADR — `.tres` Resource vs. JSON vs. typed Dictionary; engine-programmer flagged the tradeoffs)
2. Run all invariant checks (I-1 through I-9). Halt on any failure with a descriptive error naming the failing invariant.
3. Derive and cache `centroid` for each territory from `shape_vertices`.
4. Build the adjacency index (keyed on territory ID) for O(1) neighbor lookup.
5. Pre-build any other derived structures (e.g., reverse adjacency for fast incoming-edge queries).
6. Mark dataset immutable. No system may write after this point.

Map data is **never serialized into save games** — always reloaded from source at match start.

### States and Transitions

The Map Data System has exactly two states. There is no intermediate or error-recovery state — a failed load aborts match initialization entirely.

| State | Description |
|---|---|
| `NOT_LOADED` | Initial state. No data in memory. All query methods return `null` or empty (defensive returns; do not crash) and emit error logs if called. |
| `LOADED` | Data has passed all invariant checks and is resident in memory. All query methods available. Data is immutable. |

| From | Event | Condition | To | Side Effects |
|---|---|---|---|---|
| `NOT_LOADED` | `load_map(source)` | Source found AND all invariants pass | `LOADED` | Centroids derived, adjacency index built, dataset marked immutable |
| `NOT_LOADED` | `load_map(source)` | Source missing OR any invariant fails | `NOT_LOADED` (unchanged) | Error emitted with invariant ID; match load aborted |
| `LOADED` | Match end / session reset | Always | `NOT_LOADED` | All map data cleared from memory |
| `LOADED` | Any write attempt | Always | `LOADED` (unchanged) | Defensive guard: error logged; write silently rejected. Should never occur in valid code paths. |

**Design note on immutability**: The `LOADED → LOADED` write-rejection is a defensive guard, not an expected code path. Systems are expected to treat Map Data as a read-only service by convention. The guard exists because a write from a misbehaving system could silently corrupt the adjacency graph for all consumers; the guard makes failure loud and traceable. System #29 (Real Geography Pipeline) is the only system that ever replaces shape geometry, and it does so during the `NOT_LOADED` phase by preprocessing the source file *before* `load_map()` is called.

### Interactions with Other Systems

Map Data is a **read-only data provider**. Query method names below are design-level; implementation signatures (return types, error handling, null behavior) belong in an ADR.

| Consumer | Data Read | Query Methods | Notes |
|---|---|---|---|
| **Territory State (#8)** | All territory IDs, `is_capital`, `starting_settlement_tier` | `get_all_territory_ids()` → `Array[String]`; `get_territory(id)` | Reads roster once at init to allocate ownership tracking. Cached thereafter. |
| **Grid System (#10)** | `shape_vertices`, `centroid`, `biome` per territory | `get_territory(id)` | Called once per territory during grid generation. Biome → tile type weights. Centroid → grid origin. |
| **Pathfinding (#11)** | `neighbor_ids`, `traversal_cost_modifier` | `get_neighbors(id)`; `get_adjacency(a_id, b_id)` | Builds its own graph at startup; bakes `traversal_cost_modifier` into edge weights. At MVP, pathfinding is territory-graph-level (not tile-level). |
| **Settlement System (#15)** | `starting_settlement_tier`, `is_capital` per territory | `get_territory(id)` | Reads at match start to spawn starting structures. Maps tier (size) and capital flag onto its own variant scheme (Town Hall / Capturable / Capital Marker per art bible §6). |
| **Win Condition Tracker (#16)** | `is_capital`, total territory count | `get_all_territory_ids()`; `get_territory(id)` | Reads capital flags + count once at match start to establish win thresholds. Capital IDs cached in tracker. |
| **Globe View Rendering (#18)** | `shape_vertices`, `centroid`, `name`, `biome` per territory | `get_territory(id)`; `get_all_territory_ids()` | Reads geometry + biome for mesh + visual identity. `name` for label placement. Visual *state* (ownership color, contested overlay) comes from Territory State (#8), not Map Data. |
| **Real Geography Pipeline (#29, T3)** | Writes to source file BEFORE `load_map()` is called | (no runtime query — operates offline on source) | Replaces `shape_vertices` and recomputes `centroid` only. All other fields unchanged. **Forward-compatibility anchor: `id` is stable across this swap.** |

#### Forward-Compatibility Guarantee

The `territory_id` string is the **stable anchor** across all systems and across the T3 geometry upgrade. No system stores a reference to shape geometry directly — they store territory IDs and re-query (or cache on their own terms). When System #29 replaces shape data, only Grid System (#10) and Globe View (#18) regenerate their derived data. All other systems are unaffected because they don't consume `shape_vertices`.

#### Query API Surface (Design-Level)

| Method | Arguments | Returns | Available In State |
|---|---|---|---|
| `get_territory(id)` | `String` | `Territory` or `null` | `LOADED` only |
| `get_all_territory_ids()` | none | `Array[String]` | `LOADED` only |
| `get_neighbors(id)` | `String` | `Array[String]` | `LOADED` only |
| `get_adjacency(a_id, b_id)` | two `String` | `Adjacency` or `null` | `LOADED` only |
| `get_all_adjacencies()` | none | `Array[Adjacency]` | `LOADED` only |
| `is_loaded()` | none | `bool` | both states |
| `get_territory_count()` | none | `int` | `LOADED` only |

All methods called in `NOT_LOADED` state (except `is_loaded`) return `null` or empty array and emit an error log entry. They do not crash — defensive returns let consumers check `is_loaded()` before querying without risking unhandled exceptions.

#### Implementation flags (→ ADR territory)

The following implementation choices are **out of scope for this GDD** and belong in an ADR before #4 is built:

- Storage format: `.tres` Resource subclass with `@export` typed arrays vs. JSON (designer-friendly, requires manual validation) vs. typed Dictionary (runtime only, no on-disk persistence) — engine-programmer flagged tradeoffs.
- Web export: bundled `.pck` (MVP — 5 territories trivially fits) vs. streamed (Tier 3 — real-geo polygons can reach several MB).
- Hot-reload during development: `.tres` Resources hot-reload automatically; JSON requires a dev-only file watcher.
- Static typing: Resource subclass with `@export` fields gives compile-time checks + inspector editing; typed Dictionaries are faster to prototype but accumulate silent schema drift.
- Adjacency lookup is the **hottest single operation** in the game — must be O(1) (e.g., `Dictionary[String, Array[String]]` keyed by territory ID).
- Godot 4.6 knowledge gap: `FileAccess` return-type changes (4.4+ now nullable), `JSON.parse_string()` API revisions, `ResourceLoader` threading model in Web export — verify against `docs/engine-reference/godot/` before implementation.

#### Forward-flag for Settlement System (#15) GDD

The Settlement System GDD will need to reconcile **two orthogonal axes** introduced here:
- **Variant axis** (capturability): Town Hall non-capturable / Capturable Settlement / Capital Marker (per art bible §6)
- **Tier axis** (development): 0=none / 1=Village / 2=Town Hall / 3=City (introduced in this GDD's `starting_settlement_tier`)

Currently the schema reads as: a Town Hall (variant) at tier 2 (Town Hall size). The naming overlap is awkward — Settlement System GDD will need to clarify whether "Town Hall" refers to a size, a capturability rule, or both, and how Village and City variants map onto the capturable / non-capturable / capital axis.

## Formulas

The Map Data System is primarily a data-and-state container — most of its work is structural (load, validate, expose queries) rather than computational. Two derived values require explicit formulas.

### F1. Polygon Centroid (label / grid origin point)

The `centroid` field on each `Territory` is derived from its `shape_vertices` at load time. For MVP 5 hand-authored regions (simple, near-convex polygons), the **simple arithmetic mean of vertices** is sufficient and computationally trivial.

`centroid = (Σ vertex_i) / N`

**Variables:**

| Variable | Symbol | Type | Range | Description |
|----------|--------|------|-------|-------------|
| `vertex_i` | v_i | `Vector2` | (-∞, +∞) per axis (Godot world-space) | The i-th vertex in `shape_vertices` |
| `N` | N | int | ≥ 3 (per invariant I-8) | Total vertex count |

**Output Range**: within the bounding box of `shape_vertices`. Always inside the polygon when convex; may fall outside for highly concave shapes (e.g., a U-shape).

**Example** (Iberia simplified to a 4-vertex quadrilateral at world coordinates `(-30, 20)`, `(-10, 20)`, `(-10, 40)`, `(-30, 40)`):

`centroid = ((-30 + -10 + -10 + -30)/4, (20 + 20 + 40 + 40)/4) = (-20, 30)`

**Forward-compatibility note**: At Tier 3 (real geography), GeoJSON-derived shapes may have many more vertices and may be concave (e.g., Norway's coastline). The simple-mean will then produce centroids outside the polygon. **At Tier 3 this formula MUST be replaced with the area-weighted centroid below** — known scheduled upgrade, not an MVP concern.

**Area-weighted centroid (Tier 3 replacement, documented for forward planning):**

```
A = (1/2) · Σᵢ ( xᵢ · yᵢ₊₁  −  xᵢ₊₁ · yᵢ )
centroid_x = (1 / (6A)) · Σᵢ ( (xᵢ + xᵢ₊₁) · (xᵢ · yᵢ₊₁ − xᵢ₊₁ · yᵢ) )
centroid_y = (1 / (6A)) · Σᵢ ( (yᵢ + yᵢ₊₁) · (xᵢ · yᵢ₊₁ − xᵢ₊₁ · yᵢ) )
```

Output range (area-weighted): always inside a simple (non-self-intersecting) polygon, regardless of concavity.

**Edge case**: if `N < 3` the polygon is invalid (caught by invariant I-8 at load time; centroid is never computed for invalid territories).

### F2. Total Match Capital Count (validation)

Used by load-time invariant I-6:

`capital_count = count(territories where is_capital == true)`

**Variables:**

| Variable | Type | Range | Description |
|---|---|---|---|
| `territories` | `Array[Territory]` | length ≥ 1 | Full territory roster from current map source |
| `capital_count` | int | ≥ 0 | Count of capitals in the roster |

**Output Range**: 0 to `len(territories)` theoretical; for valid MVP maps must equal player count (2 for hot-seat 2P).

**Validation**: if `capital_count != player_count`, halt match load (invariant I-6 fails).

### Absent formulas (intentional)

- **Adjacency cost**: `traversal_cost_modifier` is a *stored* per-edge value (0.5–3.0 range), not computed here. Pathfinding (#11) consumes it as an input to its own cost formula.
- **Neighbor lookup**: O(1) dictionary lookup, not a formula. Returns stored data.
- **Territory area**: not currently stored or computed. If a downstream system needs area (e.g., a weighted-territory victory variant — currently out of scope), the area-weighted centroid formula's intermediate `A` term can be exposed.

## Edge Cases

Edge cases are grouped by failure category. All load-time errors name the failing invariant, the offending territory ID, and the exact invalid value in the emitted error message.

---

### Load-Time Data Errors (halt match initialization)

**E-1 — Missing required field.**
If a territory in the source file is missing any required field (e.g., `biome` absent), halt match load immediately with a message identifying the missing field and the territory ID. Never substitute default values — silent substitution masks authoring errors that would corrupt downstream systems.

**E-2 — Degenerate polygon (fewer than 3 vertices).**
If `shape_vertices` contains fewer than 3 points, invariant I-8 fires. Halt load naming the offending territory. Centroid is never computed. The territory is not added to the roster.

**E-3 — Zero-area polygon (all vertices collinear).**
If all vertices in `shape_vertices` are collinear, the shape has zero area. The arithmetic-mean centroid still produces a mathematically valid `Vector2` (a point on the line), but the territory boundary is visually degenerate and will render as a line or point on the globe. Treat as a load error — halt with a clear message. Do not silently produce a zero-area territory; Globe View and Grid System would receive a non-renderable shape.

**E-4 — Unknown biome value.**
If the source file contains an unrecognised biome value (e.g., JSON string `"JUNGLE"` or an out-of-range integer `6`), invariant I-5 fires. Halt load naming the offending territory and the unrecognised value; log the valid range (0–5 / `COASTAL_LOWLAND`–`TUNDRA_POLAR`).

**E-5 — Self-loop adjacency.**
If an Adjacency edge has `territory_a_id == territory_b_id`, invariant I-3 fires. Halt load naming the self-referential territory. A territory cannot be adjacent to itself; this represents an authoring error.

**E-6 — Zero or negative traversal cost modifier.**
If `traversal_cost_modifier` on any Adjacency edge is ≤ 0, halt load naming the offending edge. The valid range is 0.5–3.0 (exclusive of zero). A zero cost modifier would let Pathfinding produce infinite loops or division-by-zero costs; this must not reach runtime.

**E-7 — Duplicate adjacency edge.**
If two Adjacency entries share the same `(territory_a_id, territory_b_id)` pair (after lex-normalisation), invariant I-7 fires. Halt load naming both duplicate entries. The adjacency index would otherwise overwrite one edge silently, masking the authoring error.

**E-8 — Neighbor cache desync: neighbor_ids lists a missing edge.**
If territory A's `neighbor_ids` lists B but the Adjacency table contains no edge `(A,B)` or `(B,A)`, invariant I-2 fires. Halt load naming the territory ID and the missing edge. Never silently accept a desync between the cache and the edge table.

**E-9 — Neighbor cache desync: adjacency edge has no reciprocal neighbor_ids entry.**
If the Adjacency edge `(A,B)` exists but B's `neighbor_ids` does not include A (or vice versa), invariant I-2 fires. Detected during forward sweep: for every adjacency edge, verify both endpoints list each other. Halt load naming the inconsistency.

**E-10 — Zero capitals.**
If `capital_count == 0` for the loaded map, invariant I-6 fires. Halt load. A match with no capitals has no target for the Capital Conquest win condition; match load is aborted.

---

### Load-Time Design Warnings (non-fatal, logged)

**E-11 — Near-duplicate vertices.**
If two vertices in `shape_vertices` are closer than 0.001 world units, the shape was likely authored in error. Emit a non-fatal warning naming the territory and the vertex pair; continue load. If deduplication of the near-duplicate vertices would reduce the count below 3, escalate to invariant I-8 failure (halt).

**E-12 — CCW winding (clockwise required).**
If `shape_vertices` is wound counter-clockwise (detected via signed area: negative area = CCW), the mesh rendered on the globe will have inverted normals. Emit a non-fatal warning, auto-correct by reversing the vertex array in memory, and continue load. This is a recoverable authoring error; do not halt.

**E-13 — All territories are capitals.**
If every territory in the roster is a capital, the map is schema-valid if `capital_count == player_count` (invariant I-6 passes). Emit a non-fatal design warning: "Warning: all territories are capitals — no non-capital territories exist on this map." Do not halt; this is a valid (if extreme) map configuration.

**E-14 — Capital at settlement tier 0.**
If a territory has `is_capital = true` and `starting_settlement_tier = 0` (no settlement), the schema is valid — Map Data makes no assumption about what structures capitals require. The Settlement System (#15) is responsible for interpreting the capital flag and tier combination and mapping it onto its variant scheme. Emit a non-fatal design note at load time to assist debugging.

---

### Runtime Behaviour Edges

**E-15 — Query called in NOT_LOADED state.**
If any query method (except `is_loaded()`) is called while the system is in `NOT_LOADED` state, return `null` or an empty array immediately and emit an error log entry. Do not crash. Callers are expected to check `is_loaded()` before querying; this is a programming error in the caller, not a data error — make it loud but recoverable.

**E-16 — Stale cached Territory object reference.**
If a downstream system holds a direct object reference to a Territory that was valid during a match, and the match ends (system transitions to `NOT_LOADED`), that reference points to an invalidated object. Systems must not hold long-lived Territory object references across the match lifecycle. Enforce by setting an `_is_valid` flag on all Territory objects during the `NOT_LOADED` transition; every property access checks the flag and returns a safe error value if invalid. All cross-system storage of territory identity must use the ID string (`String`) and re-query via `get_territory(id)` per event — not store the object.

---

### Forward-Compatibility Edge Cases

**E-17 — Visual adjacency mismatch after Tier 3 geometry upgrade.**
When System #29 (Real Geography Pipeline) replaces `shape_vertices` with real GeoJSON-derived geometry, rendered territory shapes may appear to share a border on screen for territories that are not in the Adjacency table (e.g., territories separated by a narrow sea strait). The adjacency table is the sole authoritative source of game connectivity. Globe View must never infer adjacency from shape geometry proximity. Visual proximity on the globe does not imply game adjacency — document this explicitly in the Globe View GDD (#18) and the Real Geography Pipeline GDD (#29).

## Dependencies

### Upstream Dependencies

**None.** Map Data is a Foundation-layer system — the terminal root of the dependency graph. It has no runtime dependencies on other game systems. Its only input is the **static source asset** (the hand-authored territory data file — format TBD in ADR). That file is an authoring artifact, not a game system.

---

### Downstream Dependents

Every system below must reference Map Data in its own Dependencies section.

| # | System | What It Reads | Query Methods |
|---|---|---|---|
| #1 | Game Session | Territory roster for match initialization | `get_all_territory_ids()`, `get_territory_count()` |
| #8 | Territory State | All IDs, `is_capital`, `starting_settlement_tier` | `get_all_territory_ids()`, `get_territory(id)` |
| #10 | Grid System | `shape_vertices`, `centroid`, `biome` | `get_territory(id)`, `get_all_territory_ids()` |
| #11 | Pathfinding | `neighbor_ids`, `traversal_cost_modifier` | `get_neighbors(id)`, `get_adjacency(a_id, b_id)` |
| #12 | Unit Movement | Territory adjacency (via Pathfinding or direct) | `get_neighbors(id)` — or via #11; Unit Movement GDD must clarify |
| #13 | Territory Claiming | Neighbor list for legal claiming checks | `get_neighbors(id)` |
| #14 | Combat System | Territory ID as context for combat resolution | `get_territory(id)` |
| #15 | Settlement System | `starting_settlement_tier`, `is_capital` to spawn starting structures | `get_territory(id)` |
| #16 | Win Condition Tracker | `is_capital`, total territory count for threshold setup | `get_all_territory_ids()`, `get_territory(id)` |
| #18 | Globe View Rendering | `shape_vertices`, `centroid`, `name`, `biome` | `get_territory(id)`, `get_all_territory_ids()` |
| #19 | Territory Entry View | Territory name for labels; adjacent territory IDs for grid loading on mount *(G-9b)* | `get_territory(id)`, `get_neighbors(id)` |
| #20 | Camera Control | Centroid as camera focus target | `get_territory(id)` |
| #21 | UI Shell | `name` for HUD labels and modal confirmation text | `get_territory(id)` |
| #29 | Real Geography Pipeline (T3) | Replaces `shape_vertices` + recomputes `centroid` in source before `load_map()` — no runtime query | Offline pre-processor |
| #30 | Geography-Conforming Grid Gen (T3) | `shape_vertices` as input for conforming grid generation | `get_territory(id)` |

---

### External Dependencies

| Dependency | Type | Constraint |
|---|---|---|
| **Art Bible** (`design/art/art-bible.md`) | Design constraint | BiomeType enum is locked to the 6 biomes defined in Art Bible §6. Adding a new biome requires an art bible update AND a schema version bump with an ADR. |
| **Static map source asset** | Authoring artifact | Format TBD in ADR. Authored by the design team; committed to version control. Never generated at runtime. |
| **Godot 4.6 FileAccess API** | Engine API | Load pipeline reads the source asset via FileAccess. Post-4.4 nullable return-type changes must be verified against `docs/engine-reference/godot/` before implementation. |

---

### Note on #8 Territory State

Territory State is a *consumer* of Map Data, not a dependency of it. The two systems share territory IDs as a foreign key. The stability guarantee on territory `id` strings is what keeps this relationship clean — if IDs were mutable, both systems would break simultaneously.

## Tuning Knobs

Seven knobs, grouped by author role. Hard invariants I-1 through I-9 are excluded. BiomeType enum values are excluded (locked to the Art Bible).

---

### Map Author Knobs (per-entity, authored in the source data file)

**TK-1 — `traversal_cost_modifier` per border**
Default: `1.0` (neutral land border) | Safe range: `0.5 – 3.0` | Increment: `0.25`

Primary lever for expressing geographic difficulty on a given border crossing. `0.5` = faster than baseline (e.g., a road ford). `3.0` = very slow (e.g., a mountain pass or sea strait). Pathfinding and Movement systems consume this value directly — values outside the 0.5–3.0 range risk breaking AI movement budget assumptions or making borders effectively impassable. *(Tier 3 note: safe range unchanged; the authoring process moves from hand-edited data file to a GeoJSON property field on each border feature.)*

**TK-2 — `is_coastal` per border**
Default: `false` | Safe range: `{true, false}`

Marks a shared border as a sea crossing rather than a land border. Downstream naval access and amphibious movement gates read this flag. Incorrect authoring (marking a land border `true` or a sea crossing `false`) creates movement legality bugs. At MVP, authors manually verify each border against globe geometry — low-risk at 5 territories. *(Tier 3 note: should be auto-derived from GeoJSON coastline layer; the authored value becomes an override.)*

**TK-3 — `starting_settlement_tier` per territory**
Default: `0` (no settlement) | Safe range: `0 – 3`

Sets a territory's economic starting strength at match start. The sum across all territories controls total early-game output. Both MVP capitals (scandinavia, egypt) should be equal tier (`3`) to avoid first-turn asymmetry unless asymmetric starts are an intentional design goal. *(Tier 3 note: at 40+ territories, this distribution becomes a primary balance lever; track in a balance spreadsheet.)*

---

### Designer / Map Scope Knobs (system-level constants; change only with cross-system coordination)

**TK-4 — `MIN_TERRITORY_COUNT`**
Default: `5` (MVP) | Safe range: `4 – ~120`

Minimum territory roster size for a valid map; enforced at load time. Below 4, territory-% win condition rounding produces unplayable results. Above ~120, Web memory budget for the adjacency matrix and per-territory vertex arrays comes under pressure. **Do not change without coordinating with Movement (#12) and Win Condition (#16) systems.**

**TK-7 — `CAPITAL_TERRITORY_COUNT`**
Default: `2` (one per player, MVP 2-player) | Safe range: `1 – (player count)`

The number of `is_capital: true` territories the validator expects in the loaded map. If the authored map has fewer, load halts (invariant I-6 failure). Win Condition (#16) caches capital IDs from this count — a mismatch between this constant and authored data produces silent win-condition bugs. *(Tier 3 note: set to player count for the scenario; a 4-player map requires 4 capitals.)*

---

### Developer / Technical Knobs (affect load-time behavior; not gameplay-visible)

**TK-5 — `MAX_VERTICES_PER_SHAPE`**
Default: `64` | Safe range: `12 – 128`

Hard cap on `shape_vertices` length per territory. At 64 vertices, 80 territories × 64 verts = 5,120 Vector2 values — well within Web memory budget. Below 12, territory shapes lose geographic identity. Above 128, Compatibility renderer batch limits and Web memory ceiling come under pressure, especially once the territory saturation shader runs per polygon per frame. Authors hand-crafting MVP shapes should stay at 16–32 vertices; the ceiling is a load-time guard, not an authoring target. *(Tier 3 note: may need to rise to 256 for accurate GeoJSON coastlines — only after Web draw-call budget is validated at that vertex count.)*

**TK-6 — `NEAR_DUPLICATE_VERTEX_WARN_DISTANCE`**
Default: `0.001` (normalized UV space) | Safe range: `0.0001 – 0.01`

During `load_map()`, vertices closer than this distance trigger a non-fatal authoring warning (see E-11). Set too tight (< 0.0001), the warning fires on intentionally fine coastal detail. Set too loose (> 0.01), genuinely degenerate vertex data passes silently. This does not affect gameplay — only the robustness of the load-time data audit. *(Tier 3 note: may need to shift to a world-space meter value rather than normalized UV space once the coordinate system is finalized.)*

---

### Values That Are NOT Tuning Knobs

- **BiomeType enum values** — locked to the Art Bible. Adding a biome requires an art bible update and a schema version bump.
- **Adjacency lex-ordering rule (`territory_a_id < territory_b_id`)** — schema invariant I-9; relaxing it breaks the deduplication guarantee and every downstream edge-lookup.
- **Centroid derivation method** — derived geometrically at load time; not authored. Changing the algorithm (e.g., area-weighted vs. arithmetic mean) is an engineering decision requiring an ADR.
- **Mid-match reload** — the system is immutable after `load_map()`. Allowing mid-match reload requires a new architecture decision, not a tuning parameter change.

---

| Role | Knobs |
|---|---|
| Map author (per-entity values) | TK-1, TK-2, TK-3 |
| Designer / map scope (system constants) | TK-4, TK-7 |
| Developer / technical (load-time behavior) | TK-5, TK-6 |

## Visual/Audio Requirements

*Not applicable.* Map Data is a Foundation-layer data system. It produces no visual output and generates no audio events directly. Its data is consumed by Globe View Rendering (#18) and Territory Entry View (#19), which own the visual presentation layer.

## UI Requirements

*Not applicable.* Map Data exposes no UI surface. Territory names and biome identity displayed in the HUD and confirmation modals are sourced here by UI Shell (#21), which owns the display layer.

## Cross-References

- **Art Bible** (`design/art/art-bible.md`) §6 — BiomeType enum vocabulary and visual identity per biome
- **Systems Index** (`design/gdd/systems-index.md`) — System #4, priority MVP, Foundation layer
- **Settlement System forward-flag** — see Section C "Interactions" note: Settlement GDD (#15) must reconcile the Variant axis (capturable / non-capturable / capital marker) with the Tier axis (0–3) introduced here
- **Globe View GDD (#18) and Real Geography Pipeline GDD (#29)** — must include the AC-19 forward-compatibility guarantee and the E-17 visual adjacency non-inference rule

## Acceptance Criteria

**Classification**: Logic story (state machine, schema validation, query API). All criteria below require automated unit tests in `tests/unit/map-data/map_data_system_test.gd` before this story can be marked Done. Blocking gate — no exceptions.

---

### Load Path

**AC-1**: Given a valid 5-territory data source with all fields present and all 9 invariants satisfied, when `load_map(source)` is called, then `is_loaded()` returns `true`, `get_territory_count()` returns `5`, and no error is emitted to the log.

**AC-2**: Given a valid data source, when `load_map(source)` completes, then `get_territory("scandinavia").is_capital` is `true`, `get_territory("egypt").is_capital` is `true`, and `get_territory("gaul").is_capital` is `false` — verifying the MVP capital roster.

**AC-3**: Given a valid data source where `iberia` has 4 known vertices, when `load_map(source)` completes, then `get_territory("iberia").centroid` equals the arithmetic mean of those 4 vertices within floating-point epsilon of 0.0001 — verifying formula F1.

---

### Invariant Failures (each must halt load and emit the invariant ID in the error message)

**AC-4 (I-1)**: Given `iberia.neighbor_ids` contains `"britain"` which does not exist in the territory table, when `load_map(source)` is called, then `is_loaded()` returns `false`, the error log contains `"I-1"` and `"iberia"`, and no territories are accessible via query.

**AC-5 (I-2)**: Given `gaul.neighbor_ids` lists `"iberia"` but no adjacency edge `(gaul, iberia)` or `(iberia, gaul)` exists, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-2"`.

**AC-6 (I-3)**: Given an adjacency edge has `territory_a_id == territory_b_id == "gaul"`, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-3"` and `"gaul"`.

**AC-7 (I-4)**: Given `egypt` has an empty `neighbor_ids` array and no adjacency edges, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-4"` and `"egypt"`.

**AC-8 (I-5)**: Given `anatolia.biome` is `6` (out of 0–5 range), when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-5"` and `"anatolia"`.

**AC-9 (I-6)**: Given only one territory has `is_capital = true` but `CAPITAL_TERRITORY_COUNT` is `2`, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-6"`.

**AC-10 (I-7)**: Given two adjacency entries both define `(territory_a_id: "gaul", territory_b_id: "iberia")`, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-7"`.

**AC-11 (I-8)**: Given `gaul.shape_vertices` contains exactly 2 points, when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-8"` and `"gaul"`.

**AC-12 (I-9)**: Given an adjacency edge has `territory_a_id: "iberia"` and `territory_b_id: "egypt"` (`"iberia" > "egypt"` lexicographically — wrong order), when `load_map(source)` is called, then `is_loaded()` returns `false` and the error log contains `"I-9"`.

---

### Query API Correctness

**AC-13**: Given `LOADED` state with the MVP dataset, when `get_neighbors("gaul")` is called, then it returns an array containing `"iberia"`, `"scandinavia"`, and `"anatolia"` in any order with no duplicates — and `get_adjacency("gaul", "iberia")` returns an `Adjacency` object with `is_coastal = false`.

**AC-14**: Given `NOT_LOADED` state, when any query method except `is_loaded()` is called, then each returns `null` or empty array, exactly one error log entry is emitted per call, and no unhandled exception or crash occurs.

---

### Immutability Guard

**AC-15**: Given `LOADED` state, when an external caller attempts to assign a value to a territory field (e.g., `gaul.biome`), then the write is silently rejected, one error is logged, and a subsequent `get_territory("gaul").biome` still returns the original value.

---

### State Machine Transitions

**AC-16**: Given `LOADED` state, when match-end reset is called, then `is_loaded()` returns `false`, `get_territory("gaul")` returns `null`, and `get_territory_count()` returns `0` — clean `NOT_LOADED` with no residual data.

---

### Authoring Warning Behaviors

**AC-17 (CCW winding)**: Given `iberia.shape_vertices` is wound counter-clockwise, when `load_map(source)` is called, then: (a) `is_loaded()` returns `true`, (b) the log contains a warning referencing `"iberia"` and CCW winding, and (c) `get_territory("iberia").shape_vertices` is the reverse of the authored array — auto-correction confirmed.

**AC-18 (near-duplicate vertex)**: Given two adjacent vertices in `scandinavia.shape_vertices` are `0.0005` world units apart (below the 0.001 threshold), when `load_map(source)` is called, then: (a) `is_loaded()` returns `true`, and (b) the log contains a warning naming `"scandinavia"` and the near-duplicate vertex pair.

---

### Forward-Compatibility

**AC-19**: Given a successful load, when only `shape_vertices` and `centroid` are replaced in the source and `load_map(source)` is called on a fresh `NOT_LOADED` instance, then `get_territory("gaul")` returns identical values for `.id`, `.biome`, `.is_capital`, `.starting_settlement_tier`, and `.neighbor_ids` as the original load.

---

*Additional test cases required beyond this list (not covered by the 9 numbered invariants): collinear-vertex halt (E-3) and zero/negative traversal cost halt (E-6). Add to `tests/unit/map-data/map_data_system_test.gd`.*

## Open Questions

*None at this time.* All provisional assumptions from dependency GDDs have been resolved or flagged as forward-flags to the appropriate downstream GDD (Settlement System #15, Globe View #18, Real Geography Pipeline #29). The storage format (`.tres` vs. JSON vs. typed Dictionary) and Web bundling strategy remain open — these are ADR territory, not GDD territory, and are documented as such in Section C.
