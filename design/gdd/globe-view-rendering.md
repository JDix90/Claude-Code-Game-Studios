# Globe View Rendering

> **Status**: Complete — CD-GDD-ALIGN APPROVED 2026-05-03 (3 watch items: C1 VICTORY/CAPITAL mood lerp, C2 label deferral at scale, C3 distance field baking process risk)
> **Author**: User + Agents (game-designer, systems-designer, art-director, technical-artist, qa-lead)
> **Last Updated**: 2026-05-03
> **Implements Pillar**: Pillar 1 (Geography Is Strategy), Pillar 4 (Legible Complexity), Pillar 5 (Ownership Feels Real)

## Overview

Globe View Rendering is the visual engine of Empire Globe — the system that turns Territory State ownership data into the globe the player studies, manipulates, and reads. It is both a rendering layer and a game-state mirror: it subscribes to `territory_state_initialized` and `ownership_changed` signals from Territory State, and for every territory in the match maintains a shader state drawn from three visual registers — full faction pigment for SECURED, desaturated grey-brown for CONTESTED, and unbleached linen for NEUTRAL. The globe is the game board; this system is what makes the game board visible.

Technically: Globe View Rendering owns a single globe mesh, a single master shader, and a per-territory state LUT (lookup table) — one entry per territory, updated on every `ownership_changed` signal, delivered to the shader as a texture uniform. No per-territory draw calls. The hand-painted globe diffuse map (4096×2048 equirectangular) is the base surface; the shader composes faction color, terrain identity, colorblind pattern overlay, and grid incision on top. The WorldEnvironment drives mood-state lighting temperature transitions (7 states per the art bible) as a second layer on top of the geography.

For the player: the globe is a physical artifact that records their campaign in real time. When a territory's ownership changes, the faction's ink floods its borders — pigment earned by holding, drained by losing. The globe does not feel like a data display. It feels like a map that is writing itself while you watch. At MVP, five hand-authored real-world named territories are the game board: Iberia, Anatolia, Scandinavia, Egypt, Persia (or equivalent — final names TBD per creative-director sign-off). Players do not claim "territory 3." They claim Iberia. The difference is Pillar 1 made visible.

The art bible's Visual Identity Anchor — "the globe is a physical artifact, tactile and textured, built by hands — not a simulation" — governs every rendering decision this system makes. Compatibility renderer constraints (mandatory for Web export, no compute shaders) reinforce this direction: hand-painted textures are not a compromise but the correct technical and aesthetic choice simultaneously.

## Player Fantasy

The globe is not a map. It is an object — carved, painted, and set on the table for you.

Every territory you secure becomes part of the record. When your claim resolves, faction pigment floods inward from the carved border grooves and stays — pressed into the relief as though ink is soaking into linen. The globe does not animate your victory or celebrate your expansion. It simply registers what happened. Contested ground drifts to a shared grey-brown, faction identity withdrawn until the matter is settled. Neutral territories wait in unbleached linen, untouched. When you zoom out to the Globe Overview, you see — all at once — the shape of the empire you have built: a continuous spread of faction pigment across coastlines you chose deliberately, mountain passes you fortified, chokepoints you held when it mattered.

That shape is evidence of your thinking. Anyone looking at this globe could read the strategy that produced it.

This is what Globe View Rendering is for: making your decisions permanent and legible. The globe is not a score tracker or a minimap. It is the history of the game being written while you play. When you lose a territory, the pigment drains. When you lose the capital, everything goes grey-brown and the atlas records who outread you. When you win — whether by the decisive conquest of a capital or the slow tide of territorial accumulation — the globe at match end is the document: this is what happened, and this is the shape it made. The atlas writes itself. You are only the hand that decides what it will say.

## Detailed Design

### Core Rules

**Globe Mesh and Shader Architecture**

**GV-1 — Single mesh, single shader**: Globe View Rendering owns one `MeshInstance3D` (`SphereMesh`, radial_segments=64, rings=32, ~2,113 vertices) with one `ShaderMaterial`. All territory ownership rendering, ink-flood animation, atmospheric rim halo, and colorblind pattern overlay are composed within this shader. The globe produces **one draw call**.

**GV-2 — UV seam placement**: SphereMesh UV seam is placed in the Atlantic/Pacific ocean region. The hand-painted diffuse map is authored with this seam — no territory border crosses it.

**GV-3 — Base diffuse surface**: The atlas diffuse map is a hand-painted 4096×2048 equirectangular texture. It defines terrain identity: coastlines, elevation shadows, river traces, mountain silhouettes. It is the visual substrate beneath all compositing layers. It encodes no ownership state.

**Per-Territory State Delivery (LUT)**

**GV-4 — Territory LUT**: Per-territory ownership state is delivered to the master shader as a 1D `ImageTexture` (256×1 pixels, FORMAT_RGB8). Channel encoding — R: `visual_status` (0=NEUTRAL, 1=SECURED, 2=CONTESTED); G: `faction_id` (0=no faction, 1=Faction A, 2=Faction B); B: `pattern_index` (0=none; 1–5=colorblind overlay from Faction Data). MVP uses pixels 0–4 for five territories. Pixels 5–255 are reserved for future territory count growth without shader changes.

**GV-5 — Territory ID map**: A pre-baked equirectangular texture (FORMAT_R8, matching diffuse resolution) encodes territory membership. Each territory is painted a unique index (1–5 for MVP; 0=ocean or border, no territory). The fragment shader samples this at the same UV coordinate as the diffuse map to determine which LUT pixel applies to a given screen fragment.

**GV-6 — LUT update on ownership change**: On `ownership_changed(territory_id, new_owner_faction_id, new_status)`: Globe View calls `lut_image.set_pixel(territory_id, 0, Color(...))` then `lut_texture.set_image(lut_image)`. The GPU shader reads the updated state on the next frame. No other GPU round-trips required.

**Territory Visual States**

**GV-7 — Three visual states**: The master shader maps LUT status to three outputs:
- **SECURED (status=1)**: Full faction pigment (RGB from Faction Data, fully saturated). Colorblind pattern overlay applied if colorblind mode active.
- **CONTESTED (status=2)**: Desaturated grey-brown (#6B6560). No faction pigment. No colorblind pattern. Identical appearance regardless of which factions are contesting.
- **NEUTRAL (status=0)**: Unbleached linen (#E8DFC8). Atlas diffuse shows through at reduced pigment opacity, preserving terrain identity.

**Ink-Flood Animation**

**GV-8 — Flood on SECURED transition**: When a territory transitions to SECURED, faction pigment floods inward from territory borders over ≤300ms. A border distance field mask (equirectangular, baked offline per territory) encodes each fragment's normalized distance from the nearest border (0.0 at border → 1.0 at interior centroid). A `Tween` drives a per-territory `flood_progress` uniform from 0.0→1.0. Fragment shader: `float flooded = step(dist_field_sample, flood_progress); ALBEDO = mix(previous_color, faction_color, flooded);`

**GV-9 — Drain on CONTESTED/NEUTRAL transition**: When a territory transitions away from SECURED, a reverse `Tween` drives `flood_progress` from 1.0→0.0 over ≤300ms. Territory returns to CONTESTED grey-brown or NEUTRAL linen as the drain completes.

**GV-10 — No animation for NEUTRAL→CONTESTED**: A territory entering CONTESTED directly from NEUTRAL snaps immediately — LUT update only, no Tween. Only SECURED→any transitions use the drain animation.

**Atmospheric Rim Halo**

**GV-11 — Fresnel rim, no extra draw call**: The globe displays a thin atmospheric rim visible at oblique angles. Implemented in the master shader fragment stage:
```gdshader
float rim = pow(1.0 - clamp(dot(normalize(NORMAL), normalize(VIEW)), 0.0, 1.0), 6.0);
ALBEDO = mix(ALBEDO, vec3(0.929, 0.898, 0.816), rim * 0.25);
```
Color: #EDE5D0 at ≤25% blend. This is **not** the Godot Glow post-process node. Zero additional geometry or draw calls.

**Colorblind Mode**

**GV-12 — Pattern overlay**: Global shader uniform `colorblind_mode: bool` is set once at session start from player settings (read from SaveLoadManager). When `true`, the master shader reads `pattern_index` (B channel of LUT) for each SECURED territory and applies the corresponding faction-identifying pattern from a pattern atlas texture. Overlay is additive — it never replaces faction pigment. NEUTRAL and CONTESTED territories receive no pattern.

**GV-13 — No mid-match toggle** (MVP): Colorblind mode does not change during a match. Tier 2 wires a settings signal.

**Mood / Lighting**

**GV-14 — WorldEnvironment owns mood lighting**: Globe View Rendering holds a `WorldEnvironment` reference. Seven mood states are defined (see States and Transitions). In MVP, Globe View swaps `ambient_light_color`, `ambient_light_energy`, and `background_color` **immediately** (no lerp) when mood state changes. Lerp animation is a Tier 2 enhancement flagged as HIGH RISK for WebGL2 verification.

**GV-15 — Mood priority**: When multiple mood conditions are simultaneously active, the highest-priority applicable mood wins. Priority (low→high): MAIN_MENU < GLOBE_OVERVIEW < TERRITORY_ENTRY < CLAIMING < DEFENDING_UNDER_THREAT < CAPITAL_CONQUEST_IMMINENT < VICTORY.

**Camera and Interaction**

**GV-16 — Globe rotation**: In GLOBE_OVERVIEW, the player rotates the globe by click-and-drag (desktop) or swipe (touch). The globe mesh rotates; the camera is fixed. Rotation is inertia-damped with a velocity ceiling.

**GV-17 — Territory click detection**: In GLOBE_OVERVIEW, a player click/tap triggers a raycast through the globe SphereMesh. The UV at the hit point is sampled against the territory ID map (GV-5). If a valid territory is identified (ID ≥ 1), Globe View emits `territory_entry_requested(territory_id)` and begins the camera arc-lift. If ocean/border (ID = 0), no action.

**GV-18 — Camera arc-lift**: On `territory_entry_requested`: `_is_transitioning = true`; camera arcs toward the territory centroid over 400–600ms; `territory_entry_entered(territory_id)` emitted on arc completion; `_is_transitioning = false`. While `_is_transitioning` is `true`, all territory click events are ignored.

**GV-19 — Return to globe**: Player triggers a back/close action. Globe View arcs camera back to globe-overview distance over 400–600ms; `territory_entry_exited()` emitted on completion; transitions to GLOBE_OVERVIEW.

**Grid Ownership Boundary**

**GV-20 — Globe View does not render the grid**: The translucent grid overlay is wholly owned by Territory Entry View (#19). Globe View emits `territory_entry_entered(territory_id)` → #19 mounts its CanvasLayer. Globe View emits `territory_entry_exited()` → #19 unmounts the CanvasLayer. Globe View Rendering has zero grid rendering logic.

**GV-21 — Direct territory switch while in TERRITORY_ENTRY** *(G-9a Addendum — required by Territory Entry View #19)*: When GVR is in TERRITORY_ENTRY state and receives `territory_entry_requested(new_territory_id)` from TEV (triggered by a player clicking a bordering territory's name label):
1. `_is_transitioning = true` — all further input blocked
2. Emit `territory_entry_exited()` — TEV unmounts its CanvasLayer
3. Camera arcs directly from the current territory centroid to the new territory centroid (no intermediate return to globe-overview distance required; the arc treats the two centroids as the P0 and arc-destination of F-GVR-5, with the camera lifting slightly to avoid clipping the globe surface mid-arc)
4. Emit `territory_entry_entered(new_territory_id)` on arc completion
5. `_is_transitioning = false` — TEV mounts for the new territory

The player sees one smooth re-focus arc, not a full globe return. GVR remains in TERRITORY_ENTRY state throughout — the state does not cycle through GLOBE_OVERVIEW. Duration: same as TK-GVR-2 (`ARC_DURATION`, default 0.5s).

### States and Transitions

**Primary state machine:**

| State | Description | Entry Condition | Valid Exits |
|-------|-------------|-----------------|-------------|
| `NOT_INITIALIZED` | Mesh/shader loaded; LUT allocated (all NEUTRAL); awaiting Territory State | Scene instantiated | `territory_state_initialized` received |
| `GLOBE_OVERVIEW` | Full globe visible; camera at globe distance; rotation + click-detection active | LUT built from initial state data | Player clicks territory → `TERRITORY_ENTRY`; `victory_achieved` → `VICTORY` |
| `TERRITORY_ENTRY` | Camera arcing to or settled at territory centroid; Territory Entry View (#19) grid CanvasLayer active | `territory_entry_requested` + arc begins | Back action → `GLOBE_OVERVIEW`; `territory_entry_requested(new_id)` from TEV → TERRITORY_ENTRY (direct arc, GV-21); `victory_achieved` → `VICTORY` |
| `VICTORY` | Globe visible, read-only; VICTORY mood applied; no territory zoom | `victory_achieved` received | Match scene destroyed |

**`_is_transitioning: bool`** — Set `true` during camera arc in both GLOBE_OVERVIEW↔TERRITORY_ENTRY directions. Not a separate state. While `true`: click detection disabled, additional zoom requests dropped.

**Mood state transitions** (applies within any primary state):

| Mood State | Trigger | WorldEnvironment Target | Priority |
|-----------|---------|------------------------|----------|
| `MAIN_MENU` | Pre-match scene load | Warm neutral (4200K) | 1 (lowest) |
| `GLOBE_OVERVIEW` | Default during play | Cool daylight (5500K, high contrast) | 2 |
| `TERRITORY_ENTRY` | Camera in territory entry | Warmer, focused (5000K, reduced ambient) | 3 |
| `CLAIMING` | `claim_initiated` signal received | Warm tension (4800K) | 4 |
| `DEFENDING_UNDER_THREAT` | Player's territory → CONTESTED | Cool blue tension (6000K) | 5 |
| `CAPITAL_CONQUEST_IMMINENT` | Either capital territory → CONTESTED | High-drama cool (6800K) | 6 |
| `VICTORY` | `victory_achieved` received | Warm celebration (3500K, warm ambient) | 7 (highest) |

MVP: All mood transitions are **instant**. `ambient_light_color`, `ambient_light_energy`, and `background_color` swapped directly. No Tween on WorldEnvironment in MVP.

### Interactions with Other Systems

| System | Interface | Direction | Globe View Behavior |
|--------|-----------|-----------|---------------------|
| Territory State (#8) | `territory_state_initialized(initial_state: Dictionary)` | → GVR | Build LUT (all territories → NEUTRAL); transition to GLOBE_OVERVIEW |
| Territory State (#8) | `ownership_changed(territory_id, faction_id, status)` | → GVR | Update LUT pixel; start ink-flood Tween (→SECURED) or drain Tween (SECURED→) |
| Faction Data (#2) | `faction_color: Color`, `pattern_index: int` per faction_id | GVR reads at init | Populate shader color lookup and colorblind pattern index |
| Win Condition Tracker (#16) | `victory_achieved(winner_faction_id, reason)` | → GVR | Transition to VICTORY; apply VICTORY mood to WorldEnvironment |
| Game Session Lifecycle (#1) | G-7 ordering guarantee: `match_setup_ready` precedes `territory_state_initialized` | Dependency | GVR depends on GSL enforcing this signal ordering |
| Territory Entry View (#19) | `territory_entry_entered(territory_id: int)` | GVR → | #19 mounts grid CanvasLayer for the specified territory |
| Territory Entry View (#19) | `territory_entry_exited()` | GVR → | #19 unmounts grid CanvasLayer |
| Territory Entry View (#19) | `territory_entry_requested(new_territory_id)` | #19 → GVR | *(G-9a — implemented in GV-21)* Direct territory switch: GVR emits `territory_entry_exited()`, arcs to new centroid, emits `territory_entry_entered(new_id)`. GVR stays in TERRITORY_ENTRY. |
| Territory Claiming (#11) | `claim_initiated(territory_id)` | → GVR (mood only) | Apply CLAIMING mood |
| Territory State (#8) | Capital territory enters CONTESTED (via `ownership_changed`) | → GVR (mood only) | Detect if `ownership_changed` territory is a capital → apply CAPITAL_CONQUEST_IMMINENT mood |
| Save/Load Manager (future) | `colorblind_mode: bool` setting | GVR reads at session start | Set `colorblind_mode` shader uniform |
| Mood/Lighting System (#22) | *(Vertical Slice — not MVP)* | Future | Tier 2: #22 takes over mood management and sends `mood_changed(state)` to GVR. MVP: GVR manages mood internally. |

## Formulas

**F-GVR-1 — LUT channel normalization**

The territory LUT (FORMAT_RGB8, 256×1) uses normalized floats (0.0–1.0) per channel. GDScript's `set_pixel()` takes a `Color`; the shader decodes with `int(round(channel * max_value))`.

| Channel | Variable | MVP Values | Normalized encoding | Shader decoding |
|---------|----------|------------|---------------------|-----------------|
| R | `visual_status` | 0 (NEUTRAL), 1 (SECURED), 2 (CONTESTED) | `status / 2.0` → 0.0, 0.5, 1.0 | `int(round(lut_r × 2.0))` |
| G | `faction_id` | 0 (none), 1 (Faction A), 2 (Faction B) | `faction_id / 2.0` → 0.0, 0.5, 1.0 | `int(round(lut_g × 2.0))` |
| B | `pattern_index` | 0 (none), 1–5 (patterns) | `pattern_index / 5.0` → 0.0, 0.2, … 1.0 | `int(round(lut_b × 5.0))` |

Example (Territory 2, SECURED, Faction B, pattern_index 2):
`lut_image.set_pixel(2, 0, Color(1.0/2.0, 2.0/2.0, 2.0/5.0))` → `Color(0.5, 1.0, 0.4)`

---

**F-GVR-2 — Ink-flood progression**

```
flood_progress(t) = clamp(t / INK_FLOOD_DURATION, 0.0, 1.0)
```

| Variable | Definition | Range |
|----------|------------|-------|
| `t` | Seconds elapsed since territory transition began | 0.0 – ∞ |
| `INK_FLOOD_DURATION` | Target fill duration in seconds | Default: 0.300s (300ms) |
| `flood_progress` | Uniform passed to master shader | [0.0, 1.0] |

Driven by a Godot `Tween` node (not per-frame calculation). Drain reverses: Tween drives 1.0→0.0 over the same duration.

---

**F-GVR-3 — Fragment color composition (SECURED state)**

```gdshader
float flooded = step(dist_field_sample, flood_progress);
ALBEDO = mix(previous_color, faction_color, flooded);
```

| Variable | Definition | Range |
|----------|------------|-------|
| `dist_field_sample` | Pre-baked border distance field at this UV (0.0 = at border, 1.0 = at interior centroid) | [0.0, 1.0] |
| `flood_progress` | Current Tween value (from F-GVR-2) | [0.0, 1.0] |
| `step(a, b)` | Returns 0.0 if b < a; 1.0 if b ≥ a (GLSL built-in) | {0.0, 1.0} |
| `previous_color` | The territory's outgoing color (NEUTRAL or CONTESTED) | vec3 |
| `faction_color` | The incoming faction's pigment color (from Faction Data) | vec3 |

Effect: fragments at the border (`dist_field_sample ≈ 0.0`) fill first; interior fragments (`dist_field_sample ≈ 1.0`) fill last. At `flood_progress = 0.0`, no territory is filled. At `flood_progress = 1.0`, all fragments are filled.

---

**F-GVR-4 — Atmospheric rim (Fresnel term)**

```gdshader
float rim = pow(1.0 - clamp(dot(normalize(NORMAL), normalize(VIEW)), 0.0, 1.0), FRESNEL_EXPONENT);
ALBEDO = mix(ALBEDO, RIM_COLOR, rim * RIM_OPACITY);
```

| Variable | Definition | Value |
|----------|------------|-------|
| `NORMAL` | Fragment surface normal (view space) | unit vec3 |
| `VIEW` | Direction from fragment to camera (view space) | unit vec3 |
| `FRESNEL_EXPONENT` | Controls rim band width (higher = narrower rim) | 6.0 (tunable) |
| `RIM_COLOR` | Atmospheric halo color | vec3(0.929, 0.898, 0.816) = #EDE5D0 |
| `RIM_OPACITY` | Maximum blend fraction at silhouette edge | 0.25 |
| `rim` | Fresnel factor; 0.0 at face-on, 1.0 at silhouette | [0.0, 1.0] |

---

**F-GVR-5 — Camera arc interpolation**

```
camera_position(t) = cubic_bezier(P0, P1, P2, clamp(t / ARC_DURATION, 0.0, 1.0))
```

| Variable | Definition | Value/Range |
|----------|------------|-------------|
| `t` | Seconds elapsed since arc began | 0.0 – ARC_DURATION |
| `ARC_DURATION` | Total arc duration in seconds | 0.400–0.600s (tunable) |
| `P0` | Camera start position (current globe-overview position) | vec3 |
| `P2` | Camera end position (territory centroid + CAMERA_OFFSET) | vec3 |
| `P1` | Control point: midpoint of P0–P2 lifted by ARC_HEIGHT above globe surface | vec3 |
| `ARC_HEIGHT` | Elevation of bezier control point above the globe surface | TBD by camera feel test |

Implemented using Godot `Tween` with `TRANS_CUBIC` / `EASE_IN_OUT`. Globe-to-overview arc uses the same formula with P0↔P2 swapped.

## Edge Cases

**E-GVR-1 — Simultaneous ownership changes (multiple in one frame)**: Two territories receive `ownership_changed` signals in the same engine frame. Both LUT pixels are updated before the GPU renders. Both ink-flood Tweens start simultaneously. The master shader receives both updates on the same frame draw and renders both territories in their new states. No race condition — LUT writes are sequential GDScript, Tween starts are independent.

**E-GVR-2 — Ownership change interrupts an active ink-flood animation**: A territory is mid-flood (SECURED, `flood_progress = 0.4`) when it transitions to CONTESTED (enemy units enter). The outbound SECURED Tween is killed immediately. A drain Tween starts from `flood_progress = 0.4` (not from 1.0) and drives to 0.0. Territory drains from its current partial fill to grey-brown. The partial fill draining is visually deliberate — it reads as "territory slipping away" even if the claim was never complete.

**E-GVR-3 — Ownership change during camera arc-lift**: Player clicks territory A (arc begins, `_is_transitioning = true`). Territory B's status changes mid-arc. LUT update and ink-flood Tween for territory B start immediately — rendering is independent of camera state. The globe continues arcing while territory B fills. No interruption to either process.

**E-GVR-4 — Player clicks their own SECURED territory**: Valid input. Globe View arc-lifts as normal. Territory Entry View (#19) shows the player's own territory. No guard needed — Territory Entry view makes no assumption about the territory's owner.

**E-GVR-5 — Player clicks ocean or border region**: UV at click point samples territory ID map → returns 0 (ocean/border). No `territory_entry_requested` emitted. No arc-lift. Globe rotation continues. Clicking the background (non-sphere) produces no raycast hit and is also silently ignored.

**E-GVR-6 — `victory_achieved` received while `_is_transitioning = true`**: Mid-arc camera is stopped immediately. The active camera Tween is killed; `territory_entry_entered` is NOT emitted. Globe View transitions directly to VICTORY state, applies VICTORY mood. Camera remains at its interrupted arc position — the globe does not snap. Territory Entry View (#19) does not receive `territory_entry_entered` and does not mount its CanvasLayer.

**E-GVR-7 — `territory_state_initialized` received while already initialized**: If Globe View is in any state other than `NOT_INITIALIZED` when this signal fires (e.g., match restart bug), the signal is ignored. A warning is logged: `"GVR: territory_state_initialized received in state [state] — ignoring."` Globe View does not rebuild the LUT or reset the state machine.

**E-GVR-8 — Faction with `pattern_index = 0` in colorblind mode**: If Faction Data assigns `pattern_index = 0` to an active player faction, colorblind mode reads the "no pattern" entry and renders faction pigment only. This is not an error but a data gap — active player factions must be assigned pattern_index 1–5 in Faction Data. The GDD for Faction Data (#2) should enforce this as an acceptance criterion.

**E-GVR-9 — NEUTRAL→NEUTRAL transition** (pass-through event): A unit moves through a territory without claiming. `ownership_changed` fires with status remaining NEUTRAL but `faction_id` potentially changing. LUT is updated (G channel may change), but because status=0 (NEUTRAL), the shader renders linen regardless of the faction_id value. No visual change. No ink-flood animation triggered.

**E-GVR-10 — Territory simultaneously contested by both factions**: Both players have units in the same territory; Territory State reports status = CONTESTED. The LUT encodes faction_id = 0 (no single owner) and status = 2 (CONTESTED). Both factions read the same grey-brown territory on their screens. No faction pigment, no pattern overlay. This is the intended visual — contested ground has no owner.

## Dependencies

**Upstream dependencies** (systems Globe View Rendering depends on):

| System | What GVR Requires | Status | Notes |
|--------|-------------------|--------|-------|
| Game Session Lifecycle (#1) | G-7 ordering: `match_setup_ready` emitted before `territory_state_initialized`; match state signals | GDD complete | G-7 addendum required in GSL — already documented |
| Faction Data (#2) | `faction_color: Color` and `pattern_index: int` per faction_id; read at session init | GDD complete | E-GVR-8: active player factions must have pattern_index ∈ [1,5] — Faction Data #2 acceptance criteria should enforce this |
| Map Data (#4) | Territory centroid world positions for camera arc-lift end positions; territory count | GDD complete | Required at GLOBE_OVERVIEW entry to build centroid lookup table |
| Territory State (#8) | `territory_state_initialized(initial_state: Dictionary)` signal; `ownership_changed(territory_id, faction_id, status)` signal | GDD complete | Signal signature must match GVR's subscription — verify against Territory State GDD |
| Win Condition Tracker (#16) | `victory_achieved(winner_faction_id, reason)` signal | GDD complete | Triggers VICTORY state and mood |
| Territory Claiming (#11) | `claim_initiated(territory_id)` signal | GDD complete | Mood trigger only (CLAIMING mood) |

**Downstream dependents** (systems that depend on GVR's outputs):

| System | What It Receives from GVR | Notes |
|--------|---------------------------|-------|
| Territory Entry View (#19) | `territory_entry_entered(territory_id: int)` signal; `territory_entry_exited()` signal | #19 GDD must document these signals as its entry/exit triggers. OQ-GV-3 resolved: #19 owns grid CanvasLayer, mounts/unmounts on these signals. |
| Camera Control (#22) | *(Vertical Slice — not MVP)* | In Tier 2: Camera Control takes over arc-lift logic. GVR will expose `get_territory_centroid(territory_id) → Vector3` for Camera Control to use. |
| Mood/Lighting System (#22) | *(Vertical Slice — not MVP)* | In Tier 2: GVR exposes `set_mood(mood_state: MoodState)` method. MVP: GVR manages mood internally. |

**Art pipeline dependencies** (pre-production assets required before GVR can be implemented):

| Asset | Format | Description | Blocking |
|-------|--------|-------------|---------|
| Globe diffuse map | 4096×2048 equirectangular, PNG | Hand-painted terrain atlas — coastlines, elevation, rivers | ✅ BLOCKING for any visual test |
| Territory ID map | Equirectangular, FORMAT_R8, same resolution | Pre-baked: each territory painted unique index 1–5; ocean/border = 0 | ✅ BLOCKING for territory click detection and LUT sampling |
| Border distance field masks | One equirectangular per territory, FORMAT_R8 | Pre-baked offline: normalized distance from border (0.0→1.0); 5 masks for MVP | ✅ BLOCKING for ink-flood animation |
| Pattern atlas texture | TBD dimensions | Colorblind faction-identifying patterns (hatching, dots, crosshatch — one per pattern_index 1–5) | Required before colorblind mode is testable |

> **G-8 Addendum (NEW — Non-blocking for GVR, blocking for Faction Data #2)**: Faction Data must enforce that all active player faction entries have `pattern_index ∈ [1, 5]`. A `pattern_index = 0` on an active faction causes silent colorblind mode failure (E-GVR-8). Faction Data #2 acceptance criteria should include this validation.

## Tuning Knobs

**TK-GVR-1 — INK_FLOOD_DURATION**
- **What it controls**: How long it takes for faction pigment to flood inward from territory borders when a claim is resolved; drain duration on loss. Both flood and drain use the same value.
- **Default**: 0.300s (300ms)
- **Safe range**: 0.100s–0.800s
- **Hard floor**: 0.050s (below this the animation is imperceptible — may as well be instant)
- **Hard ceiling**: 1.500s (above this the globe feels sluggish; ownership becomes ambiguous mid-animation)
- **Gameplay effect**: Shorter = more snappy, emphasizes the moment of claim. Longer = more dramatic ink spread, emphasizes the territorial register. Recommend tuning after the ink-flood shader is playable.

**TK-GVR-2 — ARC_DURATION**
- **What it controls**: How long the camera arc-lift takes when zooming into a territory (globe → territory) and returning (territory → globe).
- **Default**: 0.500s (500ms, midpoint of safe range)
- **Safe range**: 0.300s–0.800s
- **Hard floor**: 0.200s (below this the arc feels like a cut, not a travel — disorienting)
- **Hard ceiling**: 1.200s (above this waiting for the arc is fatiguing in a fast-paced match)
- **Gameplay effect**: Shorter = snappier, more arcade feel. Longer = more cinematic, emphasizes the globe as a physical object.

**TK-GVR-3 — FRESNEL_EXPONENT**
- **What it controls**: Width of the atmospheric rim halo band on the globe silhouette. Higher values narrow the rim; lower values widen it.
- **Default**: 6.0
- **Safe range**: 3.0–10.0
- **Hard floor**: 2.0 (below this the rim bleeds across the full globe face — too wide)
- **Hard ceiling**: 12.0 (above this the rim is a near-invisible hairline — wastes the effect)
- **Gameplay effect**: Visual quality only — no gameplay impact. Tune to achieve "thin atmosphere, not thick glow."

**TK-GVR-4 — RIM_OPACITY**
- **What it controls**: Maximum blend fraction of the atmospheric rim color (#EDE5D0) at the globe silhouette edge.
- **Default**: 0.25 (25%)
- **Safe range**: 0.10–0.40
- **Hard floor**: 0.05 (below this the rim is invisible against most backgrounds)
- **Hard ceiling**: 0.50 (above this the rim becomes an obvious post-process glow, inconsistent with the tactile globe art direction)
- **Gameplay effect**: Visual quality only. Keep subtle — the rim should feel intrinsic to the globe, not added.

**TK-GVR-5 — GLOBE_ROTATION_SPEED**
- **What it controls**: Degrees-per-pixel multiplier for click-drag globe rotation in GLOBE_OVERVIEW.
- **Default**: TBD (establish empirically in first playtest)
- **Safe range**: Tune for "one full swipe across the screen should rotate roughly 180°"
- **Hard floor**: Half of default (below this the globe feels sticky and unresponsive)
- **Hard ceiling**: 3× default (above this the globe spins uncontrollably on minor mouse movements)
- **Gameplay effect**: Input responsiveness. Critical for the "physical artifact" feeling — the globe should feel like it has weight but still respond.

## Visual/Audio Requirements

**Visual Requirements**

**V-GVR-1 — Art bible anchor compliance**: The globe must read as a physical artifact — carved, painted, set on a table — not a rendered 3D model. Every rendering decision (texture quality, shader effects, lighting temperature) is evaluated against the Visual Identity Statement: *"The globe is a physical artifact, tactile and textured, built by hands — not a simulation."* Any effect that makes the globe feel digitally composited rather than physically present is a violation.

**V-GVR-2 — Territory legibility at globe-overview distance**: All five territories must be visually distinct from each other and from ocean when the camera is at full GLOBE_OVERVIEW distance. The territory ID map boundaries, faction pigment, and terrain identity must be readable without zoom. If a territory is too small to read at globe distance, that is a map data issue (not a shader issue), but GVR must be tested against legibility.

**V-GVR-3 — Three-state instant readability**: SECURED (faction pigment), CONTESTED (grey-brown #6B6560), and NEUTRAL (linen #E8DFC8) must be distinguishable at a glance in both colorblind and non-colorblind modes. In colorblind mode, SECURED territories must be distinguishable from each other via pattern overlay alone (not only by color). CONTESTED and NEUTRAL do not require colorblind differentiation (they carry no faction identity).

**V-GVR-4 — Ink-flood quality bar**: The flood animation must feel like ink soaking into linen from the territory borders inward — not a wipe, not a radial fill, not a digital mask reveal. The border distance field mask must create an organic, irregular fill front. Review against this description after shader implementation.

**V-GVR-5 — Performance: one draw call, 60fps during animations**: Globe View Rendering must maintain 1 draw call for the globe mesh and sustain 60fps during simultaneous ink-flood animations on all five territories. Any additional rendering cost introduced (atmosphere, rim halo, LUT sampling) must remain within the Compatibility renderer draw-call budget (500 for web, 200 for mobile).

**V-GVR-6 — Mood lighting must not distract during active play**: WorldEnvironment mood transitions must be subtle enough that players do not consciously register the change — they feel the mood shift, not see a color temperature swap. The CAPITAL_CONQUEST_IMMINENT and VICTORY moods are exceptions — they are intended to be noticed.

**V-GVR-7 — Terrain identity preserved under pigment**: At full SECURED state, the hand-painted terrain diffuse map should still read through the faction pigment at reduced opacity. A territory covered in faction pigment should still be recognizable as mountainous, coastal, or desert — the pigment is an overlay, not an opaque cover. This is the "ink on linen" model.

**V-GVR-8 — Seam invisible in play**: The SphereMesh UV seam (placed in the Atlantic/Pacific basin) must be invisible during normal gameplay. No visible texture discontinuity, color shift, or line artifact at the seam. Verified by rotating the globe to show the seam region.

**Audio Requirements**

*Globe View Rendering does not own or trigger audio directly.* Audio for events that GVR visualizes is owned by the systems that generate those events:

| Event | Audio Owner | Note |
|-------|-------------|------|
| Territory claim (ink-flood start) | Territory Claiming (#11) | Claim resolution audio; GVR's ink-flood is the visual companion |
| Capital conquest (CAPITAL_CONQUEST_IMMINENT mood) | Win Condition Tracker (#16) | Victory/defeat audio; GVR's mood shift is the visual companion |
| Victory (VICTORY mood) | Win Condition Tracker (#16) | Victory fanfare; GVR applies visual mood |
| Camera arc-lift | *(unassigned — TBD in Camera Control or UI audio spec)* | A subtle movement or paper-rustle sound may be appropriate; needs ADR |
| Globe rotation | *(no audio planned in MVP)* | Ambient globe rotation sound is Tier 2 polish |

## UI Requirements

**UI-GVR-1 — Globe View Rendering owns no HUD elements**: HUD elements (territory count tracker, win progress bar, unit counts) are owned by their respective systems and rendered as CanvasLayer nodes separate from Globe View Rendering. GVR does not own, instantiate, or update any 2D HUD nodes.

**UI-GVR-2 — Territory name labels are out of scope for GVR** (MVP): Territory names (Iberia, Anatolia, etc.) are displayed when the player is in TERRITORY_ENTRY view, owned by Territory Entry View (#19). Globe View Rendering in GLOBE_OVERVIEW does not display territory name labels. Players identify territories by their geographic shape, boundary position, and faction pigment color at globe distance. Territory name display at globe distance is a Tier 2 enhancement.

**UI-GVR-3 — Hover state in GLOBE_OVERVIEW**: In GLOBE_OVERVIEW, when the player's cursor hovers over a valid territory (desktop only; no hover on touch), Globe View may optionally brighten or outline that territory to indicate it is clickable. This is a Tier 2 enhancement — MVP does not require a hover state. The territory boundary from the territory ID map provides sufficient visual guidance.

**UI-GVR-4 — Back action triggers return from TERRITORY_ENTRY**: Globe View must respond to a player-triggered back action while in TERRITORY_ENTRY state. The back action UI (button, key, gesture) is owned by Territory Entry View (#19) or the input system — Globe View receives the signal to begin the return arc-lift and emits `territory_entry_exited()` on completion. Globe View Rendering does not render the back button itself.

**UI-GVR-5 — Click target size in GLOBE_OVERVIEW**: The clickable area for each territory (from the territory ID map) must be large enough for reliable selection on both mouse (desktop) and touch (mobile, Tier 3). The minimum readable territory size is a map data concern (#4), but GVR must verify that the raycast-to-UV-to-territory-ID pipeline resolves correctly for all five MVP territories at a reasonable click precision. No territory should be unclickable due to the UV seam or tiny territory ID map footprint.

**UI-GVR-6 — Transition lock has no visible indicator**: While `_is_transitioning` is `true` (camera arc in progress), no visible "loading" indicator is shown. The camera arc itself communicates the transition. If arc duration is tuned within TK-GVR-2 safe range, no additional feedback is needed.

**UI-GVR-7 — VICTORY state is read-only**: In VICTORY state, all player input to Globe View Rendering (click, drag, arc-lift) is disabled. The globe is visible but frozen for the win/loss sequence. The Victory Screen (pending systems index addition) renders on top via CanvasLayer.

## Acceptance Criteria

**Initialization**

- **AC-GVR-INIT-1**: On `territory_state_initialized`, Globe View transitions from NOT_INITIALIZED to GLOBE_OVERVIEW and all territories render as NEUTRAL (#E8DFC8 linen). *(BLOCKING)*
- **AC-GVR-INIT-2**: If `territory_state_initialized` fires while Globe View is already in GLOBE_OVERVIEW or later, it is ignored and a warning is logged. No LUT rebuild, no state regression. *(BLOCKING)*

**Visual State Mapping**

- **AC-GVR-STATE-1**: A territory with status=SECURED and faction_id=Faction A renders at Faction A's full faction pigment color (from Faction Data) across the entire territory area. *(BLOCKING)*
- **AC-GVR-STATE-2**: A territory with status=CONTESTED renders as #6B6560 grey-brown regardless of which faction owns units there. *(BLOCKING)*
- **AC-GVR-STATE-3**: A territory with status=NEUTRAL renders as #E8DFC8 linen with the hand-painted terrain diffuse visible through the pigment layer. *(BLOCKING)*
- **AC-GVR-STATE-4**: All three states are visually distinguishable from each other and from ocean in a single GLOBE_OVERVIEW screenshot with all five territories in different states. *(BLOCKING)*

**Ink-Flood Animation**

- **AC-GVR-FLOOD-1**: When a territory transitions to SECURED, faction pigment floods from territory borders inward and completes within INK_FLOOD_DURATION ± 50ms (default tolerance: 300ms ± 50ms). *(BLOCKING)*
- **AC-GVR-FLOOD-2**: When a SECURED territory transitions to CONTESTED or NEUTRAL, pigment drains over the same duration. The linen or grey-brown state is fully restored at drain completion. *(BLOCKING)*
- **AC-GVR-FLOOD-3**: If a territory transitions mid-flood (e.g., NEUTRAL→SECURED→CONTESTED before fill completes), the drain begins from the current partial fill value, not from 1.0. No visual snap. *(BLOCKING)*
- **AC-GVR-FLOOD-4**: The ink-flood fill front appears organic and border-originating, not a wipe or radial fill. Reviewed by Art Director sign-off after first implementation. *(ADVISORY)*

**Camera Arc-Lift**

- **AC-GVR-CAM-1**: Clicking a valid territory in GLOBE_OVERVIEW emits `territory_entry_requested(territory_id)` and begins camera arc-lift. *(BLOCKING)*
- **AC-GVR-CAM-2**: Camera arc-lift completes within ARC_DURATION ± 100ms (default tolerance: 500ms ± 100ms) and emits `territory_entry_entered(territory_id)` on completion. Territory Entry View (#19) receives the signal and mounts its grid CanvasLayer. *(BLOCKING)*
- **AC-GVR-CAM-3**: While `_is_transitioning` is `true`, additional territory click events are silently ignored (no double-arc, no arc interrupt). *(BLOCKING)*
- **AC-GVR-CAM-4**: Clicking ocean (territory ID = 0 in the territory ID map) does not emit `territory_entry_requested` and does not begin an arc-lift. *(BLOCKING)*
- **AC-GVR-CAM-5**: Back action from TERRITORY_ENTRY triggers the return arc and emits `territory_entry_exited()` on completion. Territory Entry View (#19) unmounts its grid CanvasLayer in response. *(BLOCKING)*
- **AC-GVR-CAM-6** *(G-9a)*: While in TERRITORY_ENTRY state, receiving `territory_entry_requested(new_id)` from TEV (a) emits `territory_entry_exited()`, (b) arcs camera directly to the new territory centroid, and (c) emits `territory_entry_entered(new_id)` on arc completion. GVR state remains TERRITORY_ENTRY throughout; no GLOBE_OVERVIEW transition occurs. *(BLOCKING)*

**Colorblind Mode**

- **AC-GVR-CB-1**: With `colorblind_mode = true` and both factions in SECURED territories, each faction's territory shows a distinct pattern overlay (not only distinct pigment). The patterns are distinguishable without using color as the sole differentiator. *(BLOCKING)*
- **AC-GVR-CB-2**: With `colorblind_mode = false`, no pattern overlay is visible on any territory. *(BLOCKING)*
- **AC-GVR-CB-3**: NEUTRAL and CONTESTED territories display no pattern overlay in either colorblind mode setting. *(BLOCKING)*

**Mood Lighting**

- **AC-GVR-MOOD-1**: Entering GLOBE_OVERVIEW applies the GLOBE_OVERVIEW WorldEnvironment configuration. Entering TERRITORY_ENTRY applies the TERRITORY_ENTRY configuration. Verified by inspecting WorldEnvironment `ambient_light_color` in each state. *(BLOCKING)*
- **AC-GVR-MOOD-2**: On `victory_achieved`, WorldEnvironment switches to VICTORY mood configuration. No gameplay inputs can override VICTORY mood once set. *(BLOCKING)*

**Victory State**

- **AC-GVR-VIC-1**: On `victory_achieved`, Globe View transitions to VICTORY state. Territory click events do not trigger arc-lift in VICTORY state. *(BLOCKING)*
- **AC-GVR-VIC-2**: `victory_achieved` received while `_is_transitioning` is `true` stops the arc immediately; `territory_entry_entered` is NOT emitted; Territory Entry View does not mount its CanvasLayer. *(BLOCKING)*

**Performance**

- **AC-GVR-PERF-1**: Globe mesh produces exactly 1 draw call in Compatibility renderer, verified via Godot's Rendering → Frame Profiler. *(BLOCKING)*
- **AC-GVR-PERF-2**: Frame rate remains at ≥60fps during simultaneous ink-flood animations on all 5 territories, measured in Chrome browser on web export with Godot performance monitor. *(BLOCKING)*

## Open Questions

**OQ-GV-1 (RESOLVED)**: LUT texture dimensions — resolved as 256×1 (FORMAT_RGB8). MVP uses pixels 0–4; remainder reserved for future territory growth. No shader changes needed to accommodate additional territories.

**OQ-GV-2 (RESOLVED)**: Territory ID map format — resolved as FORMAT_R8 equirectangular, index 0=ocean, 1–5=territory. Ocean fragments return 0 and receive NEUTRAL rendering treatment in the shader.

**OQ-GV-3 (RESOLVED)**: Grid overlay ownership — resolved as Territory Entry View (#19) owns the grid as a CanvasLayer. Globe View emits `territory_entry_entered(territory_id)` and `territory_entry_exited()`. Globe View Rendering has zero grid logic.

**OQ-GV-4 (OPEN — HIGH RISK)**: WorldEnvironment mood lighting in WebGL2 / Compatibility renderer. The 7-state mood system relies on `ambient_light_color` and `background_color` swaps in Godot 4.6's Compatibility renderer. The exact behavior of `WorldEnvironment` properties under WebGL2 (web export) is a post-LLM-cutoff knowledge gap (Godot 4.4–4.6 were released after training data cutoff). **Must be empirically verified in an actual Chrome browser on web export before committing to the mood lighting implementation.** If `ambient_light_color` does not work as expected in Compatibility/WebGL2, an alternative approach (2D CanvasLayer tinted overlay at low opacity, or a custom sky shader) will be needed. This should be the first shader test in the GVR prototype milestone.

**OQ-GV-5 (OPEN — BLOCKING for ink-flood)**: Border distance field mask pre-baking workflow. The ink-flood animation requires one per-territory FORMAT_R8 equirectangular texture (border distance field). This is an art pipeline asset baked offline — not generated at runtime. The workflow (tool, format, validation, Godot import pipeline integration) is undefined. An Architecture Decision Record (ADR) is needed before GVR implementation begins. Blocking milestone: first playable ink-flood animation.

**OQ-GV-6 (RESOLVED)**: LUT territory count ceiling — resolved. 256-pixel LUT handles up to 255 territories. FORMAT_R8 territory ID map handles up to 255 territory indices. MVP headroom is sufficient for any foreseeable territory count increase.

**OQ-GV-7 (RESOLVED)**: Territory Entry zoom trigger — resolved as player click/tap in GLOBE_OVERVIEW. Raycast → territory ID map → `territory_entry_requested`. Automatic zoom-on-start is not used in MVP.

**OQ-GV-8 (OPEN — requires playtest)**: `ARC_HEIGHT` bezier control point elevation. The camera arc-lift uses a cubic bezier with a control point lifted above the globe surface midpoint (F-GVR-5). The exact elevation must be calibrated by feel in a playable prototype. Starting point: 1.2× globe radius above the midpoint, tune down.

**OQ-GV-9 (OPEN — requires playtest)**: Globe rotation speed (`GLOBE_ROTATION_SPEED` — TK-GVR-5). Default value must be tuned empirically in the first playable build. Target feel: "one full horizontal swipe should rotate the globe approximately 180°." Cannot be estimated without touch input testing.

**OQ-GV-10 (OPEN — deferred to Tier 2)**: Territory name labels in GLOBE_OVERVIEW. Players identify territories at globe distance by geographic shape and faction pigment. Dynamic name labels are deferred to Tier 2. If legibility testing reveals players cannot reliably distinguish territories by shape, this must be elevated to MVP. Revisit at first playtesting session.

**OQ-GV-11 (OPEN — needs art + accessibility input)**: Pattern atlas texture design. Colorblind mode requires 5 distinct patterns (pattern_index 1–5). Pattern design must be specified by the Art Director and validated for colorblind accessibility before AC-GVR-CB-1 can pass. Blocking milestone: colorblind mode complete.

---

> **CD-GDD-ALIGN Watch Items (APPROVED 2026-05-03)**
>
> **C1 — VICTORY + CAPITAL_CONQUEST_IMMINENT mood lerp (Tier 2 priority)**: Instant WorldEnvironment swaps are acceptable for low-stakes mood transitions (MAIN_MENU, GLOBE_OVERVIEW). VICTORY and CAPITAL_CONQUEST_IMMINENT are the two highest-emotion moments in the game — instant swap here risks feeling cheap. Producer should track lerp specifically for these two states as an elevated Tier 2 priority, not the full 7-state lerp set.
>
> **C2 — Territory name label deferral at scale**: OQ-GV-10 (labels deferred to Tier 2) is acceptable for MVP with 5 iconic real-world territories (Iberia, Anatolia, etc. are shape-distinguishable). This assumption breaks when territory count grows beyond ~8 or when any non-iconic territory is added. Re-evaluate at territory count expansion — Pillar 4 design test requires recognizing which territory is contested from a screenshot.
>
> **C3 — Distance field baking process risk**: OQ-GV-5 (border distance field ADR) carries a Tier 2 expansion risk: if the baking workflow is manual-per-territory, it constrains how cheaply territories can be added. Surface to Technical Director and Producer when ADR is written.

---

## G-12 Addendum — `request_minimap_snapshot()` API (2026-05-03)

*Required by Globe Overview Minimap GDD (Section C, Interactions with Other Systems)*

**GVR must expose a public method `request_minimap_snapshot()` that returns a `ViewportTexture` of the globe rendered from a fixed north-up orthographic camera.**

**Method signature:**
```gdscript
func request_minimap_snapshot() -> ViewportTexture
```

**Implementation requirements:**

1. **Dedicated offscreen SubViewport**: GVR owns and manages a SubViewport that is not the primary game viewport. This SubViewport contains:
   - A `Camera3D` aimed straight down the world-space Y-axis (orthographic projection, globe-spanning orthogonal size)
   - A `MeshInstance3D` that shares the same globe mesh resource as the main globe, but has a **fixed transform that is never modified by player input**
   - The same material setup as the main globe (faction pigment LUT, terrain map, etc.)

2. **Ownership color synchronization**: When GVR updates the main globe's LUT in response to `ownership_changed`, it must apply the same update to the dedicated minimap MeshInstance3D. Both instances must reflect identical ownership state before any snapshot is requested.

3. **Snapshot trigger sequence** (guards against material-change race conditions):
   - Apply LUT update to minimap MeshInstance3D
   - `await get_tree().process_frame` (one frame — ensures material is committed before render)
   - Set `SubViewport.render_target_update_mode = SubViewport.UPDATE_ONCE`
   - Return `SubViewport.get_texture()`

4. **No side effects**: Calling `request_minimap_snapshot()` must not:
   - Affect the primary viewport or main game camera
   - Interrupt or cancel any in-progress GVR arc Tween
   - Emit any GVR signals
   - Modify any LUT state beyond what was already applied by the ownership-change handler

5. **Initial call on match start**: GVR must also be callable on `territory_state_initialized` before any `ownership_changed` has fired (to establish the initial minimap texture showing starting board state).

**Technical note (VERIFY IN ENGINE)**: The one-frame await guards against a race condition where material changes are queued but not committed when `UPDATE_ONCE` fires. In Godot 4.6/WebGL2, this await is the safe default. If prototype testing confirms the await is unnecessary (material updates are synchronous), it may be removed. Also verify that two MeshInstance3D nodes sharing the same mesh resource support independent material overrides in Compatibility renderer before committing to this architecture.
