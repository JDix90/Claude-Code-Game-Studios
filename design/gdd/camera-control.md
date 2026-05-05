# Camera Control

> **Status**: Complete — CD-GDD-ALIGN CONCERNS (accepted) 2026-05-03
> **Author**: User + Agents
> **Last Updated**: 2026-05-03
> **Implements Pillar**: 1 (At a Glance the World), 4 (Decisive Inputs)

## Overview

Camera Control defines the fixed camera position and field-of-view for each of Empire Globe's two visual states — Globe Overview and Territory Entry — and translates globe-drag input into globe mesh rotation with configurable sensitivity, inertia, and a velocity ceiling. Because the camera is stationary (GV-16: the globe rotates, the camera does not), this system's output is a set of authoritative constants: the arc control-point height and arc termination offset that Globe View Rendering uses when animating territory-transition arcs, and the above-centroid camera height that Territory Entry View requires for stable cell-to-screen projection. On the player side, Camera Control is the physical feel of the globe — the heft of a drag, the coast of inertia after the cursor lifts, and the clean lock of the view as the territory arc completes. Without it, GVR has no trajectory parameters to compute arc paths, TEV has no stable projection plane, and globe rotation has no physical weight to give the world mass.

## Player Fantasy

Camera Control is the felt presence of the world itself. When the player pushes the globe it responds with mass — coasting, slowing, settling with intent. The power fantasy is **considered command**: the quiet authority of a strategist who reads before they act. A player who is behind on territory count does not panic; they push the globe westward, let it coast to a stop, find the thin border where the opponent's pigment bleeds against their own, and commit. The world holds still for a commander who has decided.

This system serves two pillars directly. **Pillar 1 (At a Glance the World)**: the fixed camera is what makes the globe overview readable — because the camera does not move, the player's eye does not re-orient; the globe rotates and the strategic picture assembles itself. **Pillar 4 (Decisive Inputs)**: globe-drag is single-purpose — it rotates the globe and does nothing else. The velocity ceiling and inertia make the gesture predictable; the same push produces the same rotation every time. It also serves **Pillar 2** secondarily: the deliberate weight of the globe discourages frantic spinning — feel as game design, not tutorial text.

The indirect layer: Camera Control's constants — arc height, arc offset, above-centroid height — define whether transitions feel smooth and whether grid cells project cleanly onto screen. Players never name these values, but they experience their absence immediately: a floaty globe, a jittery territory lock, a grid that swims. Getting them right is invisible. Getting them wrong is all anyone talks about. The arc is the globe presenting the territory — the camera does not lean in; the world rises to meet the commander who has decided.

**First 10 seconds (design target for all tuning)**: The player's first interaction with Empire Globe is the globe itself. They grab it, push it, and the world rotates with mass. Before their first claim, they have read the board — both starting territories visible simultaneously, the opponent's faction pigment visible across the globe — and chosen their first border to push. This moment is the creative target for all Camera Control tuning: ROTATION_SENSITIVITY, INERTIA_FRICTION_RATE, ARC_HEIGHT, and CAMERA_DISTANCE are all calibrated to make that first 10 seconds feel like commanding a world, not operating a camera.

## Detailed Design

### Core Rules

**Fixed Camera Architecture**

**CC-1 — Fixed camera; globe rotates (GV-16 design rule)**: The Camera3D occupies a fixed position in world space and does not translate or rotate at runtime. All player-driven spatial navigation is achieved by rotating the globe mesh. This constraint is non-negotiable — TEV, GVR, and Pathfinding all depend on camera stability. Any proposal to animate the camera at runtime requires a full cross-GDD impact assessment.

---

**CC-2 — Globe Overview camera is defined by three parameters**:
- `CAMERA_DISTANCE` — world-unit distance from the world origin (globe center) to Camera3D along the positive-Z axis. At the default value, all territories owned or contested by the local player must fit simultaneously in the camera's FOV without requiring globe rotation.
- `CAMERA_ELEVATION_ANGLE` — degrees above the globe equator. Target feel: a strategist looking slightly downward at a globe on a table (not top-down, not equatorial). Initial range: 20°–30°; establish empirically.
- `GLOBE_OVERVIEW_FOV` — Camera3D `fov` in degrees. Flatter perspective (lower FOV) reinforces the "physical artifact" aesthetic. Range 25°–70°; hard floor 25° (clipping risk), hard ceiling 70° (globe reads as a 3D model, not a physical object). Initial value: 40°–50°.

---

**CC-3 — Territory Entry camera height is defined by `CAMERA_HEIGHT_ABOVE_CENTROID`**: In TERRITORY_ENTRY, GVR rotates the globe mesh until the selected territory's centroid (in world space after the globe's transform is applied) arrives at a fixed focal point in front of the camera — the `TERRITORY_FOCUS_POINT`. This is a fixed world-space position; the camera does not move. Camera Control owns `CAMERA_HEIGHT_ABOVE_CENTROID`: the scalar distance along the centroid's surface normal that defines where `TERRITORY_FOCUS_POINT` is relative to the globe surface. All cells of the focal territory must be visible at this distance. If a territory's cell extent would exceed the FOV cone, a per-territory override (`CAMERA_HEIGHT_OVERRIDE[territory_id]`) is reserved as an escape hatch.

**CC-4 — Territory Entry camera facing**: The camera points from its fixed position toward the globe center. Because the camera is displaced outward along the centroid's surface normal (CC-3), "toward globe center" is equivalent to looking straight down the surface normal at the centroid. Up-vector aligns with world-up. No tilt, no lateral offset. This rule is required for TEV's cell-to-screen projection (F-TEV-1) to produce symmetric, non-distorted results centered on the territory.

**CC-5 — FOV is constant across all states**: Camera3D `fov` is set once at session start and does not change at runtime. The perceived zoom into a territory is achieved entirely by globe mesh rotation (bringing the territory centroid to `TERRITORY_FOCUS_POINT`), not by FOV change or camera movement. A varying FOV would constitute a camera animation — a violation of GV-16 — and would invalidate TEV's cell projection at the moment `territory_entry_entered` fires. Any Tier-2 aesthetic FOV zoom requires an explicit settle guard on `territory_entry_entered` and must update both this GDD and the GVR GDD.

**CC-6 — Camera is always settled**: Because the camera never moves (GV-16) and FOV is constant (CC-5), no settle period is required before `territory_entry_entered` fires. GVR emits the signal as soon as the arc Tween completes; Camera Control requires no additional guard.

---

**Globe Rotation Input**

**CC-7 — Drag maps to globe mesh angular velocity**: Horizontal drag (screen Δx) → globe mesh yaw (Y-axis rotation). Vertical drag (Δy) → globe mesh pitch (X-axis rotation). Magnitude: `drag_delta_px × ROTATION_SENSITIVITY` degrees/pixel. Applied to the globe mesh's rotation — never to the camera.

**CC-8 — Globe rotation drag threshold is 8px**: Camera Control overrides the Input System's global `DRAG_THRESHOLD_PX = 4` for the `camera_rotate` action. Mouse-press + move of < 8px → click event (not suppressed). ≥ 8px → globe rotation drag begins; the corresponding click event is suppressed. The Input System GDD requires a G-10 addendum: "`camera_rotate` uses `CAMERA_DRAG_THRESHOLD_PX = 8` in place of the global `DRAG_THRESHOLD_PX`." The 0–8px classification window produces no visual feedback — intentional; mid-gesture feedback would be visually noisy.

**CC-9 — Pitch clamping**: Globe mesh X-rotation is clamped to `[−PITCH_CLAMP_DEGREES, +PITCH_CLAMP_DEGREES]`. Default: ±80°. At the clamp boundary, further vertical drag in that direction is discarded silently (no rubber-banding). Yaw (Y-rotation) is unclamped — the globe rotates freely in the horizontal plane.

**CC-10 — Free orientation; `camera_reset` restores north-up**: Globe orientation is retained after any drag or inertia coast — no auto-snap on release. The `camera_reset` input action (bound in the Input System GDD) returns the globe mesh to canonical orientation: north pole aligned with world Y-up, prime meridian facing the camera. `camera_reset` does not move the camera (there is nothing to reset given GV-16). Free orientation prioritizes the tactile-object metaphor over canonical readability — players who lose their bearings use `camera_reset` to recover. This is intentional: auto-snap would feel like the globe correcting the player rather than responding to them.

---

**Inertia and Velocity Ceiling**

**CC-11 — Inertia after drag release (linear friction model)**: On mouse-button release after a globe rotation drag, the globe mesh continues rotating at the release velocity and decelerates at a constant rate per second:
```
angular_velocity -= INERTIA_FRICTION_RATE × delta
```
Applied per physics frame using `delta` (frame-rate independent). Yaw and pitch velocities are tracked and decayed independently. Pitch velocity remains subject to `PITCH_CLAMP_DEGREES` during inertia coast. Globe stops when `angular_velocity.length() ≤ VELOCITY_STOP_THRESHOLD`. Release velocity = average of drag-delta magnitudes over the last `INERTIA_SAMPLE_FRAMES` frames (default: 3) to smooth single-frame spikes.

**CC-12 — Velocity ceiling**: Globe rotation speed is capped at `ROTATION_MAX_DEGREES_PER_SECOND`, applied component-wise (yaw and pitch independently). Enforced at drag-input time and throughout the inertia coast. Excess above the ceiling is discarded silently. The ceiling must sit above the 95th-percentile of normal-play drag speeds — if players feel the ceiling during ordinary play, the value is wrong and must be raised.

---

**Arc Constants (owned here, consumed by GVR)**

**CC-13 — ARC_HEIGHT**: Owned by Camera Control; consumed by GVR's cubic bezier arc formula (F-GVR-5):
```
P1 = (P0 + P2) / 2.0 + Vector3.UP * ARC_HEIGHT
```
`ARC_HEIGHT = 0.0` → straight-line interpolation. Too large → dramatic lift that extends apparent arc duration. GVR must read this constant from Camera Control; it must not hardcode an alternative. Default value and tuning range in Section G (Tuning Knobs).

**CC-14 — CAMERA_OFFSET is derived per territory**: The arc destination `P2` in F-GVR-5 is `territory_centroid_world_pos + CAMERA_OFFSET`. Because the camera points radially inward (CC-4), `CAMERA_OFFSET` for a given territory equals `surface_normal_at_centroid × CAMERA_HEIGHT_ABOVE_CENTROID` — derived at runtime from that territory's centroid normal vector. Camera Control owns `CAMERA_HEIGHT_ABOVE_CENTROID` as the tunable scalar; the per-territory vector derivation is an implementation detail. The label "CAMERA_OFFSET" in F-GVR-5 refers to this derived vector, not a single global constant.

---

**Input Gating**

**CC-15 — Globe rotation locked during ARC_TRANSIT**: Globe rotation input is fully suppressed while GVR's `_is_transitioning = true`. If a drag is in-progress when a transition begins, it is cut: angular velocity is zeroed, inertia state is cleared. No globe rotation occurs between `territory_entry_requested` and `territory_entry_entered`, or during the back-arc.

**CC-16 — Globe rotation locked in TERRITORY_ENTRY**: Globe rotation is fully locked from `territory_entry_entered` until `territory_entry_exited`. Design rationale: the camera is fixed at `TERRITORY_FOCUS_POINT`; globe rotation in TERRITORY_ENTRY would drift the territory out of frame and invalidate cell projection. Immediate strategic context is provided by adjacent territory name labels (TEV-14) and by the Back action (0.5s arc to Globe Overview). For continuous Pillar-1 coverage — the ability to read the full board state without exiting TERRITORY_ENTRY — a Globe Overview Minimap (#34) is required. **#34 Globe Overview Minimap is a Tier 1 (MVP) system** (elevated from Tier 2 per CD-GDD-ALIGN on 2026-05-03): Pillar 1 ("At a Glance the World") must hold during TERRITORY_ENTRY, not only during Globe Overview.

**CC-17 — Focus-loss clears drag state**: On `NOTIFICATION_WM_WINDOW_FOCUS_OUT` (player alt-tabs or browser loses focus mid-drag), Camera Control immediately zeros `angular_velocity` and resets drag-tracking to idle. Prevents runaway globe rotation on refocus. Mirrors Input System GDD rule E-12.

---

### States and Transitions

Camera Control's modes mirror GVR's state machine. Camera Control is not an independent state machine — it is a behavioral layer that reconfigures in response to GVR signals.

| CC State | GVR State | Globe Rotation | Arc Active | Active Parameters | Entry Signal | Exit Signal |
|---|---|---|---|---|---|---|
| `CC_GLOBE` | `GLOBE_OVERVIEW` | ✅ Active | ❌ | CAMERA_DISTANCE, CAMERA_ELEVATION_ANGLE, GLOBE_OVERVIEW_FOV, ROTATION_SENSITIVITY, INERTIA_FRICTION_RATE, ROTATION_MAX_DEGREES_PER_SECOND | `territory_entry_exited()` / session start | `territory_entry_requested(id)` → CC_TRANSITIONING |
| `CC_TRANSITIONING` | `ARC_TRANSIT` | ❌ Suppressed | ✅ GVR-driven | ARC_HEIGHT, CAMERA_OFFSET (per-territory) | `territory_entry_requested` or back-arc begins | `territory_entry_entered(id)` → CC_TERRITORY; `territory_entry_exited()` → CC_GLOBE |
| `CC_TERRITORY` | `TERRITORY_ENTRY` | ❌ Locked (CC-16) | ❌ | CAMERA_HEIGHT_ABOVE_CENTROID, GLOBE_OVERVIEW_FOV (shared), CAMERA_OFFSET (per-territory) | `territory_entry_entered(id)` | `territory_entry_exited()` → CC_TRANSITIONING; `territory_entry_requested(new_id)` → CC_TRANSITIONING (direct switch GV-21) |
| `CC_VICTORY` | `VICTORY` | ❌ Locked | ❌ | Globe Overview params | `victory_achieved(winner, reason)` | Match scene destroyed |

Signal subscriptions: `territory_entry_requested`, `territory_entry_entered`, `territory_entry_exited`, `victory_achieved`. **Camera Control emits no signals — it is a pure consumer.**

---

### Interactions with Other Systems

| System | Data / Signal | Direction | Notes |
|---|---|---|---|
| Globe View Rendering (#18) | `territory_entry_requested(id)`, `territory_entry_entered(id)`, `territory_entry_exited()` | GVR → CC | CC changes mode in response to GVR state transitions |
| Globe View Rendering (#18) | `ARC_HEIGHT`, `CAMERA_OFFSET` (per-territory) | CC → GVR | GVR reads CC's constants in F-GVR-5; must not hardcode alternatives |
| Territory Entry View (#19) | Relies on `territory_entry_entered` (via GVR) being emitted only after camera is stable | GVR → TEV (CC-6 guarantees stability) | F-TEV-1 cell projection depends on this guarantee |
| Input System (#6) | `camera_rotate` (pre-discriminated drag event), `camera_reset` action | Input → CC | CC reads resolved actions only; CAMERA_DRAG_THRESHOLD_PX = 8 — G-10 addendum required in Input System GDD |
| Map Data (#4) | `centroid: Vector3` per territory | Map Data → CC (via GVR) | Centroid world-pos used to derive per-territory CAMERA_OFFSET |
| Win Condition Tracker (#16) | `victory_achieved(winner, reason)` | WCT → CC | CC enters CC_VICTORY; inertia state cleared |

## Formulas

**F-CC-1 — Globe rotation angular velocity**

Applied per drag event (frame-rate independent via raw delta):
```
yaw_velocity   += delta_x_px × ROTATION_SENSITIVITY   [degrees/frame, pre-ceiling]
pitch_velocity += delta_y_px × ROTATION_SENSITIVITY   [degrees/frame, pre-ceiling]

yaw_velocity   = clamp(yaw_velocity,   −ROTATION_MAX_DEG_PER_SEC, ROTATION_MAX_DEG_PER_SEC)
pitch_velocity = clamp(pitch_velocity, −ROTATION_MAX_DEG_PER_SEC, ROTATION_MAX_DEG_PER_SEC)
pitch_velocity = clamp(pitch_velocity, −PITCH_CLAMP_DEGREES − current_pitch, PITCH_CLAMP_DEGREES − current_pitch)
```
The final pitch clamp prevents overshoot when approaching the pole boundary.

---

**F-CC-2 — Inertia deceleration (linear friction)**

Applied every physics frame while `angular_velocity.length() > VELOCITY_STOP_THRESHOLD`:
```
angular_velocity -= angular_velocity.normalized() × INERTIA_FRICTION_RATE × delta

if angular_velocity.length() ≤ VELOCITY_STOP_THRESHOLD:
    angular_velocity = Vector2.ZERO    [clean stop; no oscillation]
```
Release velocity = mean of last `INERTIA_SAMPLE_FRAMES` drag-delta magnitudes (default: 3 frames).

---

**F-CC-3 — CAMERA_OFFSET derivation (per territory)**

Derived at runtime when entering TERRITORY_ENTRY for a given territory:
```
centroid_world_pos  = globe_mesh.global_transform * territory.centroid_local_pos
surface_normal      = centroid_world_pos.normalized()           [radially outward from globe center]
CAMERA_OFFSET       = surface_normal × CAMERA_HEIGHT_ABOVE_CENTROID

P2 (arc destination) = centroid_world_pos + CAMERA_OFFSET      [supplied to GVR F-GVR-5]
```

---

**F-CC-4 — ARC_HEIGHT usage in GVR bezier (interface reference)**

This formula is owned by GVR (F-GVR-5). Reproduced here to document Camera Control's interface:
```
P0 = camera_position              [fixed; never changes]
P2 = centroid_world_pos + CAMERA_OFFSET   [from F-CC-3, supplied by Camera Control]
P1 = (P0 + P2) / 2.0 + Vector3.UP * ARC_HEIGHT    [Camera Control supplies ARC_HEIGHT]

arc_pos(t) = (1−t)² × P0 + 2(1−t)t × P1 + t² × P2   [t ∈ [0,1] over ARC_DURATION]
```
Camera Control's owned inputs to GVR: `ARC_HEIGHT` (constant) and `P2` (per-territory, via F-CC-3).

---

**F-CC-5 — Globe mesh rotation application**

Applied every physics frame in `CC_GLOBE` state (when not transitioning):
```
globe_mesh.rotation.y += yaw_velocity   × delta
globe_mesh.rotation.x += pitch_velocity × delta
globe_mesh.rotation.x  = clamp(globe_mesh.rotation.x, −PITCH_CLAMP_DEGREES, +PITCH_CLAMP_DEGREES)
```
All formulas use `delta` from `_physics_process` for frame-rate independence on the Web/Compatibility target.

## Edge Cases

**E-CC-1 — Drag begins at transition boundary**: Player initiates a drag gesture (< 8px moved) and a territory arc transition begins mid-gesture (e.g., player clicked a territory name label and the drag started simultaneously). The arc takes priority: CC-15 cuts the in-progress drag immediately. Angular velocity is zeroed. The < 8px drag is under the classification threshold — it is already treated as a click event, so no double-action risk.

**E-CC-2 — `camera_reset` during inertia coast**: Player triggers `camera_reset` while the globe is still coasting. Camera Control clears angular velocity immediately and snaps the globe mesh to canonical north-up orientation in one frame (no tween). Inertia state is zeroed — the globe does not resume coasting after the reset.

**E-CC-3 — `camera_reset` during ARC_TRANSIT**: Player triggers `camera_reset` while an arc transition is in progress. `camera_reset` is ignored for the duration of the arc (`CC_TRANSITIONING` state). The Input System routing layer discards this action in this state. No globe orientation change is applied until the arc completes and Camera Control returns to `CC_GLOBE`.

**E-CC-4 — Oversized territory exceeds FOV cone at `CAMERA_HEIGHT_ABOVE_CENTROID`**: If a territory's outermost cells project outside the camera's FOV at the default height, the territory is not fully visible in TERRITORY_ENTRY. Resolution: Map Data holds a per-territory `CAMERA_HEIGHT_OVERRIDE[territory_id]` that Camera Control uses instead of the global scalar for that territory. If no override is set, the territory clips at the screen edge. This must be caught during level-design review — no runtime fallback reframes the camera (that would violate GV-16).

**E-CC-5 — `camera_reset` during TERRITORY_ENTRY**: Globe rotation is locked in `CC_TERRITORY` (CC-16), so resetting orientation has no meaningful effect — the globe's orientation relative to the camera is irrelevant while the territory centroid is pinned at `TERRITORY_FOCUS_POINT`. `camera_reset` is a no-op in `CC_TERRITORY`. The globe's canonical orientation is preserved for return to Globe Overview.

**E-CC-6 — Direct territory switch re-derives CAMERA_OFFSET**: When the player clicks an adjacent territory name label in TERRITORY_ENTRY (TEV-14), `territory_entry_requested(new_id)` fires. Camera Control transitions `CC_TERRITORY` → `CC_TRANSITIONING` and re-derives CAMERA_OFFSET via F-CC-3 for the new territory's centroid normal. The previous CAMERA_OFFSET is discarded. GVR's arc goes directly centroid-to-centroid without returning to Globe Overview (GV-21).

**E-CC-7 — Velocity undershoot on slow frame**: On a jank frame (browser tab deprioritization), `INERTIA_FRICTION_RATE × delta` may overshoot the remaining velocity, producing a negative magnitude after subtraction. Guard: after applying the friction step, if `angular_velocity.length() ≤ VELOCITY_STOP_THRESHOLD`, set `angular_velocity = Vector2.ZERO` (clean stop). This prevents a sign-flip that would cause the globe to briefly rotate backward before the threshold check fires.

**E-CC-8 — Match start: no arc history**: At session start, Camera Control enters `CC_GLOBE` with the globe at canonical north-up orientation and camera at GLOBE_OVERVIEW position. `CAMERA_OFFSET` is undefined until the first `territory_entry_requested`. No code path may query CAMERA_OFFSET while in `CC_GLOBE` state.

**E-CC-9 — `victory_achieved` fires during arc or TERRITORY_ENTRY**: Camera Control clears inertia state and enters `CC_VICTORY` immediately regardless of current state. The arc is abandoned (GVR also transitions to VICTORY on this signal). No terminal cleanup is required — the match scene is destroyed by the Game Session Lifecycle (#1).

## Dependencies

### Upstream (systems Camera Control reads from)

- **Globe View Rendering (#18)** — CC subscribes to GVR's `territory_entry_requested`, `territory_entry_entered`, and `territory_entry_exited` signals to change operational mode. CC reads GVR's `_is_transitioning` flag to gate globe rotation input (CC-15). GVR in turn reads Camera Control's `ARC_HEIGHT` and per-territory `CAMERA_OFFSET` in F-GVR-5 — this is a bidirectional interface. GVR constraints on CC: GV-16 (fixed camera, non-negotiable), TK-GVR-2 (ARC_DURATION owned by GVR — CC must not assume or override timing).

- **Input System (#6)** — CC receives the pre-discriminated `camera_rotate` action (horizontal/vertical drag delta) and the `camera_reset` action. CC does not read raw input events. **G-10 addendum required**: the Input System GDD must document that `camera_rotate` uses `CAMERA_DRAG_THRESHOLD_PX = 8`, overriding the global `DRAG_THRESHOLD_PX = 4`. CC also mirrors Input System rule E-12 (browser focus-loss behavior) in its own inertia state via CC-17.

- **Map Data (#4)** — Territory centroid positions (`get_territory(id).centroid`, transformed to world space via globe mesh transform) are used to derive per-territory `CAMERA_OFFSET` (F-CC-3). Without centroid data, CC cannot compute arc destinations.

- **Win Condition Tracker (#16)** — CC subscribes to `victory_achieved(winner, reason)` to enter `CC_VICTORY` and clear inertia state.

### Downstream (systems that depend on Camera Control)

- **Globe View Rendering (#18)** — GVR reads `ARC_HEIGHT` and `CAMERA_OFFSET` (per-territory) as constants owned by Camera Control. GVR's arc formula F-GVR-5 is undefined without these inputs. GVR must not hardcode alternative values.

- **Territory Entry View (#19)** — TEV's cell-to-screen projection (F-TEV-1: `Camera3D.unproject_position()`) requires the camera to be at a fixed, known position before TEV renders. Camera Control provides this guarantee structurally via CC-6 (camera is always settled; `territory_entry_entered` fires only after arc completion). TEV has no direct signal dependency on CC — the guarantee is architectural.

### Cross-system constraint

The 8px drag threshold decision (CC-8) requires the Input System GDD to be updated before the `camera_rotate` action is implemented. This is tracked as addendum G-10 (see Open Questions).

## Tuning Knobs

> **Feel reference for inertia calibration**: Target feel is a 12-inch physical desk globe given a firm push — rotates approximately 90° and coasts to a stop in ~1.5 seconds. Not a beach ball (too floaty, coast too long), not a fidget spinner (too fast, too frictionless). These two failure modes name the opposite ends of the acceptable inertia range.

### Camera Positioning

| Knob | Default | Safe Range | Notes |
|---|---|---|---|
| `CAMERA_DISTANCE` | TBD — establish empirically in prototype | — | Distance (world units) from globe center to Camera3D. All player territories must be simultaneously visible at the default value. |
| `CAMERA_ELEVATION_ANGLE` | 25° | 15°–40° | Degrees above equator. Below 15°: globe reads as a flat map. Above 40°: loses "globe on a table" feel. |
| `GLOBE_OVERVIEW_FOV` | 45° | 25°–70° | Camera3D `fov` in degrees. Hard floor 25° (clipping risk). Hard ceiling 70° (globe reads as a 3D model, not a physical object). Tune for platform aspect ratio. |
| `CAMERA_HEIGHT_ABOVE_CENTROID` | TBD — establish empirically in prototype | — | Scalar distance along centroid surface normal in TERRITORY_ENTRY. All focal territory cells must be visible. Per-territory overrides via `CAMERA_HEIGHT_OVERRIDE[territory_id]`. |

### Globe Rotation

| Knob | Default | Safe Range | Notes |
|---|---|---|---|
| `ROTATION_SENSITIVITY` | 0.25 deg/px | 0.1–0.5 deg/px | Below 0.1: feels like fighting the globe. Above 0.5: small mouse movements rotate too far. |
| `PITCH_CLAMP_DEGREES` | 80° | 60°–89° | Globe pitch clamp (prevents pole flip). Below 60°: polar territories may be unreachable. Do not set above 89°. |
| `CAMERA_DRAG_THRESHOLD_PX` | 8 px | 4–16 px | Min drag distance before classifying as globe rotation (not a click). Overrides the Input System's global 4px for the `camera_rotate` action. Flag for accessibility settings slider (Tier 2+). |

### Inertia

Calibrate against the feel reference above. At the defaults: ~120 deg/s release velocity decelerates at 80 deg/s² → ~90° coast in ~1.5 seconds.

| Knob | Default | Safe Range | Notes |
|---|---|---|---|
| `INERTIA_FRICTION_RATE` | 80 deg/s² | 40–200 deg/s² | Linear deceleration rate. Higher = more friction, shorter coast. Primary knob for the desk-globe feel target. |
| `INERTIA_SAMPLE_FRAMES` | 3 frames | 1–6 frames | Frames averaged for release velocity. Lower = snappier; higher = smoother but may underrepresent fast flicks. |
| `VELOCITY_STOP_THRESHOLD` | 1.0 deg/s | 0.1–5.0 deg/s | Below this speed the globe stops cleanly. Higher = earlier stop; lower = longer imperceptible drift. |
| `ROTATION_MAX_DEG_PER_SEC` | 360 deg/s | 180–720 deg/s | Velocity ceiling (component-wise, yaw and pitch independently). Must sit above 95th-percentile of normal-play drag speeds. At 360 deg/s a ceiling-hit takes ~0.5s to decelerate to rest — imperceptible during normal play. |

### Arc

| Knob | Default | Safe Range | Notes |
|---|---|---|---|
| `ARC_HEIGHT` | ~1.0–1.5× globe radius — establish empirically | 0.5–3.0× globe radius | Control-point elevation for GVR bezier (F-GVR-5). 0.0 = straight line (no arc visible). Too large = dramatic lift that extends apparent transition duration. Tune alongside `ARC_DURATION` (owned by GVR, TK-GVR-2). |

## Visual/Audio Requirements

Camera Control owns no rendered visual elements — globe mesh rotation (the visual output of globe drag) is rendered by Globe View Rendering. Camera Control's visual/audio requirements are about the INPUT FEEL: what players see and hear as confirmation that their drag input is registering and the globe is behaving as a physical object.

### Visual Requirements

**V-CC-1 — Drag cursor**: The cursor must change to a grab/pan cursor (closed-hand icon or equivalent) during active globe rotation drag — from the 8px threshold crossing until mouse-button release. During the 0–8px classification window, the cursor remains at the default pointer (no premature grab-cursor). On drag end (inertia begins), the cursor returns to the default pointer — the coasting is autonomous.

**V-CC-2 — No velocity ceiling indicator**: When globe rotation hits `ROTATION_MAX_DEG_PER_SEC`, there is no visual feedback — no shake, no color flash, no indicator. The ceiling is an invisible cap. A visible ceiling indicator would teach players to push harder (gamified feedback), conflicting with Pillar 4 (deliberate navigation, not competitive spinning).

**V-CC-3 — Starting-territory orientation marker**: Because globe orientation is retained after rotation (no auto-snap to north), players need a landmark to re-orient themselves after heavy rotation. The solution is **not** a HUD home button (violates Pillar 4 — redundant affordance). Instead, the player's starting territory must carry a persistent faction-specific visual marker visible from Globe Overview distance — a flag, sigil, or capitol banner. This is an **art-director dependency** that must be resolved before the globe rotation system is considered fully legible. Flagged for Tier 1 art asset production.

**V-CC-4 — No additional visual effects for inertia**: The felt weight of the globe is delivered by the deceleration curve (F-CC-2), not by additional visual layers. No screen shake, motion blur, or particle trail on the rotating globe. The impression of physical mass is the motion alone.

### Audio Requirements

*(All audio cue triggers are owned by Camera Control; audio assets and mixing are owned by Audio Feedback #23.)*

**A-CC-1 — Globe rotation ambient texture**: A soft ambient texture plays during active globe drag and inertia coast. Volume and pitch scale with `angular_velocity.length()` — near-silent at `VELOCITY_STOP_THRESHOLD`, full presence at `ROTATION_MAX_DEG_PER_SEC`. Fades to silence as the globe stops. Tone: subtle surface friction, not mechanical bearing — the globe is a natural object. Must not compete with gameplay sounds; this is a background layer only. When the globe reaches `ROTATION_MAX_DEG_PER_SEC`, the ambient texture may apply a subtle tonal shift (slight density increase or low-register resistance note) to signal the ceiling is engaged — staying in the felt-not-seen audio register. This resolves Pillar 4 ("visually confirmed inputs") without adding a HUD element: the confirmation is audio, not visual.

**A-CC-2 — Globe settle cue**: A brief, very quiet "settle" sound fires when `angular_velocity` hits `VELOCITY_STOP_THRESHOLD`. This is optional — if it calls attention to the stopping mechanism rather than feeling natural, omit it. Audio Director evaluates in prototype.

**A-CC-3 — `camera_reset` cue**: A crisp, short cue fires on `camera_reset`. Tone: compass snap, orientation locked. Communicates "you are now at canonical north." Not a rotation sound — the reset is instantaneous.

**A-CC-4 — No audio for velocity ceiling**: No sound indicates the ceiling has been hit. Silent clamping only (mirrors V-CC-2).

**A-CC-5 — Arc transition audio (owned by GVR)**: The bezier arc produces an audio cue owned by Globe View Rendering (#18), not Camera Control — GVR fires the arc and is the correct owner of the arc audio trigger. Communicate `ARC_HEIGHT` tuning decisions to the Audio Feedback team, as arc height affects the perceived travel distance the audio must match.

## UI Requirements

**I-CC-1 — Drag cursor (implementation spec)**: The cursor management system must handle two cursor states for Camera Control: `default_cursor` (normal arrow) and `grab_cursor` (closed-hand or equivalent). Transition to `grab_cursor` fires when globe rotation drag crosses 8px (CC-8). Return to `default_cursor` fires on mouse-button release (during inertia, the cursor is `default_cursor` — the coasting is autonomous). In `CC_TERRITORY` state, the cursor must remain `default_cursor` over the globe area even if the player holds the mouse button — no grab cursor appears. This cursor behavior is how players discover that globe rotation is unavailable in TERRITORY_ENTRY without requiring a tooltip.

**I-CC-2 — `camera_reset` key binding visibility**: The `camera_reset` action must be discoverable. The keybinding must appear in: (a) the in-game settings/controls screen (UI Shell #21 dependency), and (b) a first-session contextual tooltip in Globe Overview that fires once and dismisses (Tutorial System dependency — deferred). The binding is not shown as a persistent HUD element (Pillar 4 — no redundant affordances). If no Tutorial System exists at MVP, the binding is documentation-only.

**I-CC-3 — Back action visibility in TERRITORY_ENTRY**: When in TERRITORY_ENTRY, the "Back to Globe" action must be visually surfaced. This is owned by Territory Entry View (#19), which manages the TERRITORY_ENTRY HUD. Camera Control's UI requirement is that the Back affordance must correspond to the Escape key binding registered in the Input System (`territory_exit` action). Camera Control owns the camera behavior on `territory_entry_exited`, not the button.

**I-CC-4 — TERRITORY_ENTRY globe-locked visual signal**: When the player is in `CC_TERRITORY` and hovers the globe, no grab cursor appears (I-CC-1). This is the primary signal that globe rotation is unavailable. No additional lock indicator (lock icon, overlay, greyed globe) is shown by default — the cursor behavior alone communicates the state. If playtesting reveals players interpret this as a bug, an ambient lock affordance may be added, but not pre-emptively.

**I-CC-5 — No persistent HUD camera controls**: Camera Control owns no persistent HUD buttons. No home button, no rotation arrows, no zoom controls. All camera interaction is gesture-based (drag) and keybind-based (`camera_reset`). Adding persistent HUD controls requires an explicit design revision with Pillar 4 justification.

**I-CC-6 — First-session globe drag onboarding**: The globe drag gesture and two-state navigation model are not self-evident to first-time players. A minimal first-session onboarding cue is required — an animated drag indicator on the globe that disappears after the player's first successful drag. This is a Tutorial System / UI Shell dependency. *(UX Designer flag — severity: HIGH for first-session retention. Without it, players may not discover globe rotation at all.)*

## Acceptance Criteria

### Camera Parameters

**AC-CC-CAM-1**: In GLOBE_OVERVIEW state, the Camera3D does not translate, rotate, or change its `fov` at any point during a session from start to finish. *(BLOCKING)*

**AC-CC-CAM-2**: At the configured `CAMERA_DISTANCE` and `CAMERA_ELEVATION_ANGLE`, all territories in the starting-position layout are simultaneously visible without requiring globe rotation. *(BLOCKING — verify in prototype with actual territory layout)*

**AC-CC-CAM-3**: In TERRITORY_ENTRY state, all cells of the focal territory are visible within the camera's FOV. For territories with a `CAMERA_HEIGHT_OVERRIDE[id]`, that override is applied rather than the global scalar. *(BLOCKING)*

**AC-CC-CAM-4**: `Camera3D.unproject_position()` returns the same screen coordinate for the same world position at any point during TERRITORY_ENTRY state (i.e., the camera has not moved). *(BLOCKING — required by TEV F-TEV-1)*

### Globe Rotation Input

**AC-CC-DRAG-1**: A mouse drag of exactly 7px from button-down registers as a click event (not globe rotation). A drag of exactly 8px initiates globe rotation and suppresses the click event. *(BLOCKING)*

**AC-CC-DRAG-2**: Horizontal drag produces globe yaw rotation only. Vertical drag produces globe pitch rotation only. Diagonal drag produces proportional yaw + pitch from both components. *(BLOCKING)*

**AC-CC-DRAG-3**: At ±`PITCH_CLAMP_DEGREES`, additional vertical drag in the clamped direction produces no further pitch rotation. The globe does not flip past the poles. *(BLOCKING)*

**AC-CC-DRAG-4**: `camera_reset` returns the globe mesh to canonical north-up orientation in a single frame. Inertia state is zeroed. *(BLOCKING)*

### Inertia

**AC-CC-INER-1**: After mouse-button release during a globe rotation drag, the globe continues rotating and decelerates to a clean stop. No oscillation, no spring-back, no reverse rotation. *(BLOCKING)*

**AC-CC-INER-2**: Globe inertia behavior is consistent across 30fps and 60fps frame rates (within ±5% of coast distance at the same release velocity). Delta-time formula verified. *(BLOCKING — frame-rate independence required for Web target)*

**AC-CC-INER-3**: A simulated "firm push" (120 deg/s release velocity at default `INERTIA_FRICTION_RATE`) produces a coast of ~90° over ~1.5 seconds. *(ADVISORY — feel target; requires tuning pass)*

**AC-CC-INER-4**: Globe rotation speed does not exceed `ROTATION_MAX_DEG_PER_SEC` at any point during drag or inertia coast. *(BLOCKING)*

### Input Gating

**AC-CC-GATE-1**: Globe rotation input is fully suppressed from the moment GVR's `_is_transitioning = true` until `territory_entry_entered` or `territory_entry_exited` is received. A drag in-progress at transition start is cut: angular velocity zeroed. *(BLOCKING)*

**AC-CC-GATE-2**: Globe rotation input is fully suppressed throughout TERRITORY_ENTRY state (from `territory_entry_entered` to `territory_entry_exited`). No drag gesture, however fast, causes the globe mesh to rotate in `CC_TERRITORY`. *(BLOCKING — required for cell projection stability)*

**AC-CC-GATE-3**: Simulating `NOTIFICATION_WM_WINDOW_FOCUS_OUT` during active globe drag: on the next frame after focus returns, angular velocity is zero and no additional globe rotation has occurred during the focus-loss interval. *(BLOCKING)*

### Arc Constants

**AC-CC-ARC-1**: GVR's F-GVR-5 bezier uses Camera Control's `ARC_HEIGHT` as the control-point elevation. Modifying `ARC_HEIGHT` changes the visual arc height of the territory transition proportionally. *(BLOCKING — integration test with GVR)*

**AC-CC-ARC-2**: For each of the 5 MVP territories, the per-territory `CAMERA_OFFSET` (derived by F-CC-3) produces a P2 arc destination that places the territory centroid at `TERRITORY_FOCUS_POINT` within 0.01 world-unit tolerance. *(BLOCKING)*

**AC-CC-ARC-3**: `territory_entry_entered(id)` fires only after the arc Tween completes. TEV receives the signal and renders the grid only then. Camera Control introduces no additional delay beyond the arc Tween. *(BLOCKING — GVR owns this timing; CC must not interfere)*

### Feel and UI

**AC-CC-FEEL-1**: A first-time observer watching a globe rotation session describes the globe as "heavy" or "physical" rather than "floaty" or "twitchy." *(ADVISORY — qualitative; requires at least 3 independent observers in playtest)*

**AC-CC-FEEL-2**: Playtest participants do not spontaneously report feeling a velocity ceiling during normal navigation sessions. *(ADVISORY — if reported, raise `ROTATION_MAX_DEG_PER_SEC`)*

**AC-CC-UI-1**: Cursor changes to `grab_cursor` at the 8px drag threshold and returns to `default_cursor` on mouse-button release. No grab cursor appears in `CC_TERRITORY` state, even while holding the mouse button over the globe. *(BLOCKING)*

## Open Questions

**OQ-CC-1 — CAMERA_DISTANCE and CAMERA_HEIGHT_ABOVE_CENTROID (BLOCKING before implementation)**: Both values are listed as "establish empirically in prototype" throughout this GDD. These are the first things to prototype and lock before any other Camera Control work. Without a CAMERA_DISTANCE that makes all territories simultaneously visible, Globe Overview is unverified. Without a CAMERA_HEIGHT_ABOVE_CENTROID that covers all MVP territory cell extents, TERRITORY_ENTRY is unverified. **Lock both values in the first prototype session and record them as constants in this GDD.**

**OQ-CC-2 — ARC_HEIGHT exact value**: GVR OQ-GV-8 estimates ~1.0–1.5× globe radius, establish empirically. ARC_HEIGHT must be tuned alongside ARC_DURATION (TK-GVR-2, owned by GVR). A taller arc with the same duration feels faster; a shorter arc with the same duration feels flat. Tune together in the first prototype arc test and lock the value here and in GVR.

**OQ-CC-3 — Per-territory CAMERA_HEIGHT_OVERRIDE**: Which MVP territories (if any) require a CAMERA_HEIGHT_OVERRIDE due to large cell extent? Determined during level-design review when territory sizes are finalized. Assign overrides per territory and record them in TerritoryRecord (Map Data dependency).

**OQ-CC-4 — Touch input Tier 3 (HIGH RISK — deferred)**: One-finger drag for globe rotation on mobile conflicts directly with browser-native scroll. This is the highest-risk touch issue in the design and is layout-dependent (full-viewport vs. embedded-in-page). **Do not design touch input for Camera Control in Tier 1.** Flag for Tier 3 design sprint with explicit mobile layout decision as a prerequisite.

**OQ-CC-5 — Escape key routing in TERRITORY_ENTRY**: Does Escape trigger Back (return to Globe Overview) or open a pause/settings menu? This must be resolved in the Input System's action priority stack before Camera Control + GVR integration. If a pause menu captures Escape, Camera Control must not respond to `territory_exit` when a menu is open. Resolve jointly with Input System GDD and UI Shell.

**OQ-CC-6 — Globe rotation audio during inertia coast**: Does the ambient globe rotation texture (A-CC-1) play only during active drag, or continue through the inertia coast? Fade-during-coast communicates "hand is no longer involved." Continue-through-coast communicates "globe is alive." Audio Director evaluates both approaches in prototype.

**OQ-CC-7 — Globe settle cue (A-CC-2 — optional)**: Include or omit? The settle cue risks making the inertia feel mechanical rather than physical. Evaluate in the first audio prototype pass. If it feels "game-y," omit permanently.

**OQ-CC-8 — G-10 addendum to Input System GDD (BLOCKING before camera_rotate implementation)**: The Input System GDD must be updated to document `CAMERA_DRAG_THRESHOLD_PX = 8` as an override for the `camera_rotate` action before implementation begins. Without this update, `camera_rotate` will be implemented with the global 4px threshold. **Apply this addendum as the next cross-system task after this GDD is approved by CD-GDD-ALIGN.**

---

## G-11 Addendum — `camera_state_changed` Signal (2026-05-03)

*Required by Globe Overview Minimap GDD (Section C, Interactions with Other Systems)*

**Camera Control must emit `camera_state_changed(new_state: CameraState)` at the moment of every state transition.** The Globe Overview Minimap subscribes to this signal to control its show/hide behavior.

**Emit on the following transitions:**
- Entering `CC_GLOBE` (from `territory_entry_exited` completing, or from match start)
- Entering `CC_TRANSITIONING` (from `territory_entry_requested`)
- Entering `CC_TERRITORY` (from `territory_entry_entered` completing the arc)
- Entering `CC_VICTORY` (from `victory_achieved`)

**Signal signature:**
```gdscript
signal camera_state_changed(new_state: CameraState)
```
where `CameraState` is the existing enum: `CC_GLOBE`, `CC_TRANSITIONING`, `CC_TERRITORY`, `CC_VICTORY`.

**Timing requirement**: Emit at the moment the state changes — not after a settle period. The minimap must receive the signal in time to show/hide before the new camera state is fully visible to the player. Emitting at the start of `CC_TRANSITIONING` (when the arc begins) rather than at its end ensures the minimap is already visible when the player first sees the arc.

**No new implementation required**: If Camera Control already uses a state variable that transitions through these values, wrapping the assignment to emit this signal is sufficient. No new state logic is needed.

---

## G-13 Addendum — Camera Framing on `victory_achieved` (2026-05-04)

*Required by Victory Screen GDD (VS-14, DG-VS-5)*

**Camera Control must observe the `victory_achieved(winner_faction_id, reason)` signal from Win Condition Tracker (#16) and execute branch-appropriate camera framing of the decisive evidence by frame N+30 (~500 ms after the signal).**

The Victory Screen's parchment overlay resolves on top of the globe. Without this addendum, the parchment may appear over an arbitrary terrain patch (if camera is in `CC_TERRITORY`) instead of the globe overview — defeating Pillar 3's "globe-as-evidence" anchor (Victory Screen Player Fantasy "The Verdict Is Read Aloud").

### Required Behavior

On receipt of `victory_achieved(winner_faction_id, reason)`:

1. **Sub-requirement 1 — CC_GLOBE pull-back (always)**: If current camera state is `CC_TERRITORY` or `CC_TRANSITIONING`, transition to `CC_GLOBE` so the parchment appears over the globe overview, not a terrain patch. Use the standard arc transition (existing `territory_exit_requested` mechanism); duration must complete by frame N+30.

2. **Sub-requirement 2 — Branch-appropriate framing**: Within `CC_GLOBE`, frame the evidence per the `reason` value:

   | `reason` | Camera framing target |
   |---|---|
   | `"capital_conquest"` | Center on the **fallen capital** territory. The territory whose `capital_conquered` event triggered the win is centered above the parchment's bottom edge (parchment occupies upper-middle; bottom 35-45% of viewport remains globe). Camera distance unchanged from CC_GLOBE default. |
   | `"territory_threshold"` | Wide framing showing the **full territorial split** between both factions. Neither faction's holdings dominate the frame; the proportional split IS the evidence. May require slight camera distance adjustment to fit both factions' clusters in view. |

3. **Sub-requirement 3 — Transition to `CC_VICTORY`**: After framing completes (or if camera was already correctly framed), set state to `CC_VICTORY` and emit `camera_state_changed(CC_VICTORY)` per G-11. This signals downstream systems (Globe Overview Minimap) to apply victory-state behavior.

### Timing

The framing transition must complete by frame N+30 (~500 ms at 60 fps). Victory Screen's parchment fade-in begins at frame N+30 (per Victory Screen VS-5). If the camera is mid-arc when the parchment begins resolving, the visual coherence is lost.

If camera is already in `CC_GLOBE` and well-framed (e.g., the victory-triggering action was a globe-view click), no transition is needed — the framing requirement is satisfied trivially. Camera Control may skip the transition without violating the addendum.

### Signal Subscription

Camera Control subscribes to `victory_achieved` at scene `_ready()` (or equivalent init point) and holds the subscription for the scene's lifetime. The subscription is the same one Globe View Rendering uses (V-WCT-5 contract); Camera Control's role is the framing, not the visual reaction.

### Cross-System Coordination

| System | Coordination point |
|---|---|
| Win Condition Tracker (#16) | Emits the `victory_achieved` signal that triggers this framing |
| Globe View Rendering (#18) | Reacts to `victory_achieved` independently per V-WCT-5 (visual/lighting changes); Camera Control's framing must not conflict with GVR's reaction |
| Victory Screen (#33) | Consumes the resulting framing — its parchment is positioned to leave the globe's lower 35-45% unobscured (Victory Screen F-VS-2) |
| UI Shell (#21) | UI Shell's HUD hides on the same frame; Camera Control's framing happens behind that hide |

### Acceptance Criteria

This addendum corresponds to Victory Screen AC-VS-CAM-01 / AC-VS-CAM-02 / AC-VS-CAM-03 (joint cross-system tests). Camera Control implementations should reference those ACs for verification.
