# Territory Entry View

> **Status**: Complete — CD-GDD-ALIGN CONCERNS (5 fixes applied) 2026-05-03
> **Author**: User + Agents (game-designer, systems-designer, ux-designer, godot-specialist)
> **Last Updated**: 2026-05-03
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 2 (Every Strategic Move Has Weight), Pillar 3 (Patience Is Rewarded — indirectly served via TEV-9 deliberation moment and TEV-10 claim accumulation rule), Pillar 4 (Legible Complexity), Pillar 5 (Ownership Feels Real)
>
> **CD-GDD-ALIGN (CD-GDD-ALIGN)**: CONCERNS (accepted) 2026-05-03 — 2 blocking fixes + 3 non-blocking recommendations applied; see CD watch items below.

## Overview

Territory Entry View is the primary gameplay action screen of Empire Globe — the zoomed-in view that activates when a player clicks a territory in GLOBE_OVERVIEW. It is simultaneously a UI composition layer (receives `territory_entry_entered(territory_id)` from Globe View Rendering, mounts a 2D CanvasLayer over the 3D globe scene, unmounts on `territory_entry_exited()`) and the central action interface where players read the strategic landscape and commit to decisions.

Technically: when Territory Entry View activates for a given territory, it requests the cell grid from Grid System (#10) for the selected territory and all of its directly adjacent neighbor territories. These cells are projected from 3D globe positions to 2D screen coordinates via `Camera3D.unproject_position()` and rendered as a translucent polygon overlay on the CanvasLayer. Over this grid, Territory Entry View renders unit tokens at their current cells, responds to player hover to display path previews (read-only queries from Unit Movement #12), accepts click input to issue move orders, displays territory name labels (from Map Data #4), and shows the Claim action when claim conditions are satisfied (from Territory Claiming #13). A back button returns the player to GLOBE_OVERVIEW.

For the player: the grid overlay blooming across the territory's carved surface is the moment where geography becomes a decision space. MOUNTAIN cells cost more. RIVER edges are impassable. The chokepoint at the pass is exactly one cell wide. The border with the enemy's territory is right there — the path preview shows how many seconds the crossing takes. Every piece of information the player needs to commit to a move is present and legible. Territory Entry View is where Pillar 1 (Geography Is Strategy) becomes tactically actionable, and where Pillar 2 (Every Strategic Move Has Weight) is felt in real time as the player watches a unit spend seconds crossing difficult terrain they chose deliberately.

## Player Fantasy

You click into Iberia and the globe unfolds.

A grid of cells blooms across the carved coastline — surveyors' marks drawn fresh in ink across stone. The Pyrenees become a wall of costly cells. The Ebro valley opens as pale, fast ground. The narrow pass at Roncesvalles is exactly one cell wide. The land has not changed; it has only revealed how it can be crossed. This is the moment where geography stops being scenery and becomes strategy: you can see, now, how this particular place fights.

Your units are standing on your land. You can see the enemy's edge three cells to the east. The grid gives you the precise vocabulary of what lies between you and them: two plains cells, then a forest, then their border. The neighbouring territories frame the view at the edges — their colours bleeding to the seam where your pigment meets theirs — not abstractions on a map, but adjacencies in the present tense.

Then you hover a destination. The ground answers. A route lights up cell by cell with the time it will cost: twelve seconds across the plain, twenty-two through the forest. You are listening to the terrain tell you what it will charge before you commit. When you click — when the order is live and the unit begins crossing that ground — the decision has weight because the land already told you exactly what it would cost, and you chose anyway. The path preview is not a UI. It is the cartographer's reasoning made visible one moment before the general acts.

This is what Territory Entry View is for: the map made you think before it let you move.

## Detailed Design

### Core Rules

**Activation and Grid Loading**

**TEV-1 — Activation on `territory_entry_entered`**: On receiving `territory_entry_entered(territory_id)` from Globe View Rendering (#18), Territory Entry View:
1. Calls `MapData.get_neighbors(territory_id)` → builds `_visible_territory_ids: Array[String]` (focal + all direct neighbors)
2. For each ID in `_visible_territory_ids`, calls `GridProvider.get_cells_for_territory(id)` → builds full cell array
3. Projects all cell center positions from 3D globe coordinates to 2D screen coordinates via `Camera3D.unproject_position()` — one call per cell
4. Mounts CanvasLayer and renders the translucent cell polygon overlay
5. Queries all units currently in visible territories; populates `_tracked_units: Dictionary[unit_id, token_node]`
6. Subscribes to `unit_cell_entered` and `unit_territory_entered` for all tracked units
7. Transitions to IDLE state

**TEV-2 — Deactivation on `territory_entry_exited`**: On receiving `territory_entry_exited()` from GVR: unmount CanvasLayer, disconnect all signal subscriptions, clear `_tracked_units`, transition to INACTIVE.

**Grid and Cell Overlay**

**TEV-3 — Grid covers all visible territories**: The translucent cell overlay is rendered for every cell in every visible territory (focal + all direct borders). Cells are colored by terrain type using the established cost-tier palette from Grid System (#10): PLAINS (lightest), COASTAL, FOREST, MOUNTAIN (darkest), with RIVER-border gaps rendered as blank seams for impassable adjacency boundaries.

**Ownership signal via border-frame halo**: Faction pigment is not duplicated in cell fills (Globe View Rendering owns the global pigment). Instead, each territory's cell area is bounded by a soft faction-pigment halo: the ownership color is applied at full opacity at the territory perimeter and fades to transparent ~3 cells inward, so terrain coding dominates the interior while the edge clearly reads as "your land" (or opponent's). Adjacent territory pigment already bleeds to the shared seam (per the Player Fantasy "their colours bleeding to the seam where your pigment meets theirs") — the halo continues this bleed inward. The halo is rendered as a CanvasGroup modulate or a per-cell alpha taper; implementation details belong to the ADR for this system.

**TEV-4 — Territory name label**: The focal territory's name string (from `MapData.get_territory_name(territory_id)`) is rendered as a label in the upper-center of the CanvasLayer. Border territory names are not displayed in MVP.

**Unit Tokens**

**TEV-5 — Enemy units always visible (MVP scope)**: All units in visible territories — both factions — are rendered as tokens. Enemy tokens receive `mouse_filter = IGNORE` (display-only, not selectable). Friendly tokens are selectable. No fog-of-war is introduced in MVP — hiding enemy units requires a dedicated Visibility System and is explicitly deferred to a post-MVP design pass. Full information at TEV scale serves Pillar 4 (Legible Complexity: players always see the strategic situation) and allows Pillar 3 (Patience Is Rewarded: informed waiting is a viable strategy). This is an MVP scope decision, not a permanent architectural commitment.

**TEV-6 — Unit tracking**: TEV maintains `_tracked_units: Dictionary[unit_id, token_node]`. On `unit_cell_entered(unit_id, cell_id)`: if `unit_id ∈ _tracked_units`, update token's projected screen position via `Camera3D.unproject_position()`. On `unit_territory_entered(unit_id, new_territory_id, faction_id)`: if `new_territory_id ∈ _visible_territory_ids` and unit not yet tracked, add token and begin tracking; if `new_territory_id ∉ _visible_territory_ids`, remove token and stop tracking.

**Unit Selection and Move Orders**

**TEV-7 — Single unit selection**: Left-clicking a friendly unit token selects it. Only one unit selected at a time (MVP — multi-select is Tier 2). Selection visual: highlight ring + brief scale pulse on selection frame. Clicking an enemy token: no response. Selection clears on: Escape key, left-click on empty space (no unit, no cell target), or when a move order is issued.

**TEV-8 — Path preview on hover**: With a unit selected, hovering any visible cell triggers a read-only query: `UnitMovement.get_preview_path(unit_id, dest_cell_id) → {cell_ids: Array, estimated_time_secs: float}`. Returned cells are highlighted as the proposed route. Estimated time renders as a small label near the destination cell. If the destination is unreachable (impassable terrain, river border gap), the cursor shows a blocked indicator and the time label shows "--". No order is issued on hover.

**TEV-9 — Move order**: With a unit selected, left-clicking a destination cell in any visible territory issues the order: `UnitMovement.issue_move_order(unit_id, dest_cell_id)`. Selection clears immediately (returns to IDLE). No confirmation modal. Cross-territory moves are valid — downstream systems (Territory Claiming #13, Combat #14) handle the consequences of the border crossing event.

**Claim Button**

**TEV-10 — Claim button visibility**: TEV computes claim eligibility: focal territory status = NEUTRAL AND the player's tracked unit count in the focal territory ≥ 2 (MIN_UNITS_TO_CLAIM from Territory Claiming #13). When both conditions are true, the Claim button renders at bottom-center (above Back button). When either condition fails, the button disappears immediately. Not dismissable by the player.

**TEV-11 — Claim button routes to Territory Claiming**: Clicking the Claim button emits `claim_action_requested(territory_id)` to Territory Claiming (#13). TEV does not own or execute the claim — it only renders the affordance and routes the press.

**TEV-12 — CONTESTED focal territory**: When the focal territory is CONTESTED, the Claim button is hidden. Both factions' unit tokens render in their respective faction pigment colors. No additional overlay or warning UI in MVP — visible enemy tokens communicate the situation. TEV updates in real time when `ownership_changed` fires.

**Camera and Navigation**

**TEV-13 — Back button**: Back button is rendered at bottom-left of the CanvasLayer. Clicking it emits `territory_entry_close_requested()` to Globe View Rendering, which begins the return arc-lift. TEV unmounts when `territory_entry_exited()` is received.

**TEV-14 — Direct bordering territory switch**: Clicking the **name label** of a bordering territory pivots the focal territory without returning to the globe. TEV emits `territory_entry_requested(new_territory_id)` to GVR. GVR emits `territory_entry_exited()` (TEV unmounts), arcs to the new territory centroid, then emits `territory_entry_entered(new_territory_id)` (TEV mounts for the new territory). The player sees one smooth arc, not a full globe return. *(Requires G-9 addendum: GVR must handle `territory_entry_requested` while in TERRITORY_ENTRY state.)*

**Touch Forward-Compatibility Constraints (MVP)**

**TEV-15 — 44×44px minimum targets**: All interactive elements (unit tokens, cell tap areas, Claim button, Back button) must present a ≥44×44px interaction area in screen space. Cells below this threshold at the current camera distance are a map data / grid density concern — flag to Map Data (#4) if encountered.

**TEV-16 — No hover-only affordances**: Path preview must work via selection state + cursor position. Empty-space click is the primary cancel path (maps to tap-outside on touch). No right-click interactions exist in TEV.

### States and Transitions

| State | Description | Entry Condition | Valid Exits |
|-------|-------------|-----------------|-------------|
| `INACTIVE` | TEV unmounted; CanvasLayer absent; no subscriptions | Scene initialized; or `territory_entry_exited()` received | `territory_entry_entered(territory_id)` → IDLE |
| `IDLE` | TEV mounted; grid, tokens, labels live; no unit selected | Initialization complete after mount | Click friendly unit → UNIT_SELECTED; Back button → INACTIVE; bordering territory click → INACTIVE (direct switch); `territory_entry_exited()` → INACTIVE |
| `UNIT_SELECTED` | One unit selected; path preview active on hover | Click friendly unit token in IDLE | Move order issued → IDLE; Escape / empty-space click → IDLE; click different friendly unit → UNIT_SELECTED (switch) |

**`_is_transitioning: bool`** — Set `true` when a camera arc is in progress (direct switch or back-out). Not a separate state. While `true`, all player input in TEV is blocked. Reset when `territory_entry_entered` (new mount) or unmount completes.

### Interactions with Other Systems

| System | Interface | Direction | TEV Behavior |
|--------|-----------|-----------|-------------|
| Globe View Rendering (#18) | `territory_entry_entered(territory_id: int)` | → TEV | Mount CanvasLayer; load grid + tokens; → IDLE |
| Globe View Rendering (#18) | `territory_entry_exited()` | → TEV | Unmount; clear subscriptions; → INACTIVE |
| Globe View Rendering (#18) | `territory_entry_requested(new_territory_id: int)` | TEV → | Emitted by TEV on direct bordering territory switch (G-9 addendum: GVR handles this from TERRITORY_ENTRY state) |
| Globe View Rendering (#18) | `territory_entry_close_requested()` | TEV → | Emitted on Back button press; GVR begins return arc-lift |
| Map Data (#4) | `get_neighbors(territory_id) → Array[String]` | TEV calls | Discover neighbor IDs at mount; G-9b confirmed — API already present in Map Data #4 |
| Map Data (#4) | `get_territory(territory_id) → Territory` | TEV calls | Read `.name` property for focal territory name label |
| Grid System (#10) | `get_cells_for_territory(territory_id) → Array[CellData]` | TEV calls | Load cell data for focal + all neighbor territories |
| Unit Movement (#12) | `unit_cell_entered(unit_id, cell_id)` | → TEV (tracked only) | Update live token position for tracked units |
| Unit Movement (#12) | `unit_territory_entered(unit_id, territory_id, faction_id)` | → TEV | Add/remove units from `_tracked_units` |
| Unit Movement (#12) | `get_preview_path(unit_id, dest_cell_id)` | TEV calls | Path preview on hover (read-only query) |
| Unit Movement (#12) | `issue_move_order(unit_id, dest_cell_id)` | TEV calls | Confirmed move order on destination click |
| Territory State (#8) | `ownership_changed(territory_id, faction_id, status)` | → TEV | Recompute Claim button eligibility; hide if focal territory → CONTESTED |
| Territory Claiming (#13) | `claim_action_requested(territory_id: String)` | TEV → | Emitted on Claim button press; Territory Claiming executes the claim |

## Formulas

**F-TEV-1 — Cell center screen projection**

```gdscript
screen_pos = get_viewport().get_camera_3d().unproject_position(cell_center_world_pos)
```

| Variable | Definition | Notes |
|----------|------------|-------|
| `cell_center_world_pos` | 3D world position of a cell's center on the globe surface | Provided by `GridProvider.get_cells_for_territory()` as `CellData.world_position: Vector3` |
| `screen_pos` | 2D screen-space coordinate for rendering the cell polygon/token | Updated once per frame for units in motion; recalculated for all cells if the camera moves |
| `Camera3D.unproject_position()` | Godot built-in: projects a world Vector3 to a viewport Vector2 | Called once per cell on mount; once per `unit_cell_entered` event for moving tokens |

Called `N_cells × N_territories` times on mount (one-time cost). Called once per `unit_cell_entered` event during play.

---

**F-TEV-2 — Claim button eligibility**

```
show_claim_button = (focal_status == NEUTRAL) AND (player_unit_count_in_focal >= MIN_UNITS_TO_CLAIM)
```

| Variable | Definition | Source |
|----------|------------|--------|
| `focal_status` | Current status of the focal territory | Territory State (#8) — updated via `ownership_changed` signal |
| `player_unit_count_in_focal` | Count of local player's friendly units in the focal territory | TEV tracks via `_tracked_units` filtered by focal territory + player faction |
| `MIN_UNITS_TO_CLAIM` | Minimum units required to trigger a claim | 2 (from Territory Claiming #13) |
| `show_claim_button` | Bool — whether the Claim button is visible | Re-evaluated on every `unit_territory_entered` and `ownership_changed` event |

Evaluated reactively on event, not polled per frame.

---

**F-TEV-3 — Minimum touch target size validation**

```
target_screen_size_px >= MIN_TOUCH_TARGET_PX
```

| Variable | Definition | Value |
|----------|------------|-------|
| `target_screen_size_px` | The largest dimension of the element's hit area in screen pixels | Measured at runtime at the current camera zoom |
| `MIN_TOUCH_TARGET_PX` | Minimum interactive element size for touch accessibility | 44px (Apple HIG / Material Design standard) |

Applied to: unit token hit areas, cell click areas, Claim button, Back button. If any element falls below threshold at MVP camera distance, its logical hit area is expanded beyond its visual bounds via an enlarged collision shape.

---

**F-TEV-4 — Path preview traversal time (delegated to Unit Movement #12)**

```
estimated_time_secs = Σ (cell.traversal_cost_modifier / unit.movement_speed)
```
*(for each cell in the preview path)*

| Variable | Definition | Source |
|----------|------------|--------|
| `cell.traversal_cost_modifier` | Terrain cost multiplier per cell in the path | Grid System (#10) |
| `unit.movement_speed` | Unit type's movement speed in cells/second | Unit Type Data (#3) |
| `estimated_time_secs` | Total estimated traversal time for the previewed path | Pre-computed by `UnitMovement.get_preview_path()` — TEV displays the result, does not compute it |

TEV receives this value from Unit Movement and renders it as a label. The formula is owned by Unit Movement (#12); documented here for display context only.

## Edge Cases

**E-TEV-1 — Unit exits the visible territory set while TEV is active**: A unit moves into a territory outside `_visible_territory_ids`. `unit_territory_entered` fires with the new territory outside the visible set. TEV removes the token and stops tracking that unit. If this was the last player unit in the focal territory, the Claim button disappears immediately (F-TEV-2 recomputes to false).

**E-TEV-2 — Enemy unit enters a visible territory while TEV is active**: `unit_territory_entered` fires for an enemy unit. TEV adds a display-only token at the unit's current cell, in enemy faction color. Token is not selectable (`mouse_filter = IGNORE`).

**E-TEV-3 — Focal territory becomes CONTESTED while TEV is active**: Enemy units enter the focal territory mid-view. `ownership_changed(focal_id, enemy_faction_id, CONTESTED)` fires. Claim button hides immediately (status ≠ NEUTRAL). Enemy unit tokens already appear from E-TEV-2. No view transition — TEV stays active. Player can still issue orders.

**E-TEV-4 — Focal territory SECURED by the opponent**: Opponent claims the focal territory. GVR's ink-flood animation plays on the globe mesh. TEV: the cell grid overlay is unchanged (ownership coloring is GVR's responsibility). Claim button remains hidden. TEV continues — the player is still in the view looking at territory they just lost.

**E-TEV-5 — Selected unit exits the visible territory before an order is issued**: Unit A is selected (UNIT_SELECTED). Before the player clicks a destination, Unit A executes a prior order and moves out of the visible set. Token is removed. TEV deselects (returns to IDLE), path preview clears. No order is issued for that selection.

**E-TEV-6 — `victory_achieved` while TEV is mounted**: GVR receives `victory_achieved`, applies VICTORY mood, and emits `territory_entry_exited()`. TEV receives it and unmounts normally (TEV-2). The Victory Screen renders on top. TEV requires no special victory handling.

**E-TEV-7 — Back button pressed while a unit is in motion**: Back triggers `territory_entry_close_requested()` and TEV unmounts. Ongoing unit movement is NOT cancelled — Unit Movement continues executing the live order. GVR shows the unit's position via territory state changes. No TEV interaction is needed to sustain a live move order.

**E-TEV-8 — Direct territory switch while a unit is selected**: Player has Unit A selected. Player clicks a bordering territory. TEV deselects Unit A (path preview clears, state → IDLE) before emitting `territory_entry_requested(new_territory_id)`. No move order is issued. Unit A continues any prior orders. New TEV mount begins from IDLE.

**E-TEV-9 — `Camera3D.unproject_position()` returns off-screen coordinates**: Back-face globe cells may project outside viewport bounds. TEV clips: any projected cell center outside `[0, viewport_width] × [0, viewport_height]` is not rendered and not made interactive. Focal territory cells should be fully in-frame at the arc-lift camera position; bordering territory cells at oblique angles may partially clip — this is expected.

**E-TEV-10 — Focal territory has no adjacent neighbors**: `MapData.get_neighbors()` returns an empty array (hypothetical isolated territory). TEV loads only the focal territory's cells. View shows just the focal territory. All behavior is unaffected. Valid — not an error condition.

## Dependencies

### Upstream Dependencies (what TEV requires)

| System | What TEV Requires | Status | Notes |
|--------|-------------------|--------|-------|
| Globe View Rendering (#18) | `territory_entry_entered(territory_id)` and `territory_entry_exited()` signals; routing of `territory_entry_close_requested()` and `territory_entry_requested(id)` back to GVR | GDD complete | **G-9a addendum required** — GVR must handle `territory_entry_requested` from TERRITORY_ENTRY state, not only from GLOBE_OVERVIEW |
| Map Data (#4) | `get_neighbors(territory_id: String) → Array[String]` to know which territories to load; `get_territory(territory_id) → Territory` for `.name` labels | GDD complete | **G-9b resolved** — `get_neighbors()` confirmed present in Map Data API surface; Map Data #4 downstream table updated to note TEV usage |
| Grid System (#10) | `get_cells_for_territory(territory_id) → Array[CellData]` abstract interface; each CellData provides a world-space position for `Camera3D.unproject_position()` | GDD complete | Abstract interface — Tier 2 → Tier 3 upgrade from 2D CanvasLayer to 3D grid mesh will be transparent to TEV if the interface contract is respected |
| Unit Movement (#12) | `unit_cell_entered(unit_id, cell_id)`, `unit_territory_entered(unit_id, territory_id)` signals; `get_preview_path(unit_id, target_cell_id) → PathPreview` query; `issue_move_order(unit_id, target_cell_id)` command | GDD complete | TEV is display + command surface only — movement logic is owned by Unit Movement |
| Territory State (#8) | `ownership_changed(territory_id, faction_id, status)` signal for reactive Claim button visibility and enemy token rendering | GDD complete | |
| Territory Claiming (#13) | `MIN_UNITS_TO_CLAIM = 2` constant for claim button eligibility formula (F-TEV-2); routing of `claim_action_requested(territory_id)` to Territory Claiming | GDD complete | |

### Downstream Dependents (what depends on TEV)

| System | What It Expects from TEV | Status |
|--------|--------------------------|--------|
| Camera Control (#20) | TEV may in Tier 2 expose a zoom-level or camera-arc callback interface for Camera Control to extend. MVP: no dependency. | Not Started (Tier 2) |

### G-9 Addendum — BLOCKING Pre-conditions for TEV

Two addenda are required in upstream GDDs before TEV can be implemented:

**G-9a (Globe View Rendering #18)**: GVR's state machine currently handles `territory_entry_requested(new_territory_id)` only from GLOBE_OVERVIEW state. TEV emits this signal from within an active TERRITORY_ENTRY view (direct territory switch — TEV-14). GVR must add a rule: when in TERRITORY_ENTRY state, receiving `territory_entry_requested` must trigger exit (arc-lift back, emit `territory_entry_exited()`), then a fresh arc-descend to the new territory (emit `territory_entry_entered(new_id)`).

**G-9b (Map Data #4) — RESOLVED**: TEV depends on `MapData.get_neighbors(territory_id: String) → Array[String]` to determine which neighboring territories to load at mount (TEV-1). Map Data #4 GDD confirms `get_neighbors(id)` is present in the Query API Surface table (Section C). Map Data's downstream table has been updated to note TEV's `get_neighbors()` usage. No API change required.

## Tuning Knobs

All values are exported GDScript constants on the `TerritoryEntryView` root node (or a dedicated `TEVConfig` resource). Values outside the safe range may produce visual artifacts or break gameplay legibility — the governing constraint is noted per knob.

| ID | Constant | Default | Safe Range | Gameplay Aspect |
|----|----------|---------|------------|-----------------|
| TK-TEV-1 | `TEV_GRID_OPACITY` | `0.55` | `0.30–0.80` | Translucency of the cell polygon overlay. Lower values preserve globe art and faction pigment; higher values improve cell boundary legibility. Below 0.30, cell boundaries become indistinct against the globe texture; above 0.80, faction pigment is obscured and the territorial colour reading is lost. |
| TK-TEV-2 | `TEV_MOUNT_DURATION` | `0.35` | `0.20–0.60` | Duration (seconds) of the grid bloom animation on TEV activation. Controls perceived responsiveness vs. cinematic quality. Below 0.20s the bloom reads as an instantaneous glitch with no visual signal; above 0.60s it feels sluggish when a player makes rapid consecutive territory-entry decisions. |
| TK-TEV-3 | `TEV_PATH_PREVIEW_OPACITY` | `0.75` | `0.50–1.00` | Opacity of highlighted path cells during unit hover preview. Must remain visually distinct from TK-TEV-1 (the base grid opacity) — the difference between the two values is the visual signal. At 0.75 vs. 0.55 base, path cells read clearly. **Constraint**: if TK-TEV-1 is raised, raise this proportionally to maintain a contrast gap of ≥ 0.15. |
| TK-TEV-4 | `TEV_TOKEN_PULSE_SCALE` | `1.15` | `1.05–1.30` | Peak scale multiplier applied to a unit token at the apex of its selection pulse. At 1.15, the selected token is clearly distinguished from idle neighbours. Below 1.05 the pulse is imperceptible. Above 1.30 the token appears to "pop" aggressively, drawing the eye away from the path preview the player is simultaneously reading. |
| TK-TEV-5 | `TEV_TOKEN_PULSE_DURATION` | `0.18` | `0.10–0.40` | Duration (seconds) of the selection pulse animation (TK-TEV-4). Below 0.10s the feedback reads as a flicker rather than a confirmation; above 0.40s the loop between "I clicked" and "I see it selected" feels laggy. Adjust together with TK-TEV-4 — a larger pulse scale benefits from a slightly longer duration to feel deliberate rather than violent. |

**Constraint note**: TK-TEV-3 must always exceed TK-TEV-1 by at least 0.15. This invariant should be enforced as an `assert` in the exported variable setter in production code.

## Visual/Audio Requirements

### Visual Requirements

| ID | Element | Specification |
|----|---------|---------------|
| VR-TEV-1 | **Cell polygon overlay** | Translucent polygon per visible cell, rendered on CanvasLayer. Opacity = TK-TEV-1 (`TEV_GRID_OPACITY`, default 0.55). Cell fill color may be tinted by terrain type (PLAIN: none; FOREST: green-grey shift; MOUNTAIN: cooler grey; RIVER: blue-grey edge tint; COAST: pale blue wash). Cell outline in the faction pigment color for owned cells; neutral cells use the art bible's neutral line weight. |
| VR-TEV-2 | **Unit tokens** | Circular token per tracked unit, rendered at the unit's current cell center. Token fill = faction primary color; token border = faction accent. Token diameter = 24px base (scaled to meet the 44px touch target at the current camera zoom per F-TEV-3). Selected token animates from 1.0× to TK-TEV-4 scale and returns; pulse duration = TK-TEV-5. Enemy tokens render at same size with `mouse_filter = IGNORE`. |
| VR-TEV-3 | **Path preview highlight** | Highlighted cells along the hovered path at TK-TEV-3 opacity (`TEV_PATH_PREVIEW_OPACITY`, default 0.75). Final destination cell uses a slightly brighter edge ring to indicate endpoint. A movement-cost label (seconds as integer, e.g., "~12s") is rendered above the destination cell in the art bible's HUD typeface. Preview clears immediately on deselect or cell-exit. |
| VR-TEV-4 | **Territory name labels** | Text label at territory center-of-mass projection. Focal territory: full type weight, white, 16px base. Bordering territories: reduced weight, 60% opacity, 12px base. Labels do not render if the projected center is outside the viewport. |
| VR-TEV-5 | **Claim button** | Large, visually prominent button; appears below the territory name label only when F-TEV-2 is satisfied. Uses the art bible's primary action color. Label: "Claim [Territory Name]". Disappears immediately when claim conditions are no longer met. Minimum hit area: 44×44px (F-TEV-3). |
| VR-TEV-6 | **Back button** | Persistent while TEV is mounted. Fixed screen position (bottom-left). Label: "← Back to Globe". Minimum hit area: 44×44px (F-TEV-3). |
| VR-TEV-7 | **Grid bloom animation** | On mount, cell polygons fade in from 0.0 opacity to TK-TEV-1 over TK-TEV-2 (`TEV_MOUNT_DURATION`, default 0.35s). On unmount (back button or exit signal), reverse fade-out over TK-TEV-2. The effect mimics surveyors' grid lines blooming onto the surface — aligns with the Player Fantasy's "ink drawn fresh" language. |

### Audio Requirements

TEV does not directly play audio. All sound is emitted via signals for the Audio System to consume.

| Sound Event | TEV Trigger | Audio Owner | Notes |
|-------------|-------------|-------------|-------|
| Grid mount bloom | TEV activates (TEV-1) | Audio System | Ambient paper-unfurl or cartographic whoosh; single play |
| Grid unmount | `territory_entry_close_requested` or exit signal (TEV-2) | Audio System | Reverse of mount or complementary swoosh |
| Unit token selected | Token click, IDLE → UNIT_SELECTED (TEV-7) | Audio System | Short confirm click; not repeated on re-click of the same unit |
| Path preview step | Hover cell changes while UNIT_SELECTED (TEV-8) | Audio System | Very subtle tone per new cell; designer may silence to prevent fatigue — advisory, not required for MVP |
| Move order issued | Target cell clicked, UNIT_SELECTED → IDLE (TEV-9) | Unit Movement | Unit Movement owns the "march begins" confirmation sound |
| Claim button appears | F-TEV-2 recomputes to `true` | Territory Claiming | Optional reveal tone — Territory Claiming owns claiming audio |

## UI Requirements

| ID | Requirement | Specification |
|----|-------------|---------------|
| UI-TEV-1 | **CanvasLayer ownership** | TEV owns exactly one CanvasLayer node mounted over the 3D globe scene. TEV does not modify any node outside this CanvasLayer. All overlays (cell grid, tokens, labels, buttons) are children of this single layer. On unmount, TEV removes the CanvasLayer; the globe scene is unaffected. |
| UI-TEV-2 | **Input isolation** | While TEV is mounted, the CanvasLayer consumes pointer input for interactive regions (cells, tokens, buttons). Non-interactive canvas regions (empty space between elements) pass input through to the back button and empty-space cancel handler (see UI-TEV-6). The 3D globe mesh receives no pointer input while TEV is active — click events on the globe surface are blocked. |
| UI-TEV-3 | **No confirmation modal for move orders** | Move orders require a single click on a valid destination cell (TEV-9). No confirmation dialog is shown. The deliberate design contract: path preview + movement cost label provide the "cost" information before commitment, making a confirmation step redundant and slow. |
| UI-TEV-4 | **Escape key = Back button** | On desktop, pressing `Escape` fires the same code path as clicking Back — emitting `territory_entry_close_requested()` and transitioning to INACTIVE. This is the only keyboard shortcut TEV owns. |
| UI-TEV-5 | **State-controlled visibility rules** | Claim button: visible if and only if F-TEV-2 is satisfied; hidden otherwise. Path preview highlight: visible only in UNIT_SELECTED state; clears immediately on IDLE. Back button: always visible while TEV is mounted. No other UI elements are conditionally hidden. |
| UI-TEV-6 | **Empty-space click as primary cancel** | Clicking on empty CanvasLayer space — not a unit token, not a valid destination cell, not a button — cancels the current selection. If in UNIT_SELECTED, transitions to IDLE and clears the path preview. If in IDLE, no-op. This avoids a "deselect button" and matches standard RTS cancel conventions. |
| UI-TEV-7 | **Touch forward-compatibility** | All interactive elements meet the 44px minimum hit area requirement (F-TEV-3). No hover-only affordances: the path preview must in Tier 2 be triggered by tap-to-select + tap-destination, not mouse hover alone. MVP may implement hover-path preview only, but the architecture must not require hover for core interaction — selection then destination-click must always work as a complete action path without hover. |
| UI-TEV-8 | **TEV does not own persistent HUD elements** | TEV shows no turn counter, resource display, or persistent game state indicators. Territory names (VR-TEV-4) and action buttons (VR-TEV-5, VR-TEV-6) are contextual, not persistent. Any global HUD elements belong to a future HUD System — not TEV. |

## Acceptance Criteria

All criteria are pass/fail testable. Platform target: Chromium browser (Web export, Compatibility renderer). Performance targets measured on a mid-range laptop at 1080p.

**MOUNT — Activation / Deactivation**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-MOUNT-1 | TEV activates on `territory_entry_entered` | CanvasLayer is mounted and the grid bloom begins within 1 frame of receiving the signal. State machine enters IDLE. |
| AC-TEV-MOUNT-2 | Adjacent territories are loaded | On mount, TEV calls `MapData.get_neighbors()` and loads grid cells for the focal territory AND all returned neighbor IDs. Cell polygons are rendered for all territories in the set. |
| AC-TEV-MOUNT-3 | Bloom animation timing | Grid bloom completes in `TEV_MOUNT_DURATION` ± 50ms at the default 0.35s value. |
| AC-TEV-MOUNT-4 | TEV unmounts cleanly | On `territory_entry_exited()` or back button, the CanvasLayer is fully removed from the scene tree within 1 frame. No orphaned nodes remain. |

**GRID — Cell Overlay**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-GRID-1 | Cell opacity | Cell polygon fill opacity = `TEV_GRID_OPACITY` ± 0.02 for all visible cells. |
| AC-TEV-GRID-2 | Scope boundary | Cells from territories not in the focal + adjacent set are not rendered. |
| AC-TEV-GRID-3 | Off-screen clip | Any cell whose projected center falls outside the viewport `[0, W] × [0, H]` is not rendered and has no hit area. No error is thrown. |
| AC-TEV-GRID-4 | Focal territory coverage | All cells of the focal territory are visible and non-clipped at the default arc-lift camera position. |

**TOKEN — Unit Tokens**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-TOKEN-1 | One token per unit | Each unit in the visible territory set has exactly one token. No duplicates. No missing units. |
| AC-TEV-TOKEN-2 | Token position tracking | When `unit_cell_entered` fires, the corresponding token updates to the new projected position within 1 frame. |
| AC-TEV-TOKEN-3 | Enemy token non-interactive | Clicking an enemy unit token does not change the TEV state machine. State remains IDLE. |
| AC-TEV-TOKEN-4 | Selection pulse | Clicking a player token triggers the pulse: scale reaches `TEV_TOKEN_PULSE_SCALE` and returns to 1.0 within `TEV_TOKEN_PULSE_DURATION` ± 50ms. |
| AC-TEV-TOKEN-5 | Single selection | Clicking unit B while unit A is selected deselects A (path preview clears), selects B, triggers B's pulse. Only one token is in UNIT_SELECTED state at any time. |

**PATH — Path Preview**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-PATH-1 | Preview on hover | With a unit selected, hovering over a reachable cell highlights path cells at `TEV_PATH_PREVIEW_OPACITY` ± 0.02. |
| AC-TEV-PATH-2 | Cost label accuracy | The movement-cost label above the destination cell matches the value returned by `UnitMovement.get_preview_path()`. |
| AC-TEV-PATH-3 | Preview clears on deselect | Transitioning to IDLE (empty-space click, Escape, or second-token selection) clears all path highlight cells within 1 frame. |
| AC-TEV-PATH-4 | Cross-border preview | Hovering over a cell in a visible bordering territory shows a path preview if the cell is reachable per Unit Movement. |
| AC-TEV-PATH-5 | Preview renders before click is registerable | If `UnitMovement.get_preview_path()` has not yet returned, the destination cell's click area is inert. No move order can be issued against an unpreviewed cell. Protects Pillar 2: every move is an informed commitment, not a blind click. |

**STATE — State Machine**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-STATE-1 | Initial state | TEV enters IDLE on mount. No unit is selected. No path preview is visible. |
| AC-TEV-STATE-2 | Empty-space cancel | Clicking empty CanvasLayer space while UNIT_SELECTED → IDLE; path preview clears. Clicking empty space while IDLE → no-op. |
| AC-TEV-STATE-3 | No concurrent transitions | `_is_transitioning` blocks re-entrant state changes. Rapid clicks during a bloom or arc animation do not corrupt state. |

**CLAIM — Claim Button**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-CLAIM-1 | Eligibility: visible | Claim button appears when focal territory status = NEUTRAL AND player unit count in focal territory ≥ 2. |
| AC-TEV-CLAIM-2 | Eligibility: hidden on status change | Claim button disappears immediately when focal territory becomes CONTESTED or SECURED (`ownership_changed` fires). |
| AC-TEV-CLAIM-3 | Eligibility: hidden on unit departure | Claim button disappears immediately when a unit exits and player count drops below 2. |
| AC-TEV-CLAIM-4 | Claim delegation | Clicking Claim emits `claim_action_requested(focal_territory_id)` to Territory Claiming. TEV does not directly modify territory state. |

**NAV — Navigation**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-NAV-1 | Back button | Clicking Back emits `territory_entry_close_requested()` and TEV transitions to INACTIVE. GVR receives the signal and executes arc-lift back to GLOBE_OVERVIEW. |
| AC-TEV-NAV-2 | Escape key | Pressing Escape fires the same path as the back button. Pass on desktop web build. |
| AC-TEV-NAV-3 | Direct territory switch | Clicking a bordering territory from IDLE or UNIT_SELECTED emits `territory_entry_requested(new_id)`. TEV deselects first if in UNIT_SELECTED (E-TEV-8). GVR re-mounts for the new territory. |

**PERF — Performance**

| ID | Criterion | Pass Condition |
|----|-----------|----------------|
| AC-TEV-PERF-1 | Frame budget | TEV active with focal + 6 adjacent territories and 6 unit tokens: frame time ≤ 16.6ms (60fps) in Chrome on the target device profile. |
| AC-TEV-PERF-2 | Mount latency | TEV mount (signal receipt → first cell visible) ≤ 2 frames. `unproject_position()` batch for territories with > 100 cells must be deferred or spread across frames, not computed synchronously. |

## Open Questions

| ID | Question | Impact | Status |
|----|----------|--------|--------|
| OQ-TEV-1 | **Cell fill color vs. faction pigment**: Should cells within the focal territory show faction pigment as a fill color (mirroring the globe's visual ownership signal), or only terrain-type tints? The GVR GDD owns faction pigment on the globe mesh — if TEV's cell overlay also tints by faction, it doubles the visual confirmation of ownership. If it uses only terrain tints, cells stay visually neutral (emphasizing geography over ownership). | Visual design + readability of ownership during entry | **Resolved — border-frame halo** (CD-GDD-ALIGN 2026-05-03): terrain-type tints in cell fills, faction pigment as a soft halo at the territory perimeter fading inward ~3 cells. See TEV-3 update. |
| OQ-TEV-2 | **Unproject performance strategy when cell count > 100**: AC-TEV-PERF-2 requires deferral for large territories, but the mechanism is not specified. Options: (a) one-shot defer to next frame via `call_deferred`; (b) coroutine yielding every N cells; (c) pre-cache world positions in Grid System so TEV just reads a dict. This decision affects the Grid System (#10) interface contract and likely requires an ADR. | Implementation architecture; may change Grid System API | Open — ADR recommended |
| OQ-TEV-3 | **Path preview for unreachable / impassable cells**: When a player hovers over an impassable cell (river edge, mountain), what does TEV show? Options: (a) no highlight; (b) red tint on that cell; (c) path shown to nearest reachable cell. Undefined in current spec. Unit Movement (#12) must also define what `get_preview_path()` returns for an unreachable target — empty array, or partial path? | Player communication of terrain costs; Unit Movement interface | Open — requires Unit Movement GDD addendum |
| OQ-TEV-4 | **Token animation during live unit movement**: A unit executing an active move order crosses cells over several seconds. Does its token animate smoothly (per-frame position interpolation via `unproject_position()`) or jump discretely cell-to-cell on `unit_cell_entered`? Smooth interpolation is significantly more work and introduces per-frame projection cost during movement. Discrete jump is simpler. | Implementation complexity; perceived quality | Open — recommend discrete jump for MVP, smooth as Tier 2 polish |
| OQ-TEV-5 | **Direct-switch hit area definition**: TEV-14 says "player clicks a bordering territory" triggers a direct switch. The hit area is currently unspecified: it could be (a) clicking any cell in that territory's grid; (b) clicking the territory name label; (c) a dedicated "enter →" button that appears at the shared border. Option (a) is simplest and most consistent with the single-click model, but conflicts with move-order clicks if the player has a unit selected and clicks into the bordering territory. Requires precise disambiguation rule. | Core interaction — may affect TEV-8 edge case handling | **Resolved — territory name label click** (CD-GDD-ALIGN 2026-05-03): clicking the bordering territory's name label triggers the switch. Cell-click and dedicated button rejected to avoid Pillar 4 input ambiguity. See TEV-14 update. |
| OQ-TEV-6 | **Label collision handling for close territories**: When two territory labels project to overlapping screen positions (bordering territories at acute globe angle), both may render illegibly stacked. No collision resolution is currently specified. Options: suppress all but the focal label; offset by priority (focal always wins); use screen-space layout nudge. | Visual quality; readability under certain globe orientations | Open |
| OQ-TEV-7 | **Expected cell counts per territory (provisional)**: The performance feasibility analysis assumes 20–50 cells per territory for MVP. This figure is provisional — Grid System (#10) owns the actual cell generation rules. TEV's performance deferral threshold in AC-TEV-PERF-2 (> 100 cells) may need adjustment once Grid System specifies expected ranges. | Performance budget calibration | Open — resolve when Grid System GDD is authored |
| OQ-TEV-8 | **Multiplayer simultaneous TEV on the same territory**: If both players open TEV on the same territory simultaneously, both views must be live (unit positions, ownership changes). This is the expected behavior under the real-time-simultaneous design, but it is not explicitly tested. AC-TEV-TOKEN-2 covers single-player token updates; multiplayer sync is not addressed. | Multiplayer edge case — relevant for Tier 2 | Open — deferred to networking milestone |

---

> **CD Watch Items (CD-GDD-ALIGN 2026-05-03)**
>
> **C1 — Border-frame halo implementation**: TEV-3 specifies a faction-pigment halo at the territory perimeter (~3 cells inward fade). The rendering mechanism (CanvasGroup modulate, per-cell alpha taper, or shader approach) is deferred to implementation ADR. Must verify that the halo reads clearly under the Compatibility renderer at typical globe zoom without exceeding the draw call budget.
>
> **C2 — TEV-14 label-click navigation (OQ-TEV-6 label collision)**: Name labels are now the primary navigation affordance for bordering territories. Label collision (OQ-TEV-6) becomes more critical — if two bordering territory labels overlap at an acute globe angle, the switch affordance becomes ambiguous. Resolve OQ-TEV-6 before implementing TEV-14.
>
> **C3 — Path preview timing (AC-TEV-PATH-5)**: The criterion that "the click area for destination cells is inert until preview loads" requires a mechanism (async query result → enable click area). This may require Unit Movement (#12) to provide a callback or signal rather than a synchronous return from `get_preview_path()`. Flag for Unit Movement GDD addendum when that system is designed.
