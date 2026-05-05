# Globe Overview Minimap

> **Status**: Complete — CD-GDD-ALIGN CONCERNS (accepted) 2026-05-03
> **Author**: User + Agents
> **Last Updated**: 2026-05-03
> **Implements Pillar**: 1 (At a Glance the World), 3 (Ownership Feels Real)
> **Pillar 2 Note**: Pillar 2 (Placement is the Puzzle) is served by the tactical territory grid, not this system. This minimap provides political context only. Military context (unit presence) is a Tier 2 expansion — see GOM-15 and GOM-16.

## Overview

The Globe Overview Minimap is a persistent, screen-space thumbnail of the full 3D globe, rendered once per territory ownership change as a snapshot texture (~1 draw call at runtime) and displayed as a fixed UI element during the TERRITORY\_ENTRY game state. It is the system that preserves Pillar 1 ("At a Glance the World") when Camera Control's CC-16 rule locks globe rotation — the moment when the main viewport is fully committed to a single territory's tactical grid and the globe itself cannot move. Players read the minimap passively but continuously: it sits in a fixed corner during every territory interaction, color-coded by faction pigment, giving a real-time-simultaneous player the strategic context they need at the exact moment they are making a tactical commitment.

The snapshot is produced by requesting GVR to render the globe mesh to a RenderTexture from a fixed overhead angle; that texture is then displayed via a TextureRect in screen space. The texture refreshes whenever a territory changes ownership — the event that meaningfully changes the board state a player needs to read. Unit positions and movements are **not** reflected in the MVP snapshot; only territory ownership (faction pigment) is shown. A Tier 2 upgrade replaces the snapshot with a live SubViewport, adding unit visibility at the cost of +250–500 draw calls. The minimap is hidden in CC\_GLOBE state (redundant — the main camera already shows the full globe) and shown during CC\_TERRITORY and CC\_TRANSITIONING.

## Player Fantasy

A commander studying a real globe never closes it to read a single province — the globe stays open on the table, and the eye returns to it between decisions. That is what the corner of the screen holds: not a UI widget, not a minimap in the genre sense, but the same carved globe you were just rotating, kept faithfully in view while you work close. When you glance up, you see the empire whole — pigments embossed into stone, the shape of your holdings and your opponent's.

What you carry back down into the territory with you is not just a picture — it is pressure. The world has not paused while you descended to place your forces. Pigments may have shifted; your opponent's color may have crept into a flank you were leaving unguarded; your own holdings may be holding firm or thinning. A flick of attention tells you whether the territory you are entering is still the decisive front or already a forgotten edge. The globe in the corner is the weight of the empire pressing gently on every placement decision you make below.

## Detailed Design

### Core Rules

**Position and Layout**

**GOM-1 — Fixed bottom-right position**: The minimap TextureRect occupies a fixed screen-space position: `MINIMAP_MARGIN_PX` from the right edge and bottom edge of the viewport interior. Position is computed once at `_ready()` from viewport size. The minimap does not reposition, animate position, or respond to viewport resize in MVP.

**GOM-2 — Square, fraction of shorter viewport dimension**: `MINIMAP_SIZE_PX = round(shorter_viewport_dimension × MINIMAP_SIZE_FRACTION)` (default `MINIMAP_SIZE_FRACTION = 0.18`). At 768p (web target): ~138px. At 1080p: ~194px. Hard floor: `MINIMAP_MIN_SIZE_PX = 120px` (below this, territories are indistinguishable by color). Hard ceiling: `MINIMAP_MAX_SIZE_PX = 280px` (above this, minimap competes with the territory grid).

**GOM-3 — Read-only in MVP**: The minimap does not respond to click, hover, or touch events. `mouse_filter = IGNORE` on all minimap nodes. No navigation, no tooltip. Tier 2 upgrade: click triggers `territory_entry_requested` for the territory under the cursor. *Design intent: the corner of the screen is for seeing, not commanding. The minimap is a window onto the empire, not a control surface.*

**GOM-4 — No unit positions in MVP**: The snapshot shows only territory ownership pigments, neutral linen, and the globe mesh geometry. Unit positions, unit counts, and movement arrows are not shown. This is a firm MVP scope boundary.

---

**Snapshot Rendering**

**GOM-5 — Snapshot produced by GVR from a fixed overhead angle**: The minimap does not own a camera, viewport, or render pipeline. It calls `GVR.request_minimap_snapshot()` → GVR triggers an offscreen render from a dedicated north-up orthographic camera aimed at the Y-axis pole and returns the resulting `ViewportTexture`. The minimap sets it as the TextureRect's texture. The offscreen scene contains a **dedicated globe MeshInstance3D that is never rotated by player input** — it shares the same mesh resource as the main globe but has an independent, fixed transform. The player's globe rotation state has zero effect on snapshot output.

**GOM-6 — Snapshot orientation is always fixed north-up**: The dedicated minimap camera aims straight down the world-space Y-axis every time. The snapshot is not oriented toward the currently-entered territory. This gives players a canonical, learnable board reference that builds spatial memory of the globe over the session. *Design intent: the globe sits on the table. It does not turn to face the commander.* If playtesting shows players cannot locate themselves in the minimap, the fix is an active territory locator marker (GOM-17), not rotation — see OQ-GOM-2.

**GOM-7 — Snapshot captured one frame after the trigger event**: When the ownership-change event fires, GVR applies the LUT update to the dedicated minimap globe MeshInstance3D, awaits one process frame (race-condition guard — ensures material changes are committed before the offscreen render executes), then triggers the snapshot render. The prior texture remains displayed during this one-frame gap, which is imperceptible at event frequencies of a few times per minute.

---

**Visibility**

**GOM-8 — Hidden in CC_GLOBE**: `visible = false`. Main viewport already shows the full globe — minimap would be redundant. Hiding also reclaims the screen corner for the globe surface.

**GOM-9 — Visible in CC_TRANSITIONING**: Arc animation is in progress. Player has committed to enter or exit a territory and must not lose board context during the transition (400–600ms duration).

**GOM-10 — Visible in CC_TERRITORY**: Primary use case. Globe rotation is locked (CC-16). This is the only game state where the minimap is the sole source of board-state information.

**GOM-11 — Visibility transitions are instant (no fade) in MVP**: `visible` is toggled synchronously on `camera_state_changed` receipt. No Tween, no opacity animation. *Design intent: MVP simplicity. Tier 2 revisit: a 150ms ink-wash fade (appearing like a map illuminated by candlelight) would better match the Carved Empire aesthetic — flag for follow-up if instant transitions feel jarring in playtesting.*

**GOM-12 — CC_VICTORY: minimap retains its last state**: No visibility change on `victory_achieved`. If in CC_TERRITORY at victory, the minimap remains visible but will be occluded by the Victory Screen CanvasLayer. No snapshot refresh occurs after victory.

---

**Refresh**

**GOM-13 — First snapshot on match start**: On `territory_state_initialized`, the minimap requests the first snapshot. This establishes the initial texture (both capitals SECURED in faction pigments; all other territories NEUTRAL linen) before any `ownership_changed` events can fire. The minimap is never blank during an active match.

**GOM-14 — Snapshot refresh on every `ownership_changed`**: The minimap subscribes to `TerritoryState.ownership_changed(territory_id, faction_id, status)`. On every receipt, calls `GVR.request_minimap_snapshot()`. The prior texture is replaced when the new one arrives (one frame later, per GOM-7). No debouncing or rate-limiting in MVP — each ownership event triggers a snapshot request.

**GOM-15 — Snapshot NOT refreshed on unit movement or non-ownership events**: Unit entering territory, cell traversal, combat preview, claim progress — none trigger a refresh. Only `ownership_changed` and `territory_state_initialized` trigger the minimap. This is the accepted trade-off of the snapshot texture approach.

*Pillar 2 stance (explicit design decision)*: The minimap provides **political context** (who owns what) — not **military context** (where units are). Pillar 2 ("Placement is the Puzzle") is served by the tactical territory grid, where placement decisions actually occur. The minimap intentionally does not attempt to serve Pillar 2 in MVP. Unit-presence indicators (a pip per occupied territory) are the Tier 2 expansion that would extend minimap service to Pillar 2.

---

**GOM-16 — Ownership change pulse (Pillar 3 event)**: When a `ownership_changed` event triggers a snapshot refresh, the affected territory plays a brief visual pulse in the minimap before settling to its new faction pigment — a soft bloom expanding from the territory's centroid over ~250ms. This converts the minimap from a passive readout into an active emotional event: the moment the pigment pulses is the moment the loss (or gain) registers. Implementation: a second render pass or shader uniform `pulse_territory_id` + `pulse_elapsed_ms` that drives a radial falloff highlight. The bloom fades to zero before the next ownership change is expected. *Earns Pillar 3 (Ownership Feels Real) — holding and losing territory becomes felt, not just visible.*

**GOM-17 — Active territory locator**: The territory currently active in the main viewport (the territory the player has descended into in CC_TERRITORY state) is marked in the minimap with a subtle outline or pip — a thin border ring or a small sigil at the territory's centroid, rendered as a 2D overlay on top of the snapshot TextureRect. The marker is visible whenever the minimap is visible and CC_TERRITORY is the active state. It updates when the player changes active territory. *Design intent: the commander always knows where they are on the globe. The marker does not draw attention — it answers the question "where am I" without the player having to ask.*

---

**Layout Invariant**

**GOM-16 — Must not overlap TEV action buttons**: TEV's Claim button (bottom-center) and Back button (bottom-left) must not be occluded by the minimap (bottom-right). This is a layout invariant, not a runtime constraint. Verified once during UI layout review across all supported viewport aspect ratios. If overlap occurs at minimum supported resolution, adjust `MINIMAP_MARGIN_PX` or `MINIMAP_SIZE_FRACTION` before shipping.

---

### States and Transitions

| State | Description | `visible` | Texture |
|---|---|---|---|
| `INACTIVE` | Match not started | `false` | None |
| `HIDDEN` | Match active; CC state is `CC_GLOBE` or `CC_VICTORY` (from GLOBE) | `false` | Holds last snapshot (not displayed) |
| `VISIBLE` | Match active; CC state is `CC_TRANSITIONING` or `CC_TERRITORY` | `true` | Displays current snapshot |

No `REFRESHING` state. Snapshot requests are one-frame operations; the prior texture displays until the new one is ready. No spinner.

No `STALE` state. Between `ownership_changed` events, the board has not changed ownership — the current texture is accurate by definition.

**Transitions:**
```
INACTIVE → VISIBLE   on: territory_state_initialized + CC in CC_TERRITORY or CC_TRANSITIONING
INACTIVE → HIDDEN    on: territory_state_initialized + CC in CC_GLOBE

HIDDEN   → VISIBLE   on: camera_state_changed(CC_TRANSITIONING or CC_TERRITORY)
VISIBLE  → HIDDEN    on: camera_state_changed(CC_GLOBE)

[no state change, texture only] on: ownership_changed → call GVR.request_minimap_snapshot()
```

Match end (scene destruction) returns to `INACTIVE` implicitly.

---

### Interactions with Other Systems

| System | Interface | Direction | Notes |
|---|---|---|---|
| **Camera Control (#20)** | `camera_state_changed(new_state: CameraState)` | CC → Minimap | **G-11 Addendum to Camera Control GDD**: CC must emit this signal on every state transition. Minimap subscribes to show/hide. |
| **GVR (#18)** | `request_minimap_snapshot() → ViewportTexture` | Minimap → GVR | **G-12 Addendum to GVR GDD**: Add this method to GVR's public API. GVR owns the SubViewport, dedicated MeshInstance3D, and fixed camera. Must be callable from any game state with no side effects on the primary viewport or in-progress arc Tweens. |
| **Territory State (#8)** | `ownership_changed(territory_id, faction_id, status)` + `territory_state_initialized` | TState → Minimap | Minimap subscribes to both signals for refresh and initial snapshot. |
| **Map Data (#4)** | None | — | Ownership colors baked into GVR's LUT at snapshot time. Minimap does not query Map Data directly. |
| **Faction Data (#2)** | None | — | Faction pigments encoded in GVR LUT. No direct interface. |
| **TEV (#19)** | Layout constraint only | — | GOM-16: no overlap. No API or signal contract. |

**Scene tree placement**: Child of the game's HUD CanvasLayer. Renders above the 3D scene, below modal layers. `mouse_filter = IGNORE` on all minimap nodes — no input blocking.

**Prototype priority (HIGH)**: Before implementing the full system, a throwaway prototype in `/prototypes/` should confirm that two MeshInstance3D nodes sharing the same globe mesh resource support independent material overrides in Compatibility renderer / WebGL2. This is the one constraint where unexpected behavior could require revisiting the rendering approach (see Open Questions).

## Formulas

**F-GOM-1 — Minimap Size**

```
MINIMAP_SIZE_PX = clamp(
    round(min(VIEWPORT_WIDTH, VIEWPORT_HEIGHT) × MINIMAP_SIZE_FRACTION),
    MINIMAP_MIN_SIZE_PX,
    MINIMAP_MAX_SIZE_PX
)
```

| Variable | Definition | Range |
|---|---|---|
| `VIEWPORT_WIDTH` | Width of the game viewport in pixels | Platform-dependent |
| `VIEWPORT_HEIGHT` | Height of the game viewport in pixels | Platform-dependent |
| `MINIMAP_SIZE_FRACTION` | Fraction of the shorter viewport dimension used for minimap side length | 0.10–0.25; default 0.18 |
| `MINIMAP_MIN_SIZE_PX` | Hard floor below which territory colors are indistinguishable | 120px |
| `MINIMAP_MAX_SIZE_PX` | Hard ceiling above which minimap competes with the territory grid | 280px |
| `MINIMAP_SIZE_PX` | Final pixel side length of the square minimap TextureRect | 120–280px |

*Example at 1280×768 (web target): `min(1280, 768) × 0.18 = 138px`. Clamped to [120, 280] → **138px**.*
*Example at 1920×1080: `min(1920, 1080) × 0.18 = 194px`. Clamped to [120, 280] → **194px**.*
*Example at 640×480 (minimum supported): `min(640, 480) × 0.18 = 86px`. Clamped to floor → **120px**.*

---

**F-GOM-2 — Minimap Anchor Position (bottom-right)**

```
MINIMAP_ANCHOR_X = VIEWPORT_WIDTH  - MINIMAP_MARGIN_PX - MINIMAP_SIZE_PX
MINIMAP_ANCHOR_Y = VIEWPORT_HEIGHT - MINIMAP_MARGIN_PX - MINIMAP_SIZE_PX
```

| Variable | Definition | Range |
|---|---|---|
| `MINIMAP_MARGIN_PX` | Pixel inset from both the right edge and bottom edge | 8–24px; default 12px |
| `MINIMAP_ANCHOR_X` | X position of the TextureRect's top-left corner | Computed |
| `MINIMAP_ANCHOR_Y` | Y position of the TextureRect's top-left corner | Computed |

*Example at 1280×768 with 138px size, 12px margin: anchor = (1130, 618). No TEV button overlap verified at this size.*

---

**F-GOM-3 — Snapshot SubViewport Resolution**

```
MINIMAP_SNAPSHOT_RESOLUTION_PX = clamp(
    round(MINIMAP_SIZE_PX × MINIMAP_RESOLUTION_MULTIPLIER),
    MINIMAP_SNAPSHOT_MIN_PX,
    MINIMAP_SNAPSHOT_MAX_PX
)
```

| Variable | Definition | Range |
|---|---|---|
| `MINIMAP_RESOLUTION_MULTIPLIER` | Oversampling factor (render higher-res than display to avoid globe silhouette aliasing) | 1.0–2.0; default 1.5 |
| `MINIMAP_SNAPSHOT_MIN_PX` | Minimum snapshot resolution | 128px |
| `MINIMAP_SNAPSHOT_MAX_PX` | Maximum snapshot resolution (Web memory constraint) | 512px |
| `MINIMAP_SNAPSHOT_RESOLUTION_PX` | Square resolution of the SubViewport RenderTexture | 128–512px |

*Example: 138px display size × 1.5 = 207px → round to nearest power of two → **256px**.*

*Note: Power-of-two SubViewport dimensions (128, 256, 512) are preferred in Compatibility renderer / WebGL2 for GPU texture cache compatibility. Round `MINIMAP_SNAPSHOT_RESOLUTION_PX` to the nearest power of two at implementation time.*

---

No game-logic or combat formulas apply to this system — it is a pure display and rendering system. All numeric relationships are layout and rendering geometry.

## Edge Cases

**E-GOM-1 — Match start: minimap visible in CC_TERRITORY (immediate TERRITORY_ENTRY)**
*Scenario*: A future design change starts a match directly in TERRITORY_ENTRY rather than Globe Overview.
*Handling*: `territory_state_initialized` fires; minimap requests first snapshot; `camera_state_changed(CC_TERRITORY)` fires; minimap becomes visible immediately with the initial board state. No special case needed — the event order is safe in either sequence.

**E-GOM-2 — Viewport resize during active match**
*Scenario*: Player resizes the browser window mid-match.
*Handling*: In MVP, minimap position and size are computed once at `_ready()` and not updated on resize. Mitigation: implement position using Godot's `Control.anchor_right = 1.0` / `anchor_bottom = 1.0` with margin offsets instead of absolute pixel arithmetic — this makes the TextureRect stick to the bottom-right corner automatically regardless of viewport size. If implemented this way, F-GOM-1 and F-GOM-2 serve as the initial-size calculation only, and the anchor system handles repositioning. Verify in engine which approach (anchor vs. absolute) is preferred for the HUD CanvasLayer.

**E-GOM-3 — Two `ownership_changed` signals fire in the same frame**
*Scenario*: Combat resolves two territories simultaneously; both fire `ownership_changed` in the same frame.
*Handling*: Two `request_minimap_snapshot()` calls are enqueued. Per GOM-7, each awaits one process frame before triggering `UPDATE_ONCE`. The second call supersedes the first — after the second's one-frame await, `UPDATE_ONCE` fires again, producing a snapshot reflecting both changes. The final texture is accurate. The intermediate (first-call-only) texture may never display to the player if both awaits resolve within one frame.

**E-GOM-4 — Snapshot called before `territory_state_initialized`**
*Scenario*: An initialization ordering bug calls `request_minimap_snapshot()` before Territory State has populated the LUT.
*Handling*: GVR renders the globe with default LUT state (all NEUTRAL). Result: all-linen globe — visually incorrect but not a crash. The correct snapshot fires on `territory_state_initialized`. Caught by AC-GOM-1.

**E-GOM-5 — Player enters territory while globe inertia coast is active**
*Scenario*: Player taps a territory while globe inertia is still coasting after a drag.
*Handling*: Camera Control transitions to `CC_TRANSITIONING`; `camera_state_changed(CC_TRANSITIONING)` fires; minimap becomes visible immediately. Globe rotation is suppressed (CC-16). The minimap snapshot is the last one taken — always north-up (GOM-6), always accurate to last ownership state. No error state.

**E-GOM-6 — `request_minimap_snapshot()` called during an in-progress arc Tween**
*Scenario*: `ownership_changed` fires while the territory transition arc is animating.
*Handling*: Per G-12 addendum, `request_minimap_snapshot()` must have no side effects on in-progress arc Tweens. The snapshot SubViewport is a separate node tree from the arc animation. No conflict arises if GVR maintains clean separation between the arc Tween (operates on main globe transform) and the snapshot SubViewport (operates on dedicated minimap MeshInstance3D). GVR implementation must ensure these two subtrees are independent.

**E-GOM-7 — Minimap visible at game end while Victory Screen overlays**
*Scenario*: Victory fires while player is in TERRITORY_ENTRY.
*Handling*: Per GOM-12, minimap remains in `VISIBLE` state. Victory Screen CanvasLayer renders on top with a higher layer value, visually occluding the minimap. The TextureRect continues to exist but is invisible under the overlay. No cleanup required — match end destroys the full game scene.

**E-GOM-8 — TEV layout overlap at unusual aspect ratio**
*Scenario*: Player runs the game at extreme landscape (ultrawide 21:9) or portrait (mobile Tier 3).
*Handling*: GOM-16 requires verification across all supported viewport aspect ratios. For portrait (height > width), shorter dimension becomes height — minimap may reach the 120px floor. For ultrawide, minimap stays right- and bottom-anchored, well clear of bottom-center TEV buttons. Portrait layouts require a separate layout review when mobile is introduced in Tier 3.

## Dependencies

**Upstream Dependencies** *(systems this GDD depends on — decisions here must not contradict their GDDs)*

| System | GDD | Interface Used | What This GDD Requires |
|---|---|---|---|
| Camera Control (#20) | ✅ Complete | `camera_state_changed(new_state)` signal | G-11 addendum: CC must emit this signal on every state transition. Without it, the minimap cannot know when to show/hide. |
| Globe View Rendering (#18) | ✅ Complete | `request_minimap_snapshot() → ViewportTexture` | G-12 addendum: GVR must expose this method with a dedicated north-up SubViewport and minimap MeshInstance3D. The snapshot mechanism is the entire rendering pipeline for this system. |
| Territory State (#8) | ✅ Complete | `ownership_changed` + `territory_state_initialized` signals | Minimap subscribes to both. These signals are the only refresh triggers. |
| Map Data (#4) | ✅ Complete | None (indirect — through GVR LUT) | Faction assignments are consumed by GVR at snapshot time. Minimap does not query Map Data directly. |
| Faction Data (#2) | ✅ Complete | None (indirect — through GVR LUT) | Faction pigment colors are consumed by GVR at snapshot time. Minimap does not query Faction Data directly. |
| Game Session Lifecycle (#1) | ✅ Complete | `territory_state_initialized` (indirectly) | Match start is the trigger for the first snapshot request. The minimap must not attempt a snapshot before the session is initialized. |

**Downstream Dependents** *(systems that depend on this GDD — this GDD's decisions define their constraints)*

| System | GDD | What They Expect From This GDD |
|---|---|---|
| Territory Entry View (#19) | ✅ Complete | Layout invariant only (GOM-16): minimap must not overlap TEV's Claim button (bottom-center) or Back button (bottom-left). TEV has no signal or API dependency on the minimap. |
| Victory Screen (#33) | Not started | Victory Screen CanvasLayer renders above the minimap layer. Victory Screen must use a higher CanvasLayer.layer integer than the minimap. The minimap's layer assignment is the constraint Victory Screen must exceed. |

**Cross-system addenda applied by this GDD:**
- **G-11**: `camera_state_changed` signal added to Camera Control GDD (2026-05-03)
- **G-12**: `request_minimap_snapshot()` method added to Globe View Rendering GDD (2026-05-03)

## Tuning Knobs

| Knob | Default | Safe Range | Gameplay Effect | Tuned Empirically? |
|---|---|---|---|---|
| `MINIMAP_SIZE_FRACTION` | 0.18 | 0.10–0.25 | Controls minimap size as a fraction of the shorter viewport dimension. Larger = easier to read territories but more screen real estate consumed; smaller = less obtrusive but may be unreadable at small viewports. | Yes — first UI layout review |
| `MINIMAP_MIN_SIZE_PX` | 120px | 100–160px | Hard floor on minimap display size. Below this, individual territory shapes and colors become indistinguishable by eye. Adjust only if minimum supported viewport size changes. | No — set by visual inspection |
| `MINIMAP_MAX_SIZE_PX` | 280px | 200–360px | Hard ceiling on minimap display size. Above this, minimap competes visually with the territory grid and TEV UI. Adjust only if TEV layout significantly changes. | No — set by layout review |
| `MINIMAP_MARGIN_PX` | 12px | 8–24px | Pixel inset from the right and bottom viewport edges. Smaller = tighter corner hug; larger = visual breathing room. Must not cause TEV button overlap at any supported resolution. | Yes — first UI layout review |
| `MINIMAP_RESOLUTION_MULTIPLIER` | 1.5× | 1.0–2.0× | Oversampling factor for the snapshot SubViewport relative to display size. Higher = sharper globe silhouette and territory edges; lower = less VRAM and faster render. Powers of two preferred for final `MINIMAP_SNAPSHOT_RESOLUTION_PX`. | Yes — first WebGL2 performance test |
| `MINIMAP_SNAPSHOT_MIN_PX` | 128px | 64–256px | Minimum SubViewport resolution. Below 128px, territory color regions become blocky and unreadable. Do not lower below 64px under any circumstances. | No — set by visual quality floor |
| `MINIMAP_SNAPSHOT_MAX_PX` | 512px | 256–1024px | Maximum SubViewport resolution. 512px is the Web memory-safe ceiling for a rarely-refreshed offscreen RenderTexture. Do not raise above 512px without a WebGL2 VRAM audit. | No — set by Web memory constraint |

**Tier 2 Upgrade Knobs** *(not applicable in MVP — documented for future reference)*
- `MINIMAP_FADE_DURATION_MS` (default 100ms): Duration of show/hide opacity Tween if fade is added in Tier 2.
- `MINIMAP_LIVE_UPDATE_RATE_HZ` (default 10Hz): If live SubViewport replaces snapshot in Tier 2, this sets the effective render throttle rate.

## Visual/Audio Requirements

**Visual Requirements**

**V-GOM-1 — Faction pigments match the main globe**: Territory colors in the minimap snapshot must be visually identical to those on the main globe — same faction pigment values, same NEUTRAL linen, same CONTESTED grey-brown. Guaranteed architecturally: the snapshot is produced by GVR using the same LUT and materials (GOM-5). Verification: visual diff between minimap snapshot and main globe territory colors at identical ownership state must show no perceptible color shift.

**V-GOM-2 — Globe silhouette legible against HUD background**: The minimap globe must read as a distinct circular object against the HUD background. The SubViewport clear color must be set to a neutral value (transparent or a dark tone consistent with Carved Empire palette) so the globe silhouette is sharp. Default: fully transparent (`Color(0, 0, 0, 0)`). Art director specifies the exact value.

**V-GOM-3 — No UI chrome around the minimap in MVP**: The MVP minimap is the TextureRect alone — no border, no frame, no label, no shadow. Art director may add a burnished-stone frame in Tier 2. The MVP layout calculations must accommodate a future frame addition without requiring a full repositioning pass.

**V-GOM-4 — Colorblind patterns visible in snapshot at minimum size**: GVR's colorblind mode overlays pattern textures on territory colors. The minimap snapshot captures the globe in whatever visual mode is active. Colorblind patterns must remain legible at `MINIMAP_MIN_SIZE_PX = 120px`. If pattern detail is lost at 120px, `MINIMAP_MIN_SIZE_PX` must be raised until patterns are readable. Verify in first colorblind mode QA pass.

**V-GOM-5 — No unit tokens or grid incisions in minimap snapshot**: The minimap shows territory ownership only. The dedicated minimap MeshInstance3D uses only the ownership pigment + terrain diffuse layer. Grid incision shader, unit token sprites, and any TEV UI overlays must not appear in the minimap SubViewport scene.

---

**Audio Requirements**

**A-GOM-1 — No audio events owned by the minimap**: The Globe Overview Minimap is a silent system. No sounds on show, hide, refresh, or any other state change. Sound effects associated with territory ownership changes are owned by Territory State or Globe View Rendering. The minimap receives the same `ownership_changed` events and refreshes its texture silently.

## UI Requirements

**UI-GOM-1 — Scene structure**: The Globe Overview Minimap is implemented as a Control node (or TextureRect with a parent Control) residing in the game's HUD CanvasLayer. The minimap is a sibling or child of existing HUD elements — not a separate CanvasLayer.

**UI-GOM-2 — CanvasLayer ordering**: The minimap layer value must be:
- Higher than the 3D viewport (layer 0)
- Equal to or lower than TEV's action buttons (same HUD CanvasLayer)
- Lower than modal layers (Confirmation Modal, Pause Menu)
- Lower than the Victory Screen layer

Exact layer integers confirmed at UI Shell architecture time. This is a layout invariant.

**UI-GOM-3 — Input handling**: `mouse_filter = IGNORE` on the minimap TextureRect and all child nodes. The minimap does not consume, block, or capture any input events. Clicks and touches pass through. Mandatory — the minimap must never accidentally suppress a globe-drag or territory-tap input.

**UI-GOM-4 — Anchor to bottom-right corner**: TextureRect anchored using `anchor_right = 1.0`, `anchor_bottom = 1.0`, with `offset_right = -MINIMAP_MARGIN_PX`, `offset_bottom = -MINIMAP_MARGIN_PX`. Size set explicitly to `MINIMAP_SIZE_PX × MINIMAP_SIZE_PX`. Stays bottom-right regardless of viewport resize without manual repositioning code.

**UI-GOM-5 — No interaction states**: No hover state, no active/pressed state, no cursor change when the mouse is over the minimap. The cursor remains unchanged (`mouse_filter = IGNORE` prevents any input routing).

**UI-GOM-6 — Hidden via `visible = false`**: Hiding uses `TextureRect.visible = false` (removes from render tree, zero GPU cost). Not `modulate.a = 0` and not scale-to-zero.

**UI-GOM-7 — No loading state or placeholder**: During the one-frame gap between `ownership_changed` and the refreshed snapshot, the prior texture displays. No spinner, shimmer, or blank frame. If no prior texture exists (before `territory_state_initialized`), the minimap remains `INACTIVE` (`visible = false`) — no placeholder graphic.

**UI-GOM-8 — Accessibility**: The minimap is a supplementary display element. The full globe view in CC_GLOBE provides all the same information. No screen reader label or keyboard focus required in MVP. Future accessibility requirements for board state read-out belong to a separate system.

## Acceptance Criteria

**Functional — BLOCKING**

**AC-GOM-1 — Initial snapshot renders at match start**: On `territory_state_initialized`, the minimap displays a snapshot showing both player capitals in their faction pigments and all other territories in NEUTRAL linen. No blank or default texture visible after initialization. *(BLOCKING)*

**AC-GOM-2 — Minimap hidden in CC_GLOBE**: With Camera Control in CC_GLOBE state, the minimap TextureRect has `visible = false`. Verified via RemoteInspector during a running match in Globe Overview. *(BLOCKING)*

**AC-GOM-3 — Minimap visible in CC_TERRITORY**: With Camera Control in CC_TERRITORY state (player has entered a territory), the minimap is visible and displaying the current snapshot. *(BLOCKING)*

**AC-GOM-4 — Minimap visible in CC_TRANSITIONING**: During the arc animation between globe and territory states, the minimap is visible. *(BLOCKING)*

**AC-GOM-5 — Snapshot refreshes on `ownership_changed`**: Claim a territory in a test match. Within 2 frames, the minimap snapshot updates to show the new faction pigment on the claimed territory. Prior linen is replaced. No manual refresh required. *(BLOCKING)*

**AC-GOM-6 — No input captured by minimap**: Click directly on the minimap during CC_TERRITORY. The click must pass through to whatever is behind the minimap. No selection, no navigation, no event consumed by the minimap. Verified via Godot's InputEventMouseButton propagation log. *(BLOCKING)*

**AC-GOM-7 — No overlap with TEV action buttons**: At 1280×768 (web target), the minimap TextureRect does not overlap the TEV Claim button (bottom-center) or Back button (bottom-left). Verified by enabling Layout Debug in Godot Editor. *(BLOCKING)*

**AC-GOM-8 — GVR arc Tween unaffected by snapshot request**: Trigger a snapshot request (`ownership_changed`) while a territory transition arc is in progress. The arc must complete normally — no stutter, no Tween cancellation, no arc trajectory error. *(BLOCKING)*

**AC-GOM-9 — Minimap renders at 120px minimum without territory colors merging**: At a viewport of 667×375 (or narrower — triggers the 120px floor), the minimap renders at 120px and displays at least 2 visually distinct territory color regions. QA evaluates by eye at 100% browser zoom. *(BLOCKING)*

**AC-GOM-10 — No sustained performance regression from snapshot renders**: FPS remains ≥55 FPS on the target Web platform after a snapshot refresh event. A one-frame dip during the render is acceptable; sustained sub-55 FPS following a snapshot is not. Measured in the WebGL2 Godot export using the performance monitor. *(BLOCKING)*

---

**Visual — ADVISORY**

**AC-GOM-11 — Faction pigments visually match main globe**: Minimap territory colors match the main globe's territory colors at identical ownership state with no perceptible hue shift. QA evaluates by side-by-side screenshot comparison. *(ADVISORY)*

**AC-GOM-12 — Globe silhouette distinct against HUD background**: The minimap globe reads as a circular object with a clear edge against the HUD. No soft background bleed. QA evaluates by eye. *(ADVISORY)*

**AC-GOM-13 — Colorblind patterns legible at 120px minimum size**: With colorblind mode active, territory patterns remain distinguishable at `MINIMAP_MIN_SIZE_PX = 120px`. QA evaluates with a colorblind simulation tool (Sim Daltonism or equivalent). *(ADVISORY — must pass before colorblind mode ships)*

## Open Questions

**OQ-GOM-1 — Shared mesh + independent material overrides in Compatibility renderer (BLOCKING — prototype required)**: The snapshot architecture requires two MeshInstance3D nodes sharing the same globe mesh resource with independent material overrides. This must be prototyped before full implementation. If independent overrides are not supported under Compatibility renderer / WebGL2, the minimap requires a fully separate material set, adding complexity to GVR's ownership update logic. Build a throwaway prototype in `/prototypes/minimap-mesh-test/` before implementation begins.

**OQ-GOM-2 — Active territory locator visibility (PLAYTEST VALIDATION)**: GOM-6 (fixed north-up) is a locked design decision — rotation is not a valid fix path. The actual playtest question is: can players reliably find the territory they are currently inside on the static north-up minimap, using the GOM-17 locator marker? Validate in first playtest session. If >50% of players struggle to locate themselves within 3 seconds of entering CC_TERRITORY *despite the locator marker*, the fix is improving the marker's visual contrast or adding a territory label next to the pip — not changing the orientation. The north-up orientation is correct and should not be reopened.

**OQ-GOM-3 — SubViewport one-frame await necessity (VERIFY IN ENGINE)**: GOM-7 specifies `await get_tree().process_frame` before triggering `UPDATE_ONCE` to guard against the material-change/snapshot race condition. Prototype testing may confirm this await is unnecessary in Godot 4.6 (material changes may be synchronous). If unnecessary, remove for lower latency. Document result here and in G-12 addendum.

**OQ-GOM-4 — Victory Screen CanvasLayer layer integer**: The minimap's layer integer cannot be finalized until the Victory Screen GDD (#33) specifies its layer. The minimap must sit below the Victory Screen. Resolve at Victory Screen GDD design time or at UI Shell architecture time.

**OQ-GOM-5 — Concurrent snapshot request handling under rapid ownership changes**: GOM-14 specifies no debouncing. If 3+ `ownership_changed` events fire in rapid succession (e.g., simultaneous multi-territory combat), the resulting rapid texture swaps may produce visual noise. If observed in stress testing, add a 1-frame debounce: schedule the snapshot at end-of-frame and reset the schedule on each new event received in the same frame.

**OQ-GOM-6 — Minimap timing in tutorial / onboarding (future)**: If a tutorial system is designed, the minimap's first appearance in CC_TERRITORY should be coordinated with Tutorial sequencing to avoid simultaneously presenting too many UI elements. No special tutorial mode anticipated — note for Tutorial system design.
