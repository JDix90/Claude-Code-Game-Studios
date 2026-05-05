# Input System

> **Status**: Complete
> **Author**: User + Agents (game-designer, ux-designer, gameplay-programmer, systems-designer, qa-lead)
> **Last Updated**: 2026-04-30
> **Implements Pillar**: Pillar 2 (Every Strategic Move Has Weight), Pillar 4 (Legible Complexity)
> **CD-GDD-ALIGN**: APPROVED 2026-04-30

## Overview

The Input System defines the action map and event routing model for Empire Globe. It maintains a named set of player actions (e.g., `select_territory`, `end_turn`, `cancel`) with their default key/mouse bindings, and establishes the routing hierarchy that determines which system receives any given input event. In MVP, the primary input method is Mouse + Keyboard on Web; touch input is acknowledged in the architecture but deferred to Tier 3+. Gamepad is explicitly out of scope. The system produces no gameplay state — it is a routing and naming layer only. Every system that responds to player input (UI Shell, unit movement, territory claiming) reads named actions through Godot's `InputMap` rather than checking raw key codes. Input routing follows strict precedence: **Modal input captures first, then Panel, then HUD, then gameplay systems** — a constraint established by TD-SYSTEM-BOUNDARY for the UI Shell GDD. The Input System is the single place where action names are defined and default bindings are set; it is consulted by every other system but owns no gameplay rules.

## Player Fantasy

*Type: Indirect — players experience the effects, not the system*

Every click on the globe is a decision the player owns. The Input System's job is to ensure the action that fires is the action the player meant — that a hover is never mistaken for a commit, that a modal capture is never quietly bypassed, and that the cursor's target matches the hand's intent.

When the player claims a territory, the weight of that claim (Pillar 2) depends on the system having already done its quiet work: routing the click cleanly, resolving the modal hierarchy, and surrendering control to gameplay only when intent is unambiguous. The empire-builder's power fantasy — the sense that each territorial decision is fully, irreversibly *theirs* — depends on the input layer being invisible and correct.

The design test for this system is not "does it work?" but: **when a player makes a regrettable move, do they blame themselves or the game?** Self-blame means the input layer succeeded — the decision was theirs, fully, and the game delivered it faithfully. If a player says "I didn't mean to do that," the input layer has introduced ambiguity that should not exist.

The modal hierarchy (Modal captures first, then Panel, then HUD, then gameplay) is part of this contract: a click on the globe while a confirmation modal is open must never reach the map. Players never learn this hierarchy explicitly — they simply find that the game never fires the wrong action. That absence of confusion is the only player-facing experience this system is responsible for.

*Pillars served*: Pillar 2 (the weight of a strategic commit depends on the input being unambiguous), Pillar 5 (ownership feels real only when the player can trust that claiming a territory was entirely their act).

## Detailed Design

### Core Rules

#### C.1 — Named Action Map

All systems that respond to player input must use named actions from `InputMap`. Raw key/button code checks (e.g., `event.keycode == KEY_ESCAPE`, `event.button_index == MOUSE_BUTTON_LEFT`) are **forbidden** in gameplay and UI code. This document is the **single source of truth** for all action name strings; no system may define its own action names.

**MVP Action Map:**

| Action Name | Default Binding | Event Type | Consuming Layer | Description |
|-------------|-----------------|------------|-----------------|-------------|
| `select` | Left Mouse Button | `InputEventMouseButton` | Gameplay / HUD | Select territory, unit, or UI element under cursor. Resolved by routing layer — UI elements intercept first. |
| `cancel` | Escape / Right Mouse Button (< 4 px drag) | `InputEventKey` / `InputEventMouseButton` | Modal → HUD → Gameplay | Context-sensitive dismissal. See C.5 for per-context rules. |
| ~~`end_turn`~~ **(REMOVED — see RT-EXT-1 addendum at end of doc)** | ~~Enter~~ | — | — | Removed per real-time revision (2026-05-02). Real-time simultaneous play has no turn boundaries; there is nothing to "end." References elsewhere in this GDD that mention `end_turn` are vestigial; treat as historical until full cleanup pass. |
| `confirm` | Enter | `InputEventKey` | Modal only | Confirm a modal prompt. Modal consumes Enter and marks event handled. (No longer competes with `end_turn` since that action is removed.) |

> **Shared binding note (HISTORICAL — superseded by RT-EXT-1)**: ~~`end_turn` and `confirm` share the Enter key but **cannot be live simultaneously**. The modal routing hierarchy guarantees this: when a Modal is active, `confirm` resolves and `end_turn` is never reached. When no Modal is active, `confirm` has no consumer and `end_turn` resolves.~~ With `end_turn` removed, Enter is exclusively a `confirm` action when a Modal is active. When no Modal is active, Enter has no consumer in MVP (it does NOT advance gameplay state — there is no turn to end).
| `reset_camera` | Space | `InputEventKey` | Gameplay | Return camera to default globe overview. Fires only when no Modal or Panel is capturing. |
| `camera_rotate` | Right Mouse Button + drag (≥ 4 px) | `InputEventMouseMotion` | Gameplay | Rotate globe. Mutually exclusive with `cancel` on right-click: drag ≥ 4 px = rotate; drag < 4 px = cancel. |
| `camera_zoom_in` | Scroll Wheel Up | `InputEventMouseButton` (WHEEL_UP) | Gameplay | Zoom toward globe surface. |
| `camera_zoom_out` | Scroll Wheel Down | `InputEventMouseButton` (WHEEL_DOWN) | Gameplay | Zoom away from globe surface. |

**Naming conventions:**
- Format: `verb_noun` (e.g., `end_turn`, `reset_camera`, `select`) — no platform prefixes (`mouse_`, `touch_`), no "click" in action names (touch-agnostic for future Tier 3+ parity).
- Godot built-in UI actions (`ui_accept`, `ui_cancel`, `ui_focus_next`) are used by Control nodes internally and are **not** listed here. They do not require custom mapping.
- No modifier-key shortcuts in MVP (e.g., no Ctrl+Z, no Shift+click). No context menus. Modifier keys and rich shortcut sets are Tier 1.5+.

> *(→ ADR candidate: InputMap Loading Strategy — whether default bindings are authored in Project Settings, a config resource, or set programmatically at startup. The GDD defines what bindings exist; the ADR defines where they live.)*

---

#### C.2 — Input Routing Hierarchy

Input events are routed in strict priority order. A layer that consumes an event marks it as handled; lower-priority layers never receive it.

**Priority order (highest to lowest):**

1. **Modal** — If any modal dialog is visible and active, it receives ALL input events. No event reaches Panel, HUD, or gameplay while a Modal is active. Modal blocking takes effect on the **same frame the Modal becomes visible** — not on animation completion.
2. **Panel** — If a game panel (e.g., Recruitment Panel, match setup screen) is open, it receives mouse and keyboard events. Gameplay map input is blocked behind any open Panel. Panel focus is a softer block than Modal — some HUD actions (e.g., `cancel`) may still resolve at Panel level.
3. **HUD** — The game's persistent overlay (turn indicator, end-turn button, Gold counter). HUD elements intercept clicks on their bounding areas. Input that doesn't hit any HUD element passes through to gameplay.
4. **Gameplay** — The globe, territory selection, unit selection, camera controls. Receives only events that no higher-priority layer consumed.

**Routing invariants:**
- A click on the globe through a transparent UI area must never fire if any opaque UI element logically covers it. Transparency to the eye ≠ transparency to input. Click disambiguation is determined by the UI layer's collision shape, not by visual opacity alone.
- The routing hierarchy must be enforced at the input routing layer, not by individual gameplay systems. Gameplay systems must not check "is a modal open?" themselves — the routing architecture guarantees they never receive events when a modal is active.

> *(→ ADR: Input Routing Architecture — whether the hierarchy is implemented via Godot's native `_input()`/`_unhandled_input()` cascade + `mouse_filter` properties, or via a custom `InputRouter` Autoload. The GDD defines the hierarchy as a rule; the ADR defines the mechanism. Both approaches are architecturally valid; they disagree on whether the engine handles routing or a custom manager does.)*

---

#### C.3 — Action Query Contract

**All systems must observe these rules:**

1. **Named actions only.** Use `Input.is_action_just_pressed(&"action_name")` for polling in `_process()`/`_physics_process()`, and `event.is_action_pressed(&"action_name")` for event-driven handling. StringName literals (`&"..."`) are required in hot paths — string literals (`"..."`) incur a runtime conversion on every call.
2. **No raw input checks.** `event.keycode`, `event.button_index`, and `event.position` may be read for supplementary data (e.g., mouse position on a `select` event) but must never be the primary gate for a named action.
3. **Action names are owned here.** If another GDD references an input action, it must use the exact name from C.1. No system may define an alias or a duplicate binding for an existing action.

---

#### C.4 — Platform Scope

| Platform | Input Method | Status | Notes |
|----------|-------------|--------|-------|
| Web (desktop) | Mouse + Keyboard | **MVP — fully supported** | Primary target. All actions in C.1 are defined and tested for this configuration. |
| Web (touch-capable browser) | Touch + synthesized Mouse | **MVP — partial** | `InputEventScreenTouch` is explicitly not handled in MVP. Touch-capable web browsers synthesize a corresponding `InputEventMouseButton` event; the system handles only the synthesized event. Intentional and documented — see C.6. |
| iOS / Android | Touch | **Tier 3+ — deferred** | Full touch support requires dedicated action bindings and a Touch Input ADR. No touch-specific rules apply until Tier 3. |
| Gamepad | Any | **Out of scope** | Gamepad support is not planned. No actions have gamepad bindings. |

---

#### C.5 — Cancel / Escape Context Rules

The `cancel` action is context-sensitive. It resolves at the highest-priority layer that has something to dismiss, then stops propagating. It **never** causes an irreversible state change.

| Active Context | `cancel` Effect |
|---------------|----------------|
| Modal open | Dismiss the modal. Input returns to the layer below. Same frame. |
| Unit or territory selected (no modal) | Deselect the unit/territory. |
| Recruitment panel open (no modal) | Close the panel. |
| No selection, no panel, no modal | Open the pause/in-match menu (if implemented). If no menu: no-op. |

**Right-click disambiguation with camera rotation:**
- Right Mouse Button held with mouse travel ≥ 4 px → `camera_rotate` fires; `cancel` does **not** fire on button release.
- Right Mouse Button pressed and released with mouse travel < 4 px → `cancel` fires; camera is not moved.
- The 4 px threshold is measured in screen pixels from the initial press position. The threshold check is the responsibility of the input routing layer, not individual gameplay systems.

---

#### C.6 — Web Touch Rule (MVP)

On web browsers with touch capability, Godot 4.6 fires both `InputEventScreenTouch` and a synthesized `InputEventMouseButton` for the same tap. In MVP:

- **Handle `InputEventMouseButton` only.** All input handlers check for `InputEventMouseButton`. `InputEventScreenTouch` events are not handled by any system in MVP.
- **No deduplication logic is needed.** The synthesized `InputEventMouseButton` is the authoritative pointer event in MVP. Tier 3 native touch inverts this rule — that transition belongs in a Tier 3 ADR.
- **Scroll wheel on web**: WHEEL_UP and WHEEL_DOWN events vary in behavior across browsers. Verify `camera_zoom_in` / `camera_zoom_out` in Chrome, Firefox, and Safari web exports before marking zoom tested.

---

### States and Transitions

The Input System does not own a state machine directly. Routing behavior is determined by the **active UI context**, which is set and signalled by UI Shell (#21).

| UI Context (set by UI Shell) | Input Routing Effect |
|------------------------------|---------------------|
| `CONTEXT_GAMEPLAY` | Normal state. Gameplay layer receives unhandled pointer and key events. HUD always active. |
| `CONTEXT_PANEL` | A UI Panel is open. Panel receives events first; map is blocked behind Panel bounds. |
| `CONTEXT_MODAL` | A Modal dialog is active. **All** input captured by Modal. Gameplay and HUD receive nothing. |

Context transitions are owned by UI Shell. The Input System does not call UI Shell; UI Shell signals context changes to which the routing layer responds.

---

### Interactions with Other Systems

| System | Input System Provides | That System Provides | Interface Owner |
|--------|----------------------|---------------------|----------------|
| **UI Shell (#21)** | Named action map (canonical action names); routing hierarchy rule | Active UI context (GAMEPLAY / PANEL / MODAL) | UI Shell sets context; Input System defines names + hierarchy |
| **Game Session Lifecycle (#1)** | `end_turn` action name (must match what HUD button triggers) | Nothing directly — Session's `end_turn()` is called by UI Shell in response to `end_turn` action | Session owns entry point; Input System defines the action name |
| **Unit Movement System (#12)** | `select` action name; mouse position on select event | Validates whether selected target is a legal move destination | Input System defines event names; Unit Movement owns validation |
| **Territory Claiming (#13)** | `select` action name (territory click) | Claims logic gated behind Session Query API | Input System defines event names |
| **Combat System (#14)** | `select` action name (attack intent) | Combat resolution | Input System defines event names |
| **Settlement System (#15)** | `select` action name (settlement click) | Settlement interaction | Input System defines event names |
| **Mobile Platform Integration (#32)** | `camera_rotate`, `camera_zoom_in/out` action names for remapping to touch gestures (Tier 3+) | Touch gesture recognizer (Tier 3+) | Input System defines canonical names; Mobile Integration adds touch bindings |

## Formulas

This system is a routing and naming layer. It performs no arithmetic calculations and produces no numeric outputs. There are no formulas to define.

### Constants

**DRAG_THRESHOLD_PX**

| Symbol | Type | Value | Unit | Description |
|--------|------|-------|------|-------------|
| `DRAG_THRESHOLD_PX` | int | 4 | screen pixels | Minimum mouse travel from RMB press position for `camera_rotate` to fire. Travel below this threshold causes `cancel` to fire on button release instead. |

- **Output range**: N/A — this is a decision threshold, not a formula output.
- **Scope**: Internal to the input routing layer. No other system reads this value directly; they receive only the resulting action name (`camera_rotate` or `cancel`).

> **Note**: Camera zoom speed, zoom limits, and scroll-to-zoom ratios are **not defined here**. They describe Camera System behavior in response to `camera_zoom_in`/`camera_zoom_out` events and belong in the Camera System GDD.

## Edge Cases

### Routing Edge Cases (E-1 through E-5)

- **E-1 — If a modal becomes visible on the same frame a globe click lands**: the modal consumes the click. Modal blocking takes effect when `visible = true` is assigned within the frame — not at frame end. Territory selection does not occur. The implementation must process the modal-visibility flag before dispatching pointer events within that frame.

- **E-2 — If two modals open simultaneously** (e.g., a victory modal and a forced event on the same frame): the second modal is queued and displayed after the first is dismissed. Only one modal is active (visible and input-capturing) at any time. Modals dismiss in LIFO order via `cancel`.

- **E-3 — If a modal is dismissed on the same frame a map click lands** (e.g., the confirm button is positioned over a territory): the modal dismissal processes first; the pointer-down event that caused the dismissal is already marked handled by the modal. The territory below does not receive a `select`. Only the next independent click (a new pointer-down event in a subsequent frame) can reach gameplay.

- **E-4 — If the UI Shell signals a context change mid-frame**: the new routing context applies to the next processed input event, not retroactively to events already dispatched in the current `_input()` pass. In-flight events are not re-dispatched.

- **E-5 — If a Panel is open and the player clicks a globe area visually uncovered by the panel**: input outside the Panel's collision bounding rectangle passes through to gameplay. Input inside the Panel's bounds is consumed by the Panel even if the territory behind it is visible. Transparency to the eye ≠ transparency to input.

### Cancel Disambiguation Edge Cases (E-6 through E-10)

- **E-6 — If `cancel` fires when both a modal AND a unit selection are active**: modal dismissal takes priority (highest-priority layer with something to dismiss). After the modal closes, the unit selection remains active — one `cancel` per dismissal level. A second `cancel` then clears the unit selection.

- **E-7 — If the player drags Right Mouse Button ≥ 4 px then drags back within 4 px before releasing**: `camera_rotate` already fired at threshold crossing. On release, `cancel` does **not** fire. The threshold is one-way: once `camera_rotate` is committed within a press/release cycle, it cannot revert to `cancel` regardless of final cursor position.

- **E-8 — If the player releases Right Mouse Button at exactly 4 px travel**: `camera_rotate` fires (threshold condition is `≥ 4 px`). `cancel` fires only when travel is strictly `< 4 px`.

- **E-9 — If Escape is pressed while a right-click camera_rotate drag is in progress**: Escape `cancel` resolves at the routing layer normally (dismiss modal, deselect, etc.). The in-progress `camera_rotate` gesture is not interrupted — it continues until Right Mouse Button is released. The two inputs are independent.

- **E-10 — If `cancel` fires with no modal, no selection, no panel, and no pause menu implemented**: result is a no-op. No error, no state change, no routing to gameplay. The unhandled event is silently consumed.

### Web Input Edge Cases (E-11 through E-15)

- **E-11 — If scroll wheel fires while hovering over a HUD element**: scroll passes through to gameplay (zoom), because MVP HUD elements do not consume scroll events. If a future Panel introduces a scrollable list, that Panel's `mouse_filter` must explicitly consume scroll within its bounds to prevent unintended globe zoom.

- **E-12 — If the browser window loses focus mid-drag** (Alt-Tab while holding Right Mouse Button): Godot's web export does not reliably receive a button-release event on focus loss. The `camera_rotate` gesture is left in a "button held" state. Fix: listen for `NOTIFICATION_WM_WINDOW_FOCUS_OUT` and synthetically cancel all in-progress drag gestures (treat held buttons as released). Without this, the camera rotates uncontrollably when focus returns and the mouse moves. *(High-priority implementation risk — flag for AC.)*

- **E-13 — If a touch-capable laptop browser fires both `InputEventScreenTouch` and `InputEventMouseButton` for the same tap**: per C.6, only `InputEventMouseButton` is handled. `InputEventScreenTouch` must be ignored (early return without `accept_event()`). This is intentional double-fire suppression.

- **E-14 — If scroll wheel delta magnitude varies across browsers**: `camera_zoom_in` and `camera_zoom_out` are boolean actions — the action either fired or it did not. Cross-browser delta variation is invisible to this system. Camera System must not read raw `event.factor` for zoom magnitude.

- **E-15 — If Middle Mouse Button (scroll-wheel press) is clicked**: not in the MVP action map. The event arrives at `_input()`, matches no named action, and is silently ignored. No error, no state change.

### Action Map Edge Cases (E-16 through E-19)

- **E-16 — If a system calls `Input.is_action_just_pressed(&"territory_select")` — an action name that does not exist**: Godot 4 prints `ERR_DOES_NOT_EXIST` in debug builds and returns `false` in release. The system silently never responds to input. This is a contract violation (C.3). `ERR_DOES_NOT_EXIST` in debug must be treated as a **blocking bug** — the system invented its own action name.

- **E-17 — If a system bypasses the action map and checks `event.keycode == KEY_ESCAPE` directly**: the raw key check fires regardless of routing context — a modal could be active and the check still fires in the gameplay layer. The exact class of bug C.3 forbids. The system must be refactored to `event.is_action_pressed(&"cancel")` in `_unhandled_input()`.

- **E-18 — If `confirm` is polled via `Input.is_action_just_pressed(&"confirm")` in `_process()`**: `confirm` and `end_turn` share the Enter key. Polling gives the action to whichever system polls first. `confirm` must be event-driven: the modal handles Enter in `_input()` and calls `accept_event()`; `end_turn` in `_unhandled_input()` never receives it. *(High-priority implementation risk — flag for AC.)*

- **E-19 — If a system calls `InputMap.add_action("select")` at startup when the action already exists**: Godot 4 silently ignores it. Not a crash, but a code smell — the system believes it owns action registration. Only the Input System (or its designated loader) may call `InputMap.add_action()`.

### Platform Scope Edge Cases (E-20 through E-24)

- **E-20 — If a gamepad is connected on the web build**: Godot detects it via `joy_connection_changed`. No gamepad bindings exist in the MVP action map; all gamepad input is silently ignored. Connecting a controller must not destabilize mouse+keyboard behavior.

- **E-21 — If a touch-enabled laptop user taps the globe with a finger**: `InputEventScreenTouch` is ignored; the browser synthesizes `InputEventMouseButton`, which fires as a `select`. Single taps work. Multi-touch pinch-to-zoom fires only `InputEventScreenTouch` — silently ignored in MVP.

- **E-22 — If the player uses a stylus**: most browsers synthesize `InputEventMouseButton` from stylus taps identically to touch. Stylus hover generates `InputEventMouseMotion` with `button_mask == 0`, treated as mouse movement. No special handling required. Stylus pressure and tilt are not surfaced.

- **E-23 — If the web build is embedded in an iframe** (e.g., itch.io): the browser may restrict keyboard focus until the player clicks inside the iframe. Before the first click, keyboard actions (`end_turn` via Enter, `cancel` via Escape) will not reach the game. The HUD "End Turn" button must always be mouse-clickable as the fallback; the first turn must always be endable without keyboard focus.

- **E-24 — If the game is accessed on iOS Safari before Tier 3**: iOS Safari fires only `InputEventScreenTouch` (no synthesized mouse events). All gameplay interaction is non-functional. This is a **known, accepted, documented limitation** — not a bug. MVP testing is scoped to desktop web browsers (Chrome, Firefox, Safari on macOS/Windows) only.

## Dependencies

### Upstream Dependencies

The Input System has **no upstream gameplay dependencies**. It does not depend on any other game system GDD — it is the first link in the input chain.

**Hard engine dependencies (Godot 4.6):**

| Dependency | Type | Why |
|-----------|------|-----|
| Godot `InputMap` | Hard — engine API | Stores named action definitions and default bindings. All action names from C.1 must be registered here before any system queries them. |
| `_input()` / `_unhandled_input()` cascade | Hard — engine mechanism | The engine's built-in event propagation order is the foundation of the routing hierarchy. The routing ADR (→ ADR: Input Routing Architecture) will determine how much of this mechanism is used directly vs. wrapped. |
| `InputEventMouseButton`, `InputEventKey`, `InputEventMouseMotion` | Hard — engine types | The event classes handled by the named actions in C.1. No custom event types are introduced. |
| Web export platform | Hard — target platform | `NOTIFICATION_WM_WINDOW_FOCUS_OUT`, scroll wheel behavior, and touch-event synthesis are Web-specific. MVP input assumptions are valid only in Godot's HTML5/Web export. |

---

### Downstream Dependents

Every system that responds to player input depends on this GDD's action map (C.1) and routing rules (C.2). Changes to an action name in C.1 are **breaking changes** for every dependent system.

| Dependent System | Dependency Type | What They Take From This GDD |
|-----------------|----------------|------------------------------|
| **UI Shell (#21)** | Hard | Canonical action names (`cancel`, `end_turn`, `confirm`); routing hierarchy rule (Modal > Panel > HUD > Gameplay); context-change ownership (UI Shell signals the context; Input routing layer responds) |
| **Game Session Lifecycle (#1)** | Hard | `end_turn` action name — the HUD "End Turn" button triggers `session.end_turn()` in response to this named action. Name change breaks the lifecycle's turn-commit flow. |
| **Unit Movement System (#12)** | Hard | `select` action name + mouse position on select event — Unit Movement uses `select` to identify the destination territory. |
| **Territory Claiming (#13)** | Hard | `select` action name (territory click initiates the claiming prompt). |
| **Combat System (#14)** | Hard | `select` action name (clicking an enemy territory signals attack intent). |
| **Settlement System (#15)** | Hard | `select` action name (settlement click triggers settlement interaction). |
| **Camera System** *(future GDD)* | Hard | `camera_rotate`, `camera_zoom_in`, `camera_zoom_out`, `reset_camera` action names; `DRAG_THRESHOLD_PX` behavioral contract (Camera receives `camera_rotate` only after the threshold fires — it must not independently track RMB position). |
| **Mobile Platform Integration (#32)** | Soft — Tier 3+ | Action names for touch gesture remapping (`camera_rotate` → pinch/swipe, `select` → tap). This dependency activates only when Tier 3 touch support begins. |

---

### Bidirectionality Compliance

Per the design doc rules, these GDDs must reference the Input System in their own Dependencies section when authored:

- UI Shell (#21)
- Game Session Lifecycle (#1) — *already authored; Input System not yet listed (authored before this GDD). Add in the next consistency-check pass.*
- Unit Movement System (#12)
- Territory Claiming (#13)
- Combat System (#14)
- Settlement System (#15)
- Camera System *(future GDD — note when authored)*

---

### External Dependencies

| Dependency | Why |
|-----------|-----|
| **Godot 4.6 input subsystem** | Version-specific behavior: dual-focus system (mouse focus ≠ keyboard focus, changed in 4.4+); touch event synthesis on web; `NOTIFICATION_WM_WINDOW_FOCUS_OUT` for focus-loss detection (E-12). Verify behavior under Godot 4.6 specifically — do not assume 4.3 input docs are accurate for all edge cases. |
| **GdUnit4 (test framework)** | Input simulation in unit tests requires GdUnit4's input simulation utilities (`simulate_input_action_pressed()` / `simulate_input_action_released()`). Acceptance criteria tests (especially AC for E-1, E-7, E-12, E-18) depend on this capability. |
| **Browser platform (Web export)** | Scroll wheel delta variation across Chrome/Firefox/Safari; keyboard focus behavior inside iframes (E-23); touch-event synthesis consistency (E-13). These are not Godot's responsibility — they must be verified in actual browser exports, not headless test runs. |

## Tuning Knobs

### TK-1 — DRAG_THRESHOLD_PX (Right-Click Disambiguation)

| Knob | Current Value | Safe Range | Unit |
|------|--------------|------------|------|
| `DRAG_THRESHOLD_PX` | 4 | 2 – 8 | screen pixels |

**What it controls:** The minimum right-mouse-button drag distance that triggers `camera_rotate` instead of `cancel`. Below the threshold, RMB press+release fires `cancel`. At or above, `camera_rotate` activates and `cancel` is suppressed for that press/release cycle.

**Effect of increasing (toward 8):** Players must drag further before camera rotation commits. Incidental tiny drags during a right-click never accidentally start camera rotation — cancel behavior feels more reliable. Downside: players who expect immediate camera response feel a dead-zone delay before rotation begins.

**Effect of decreasing (toward 2):** Camera rotation activates with very small movements — responsive, low-latency camera feel. Downside: players who intend to right-click cancel (e.g., pressing and very slightly moving the mouse) accidentally trigger camera rotation instead.

**Tuning guidance:** 4 px is chosen as a baseline that discriminates intentional drags from incidental mouse drift at typical desktop DPI (96–120 DPI). Tune based on playtest feedback on one of two symptoms:
- *"Camera keeps rotating when I just right-clicked"* → increase toward 6–8 px.
- *"I have to drag so far before the camera moves"* → decrease toward 2–3 px.

**Do not tune to 0.** Zero means every RMB press immediately commits to `camera_rotate`, making right-click cancel unreachable via mouse (Escape keyboard-only is the only cancel path). This breaks the C.5 context rules.

> **Implementation note:** This constant lives in the input routing layer. It is not exposed to other systems. Other systems receive only the resolved action name (`camera_rotate` or `cancel`) — they never read the raw threshold value.

---

### TK-2 — Action Key Bindings (Planned — Tier 1.5+)

**Current status:** In MVP, the action bindings defined in C.1 are **fixed**. Players cannot remap keys in-game. Default bindings are authored in Project Settings (or programmatically — see → ADR: InputMap Loading Strategy).

**Planned tuning:** Tier 1.5+ introduces an in-game key remapping UI. When implemented, each action in C.1 becomes player-configurable within the following constraints:
- `confirm` and `end_turn` bindings must not be set to identical keys (Enter is the shared default — at Tier 1.5, these should be split to distinct defaults).
- `cancel` / Escape must always have an Escape-key fallback that cannot be removed (Web platform iframe requirement — see E-23).
- Camera actions (`camera_rotate`, `camera_zoom_in`, `camera_zoom_out`, `reset_camera`) may be remapped as a group.

**Safe range:** N/A — this is a feature flag, not a numeric value. Tier 1.5 delivers the remapping UI as a feature, not as a value change.

## Visual/Audio Requirements

The Input System is a routing and naming layer only. It produces no visual output and triggers no audio directly. Visual and audio responses to named actions are owned by other systems:

- **Selection feedback** (territory highlight, unit ring) → UI Shell (#21) / Map Rendering
- **Cancel/dismiss feedback** (modal close animation, panel slide) → UI Shell (#21)
- **Camera movement** (rotation inertia, zoom lerp) → Camera System (future GDD)
- **Action confirmation sound** (button click, modal dismiss chime) → Audio System (future GDD)

No art assets or audio events are required by this GDD.

## UI Requirements

The Input System defines no UI elements. Its outputs are named action events and routing decisions, not visual components.

**Upstream UI dependency**: The routing hierarchy (C.2) requires UI Shell (#21) to:
1. Signal active UI context changes (`CONTEXT_GAMEPLAY`, `CONTEXT_PANEL`, `CONTEXT_MODAL`) so the routing layer can respond.
2. Ensure the "End Turn" HUD button is always mouse-clickable — it is the keyboard-focus fallback for iframe-embedded builds (E-23, AC-WEB-06).

**Tier 1.5+ UI requirement**: Key remapping (TK-2) will require a settings screen capable of displaying current bindings, allowing per-action rebinding with conflict detection, and enforcing the Escape-key-always-available constraint. That screen spec belongs in a Tier 1.5 UX document, not this GDD.

## Acceptance Criteria

### AC-MAP — Named Action Map (C.1)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-MAP-01 | All 8 MVP actions (`select`, `cancel`, `end_turn`, `confirm`, `reset_camera`, `camera_rotate`, `camera_zoom_in`, `camera_zoom_out`) are registered in Godot's `InputMap` at game startup. Querying any via `InputMap.has_action(&"action_name")` returns `true` before the first frame of gameplay. | C.1 |
| AC-MAP-02 | Each action's default binding matches C.1: `select` = LMB, `cancel` = Escape + RMB, `end_turn` = Enter, `confirm` = Enter, `reset_camera` = Space, `camera_rotate` = RMB+drag, `camera_zoom_in` = Scroll Up, `camera_zoom_out` = Scroll Down. | C.1 |
| AC-MAP-03 | No action name outside the 8 defined in C.1 is registered by any gameplay or UI system. Searching all `.gd` files for `InputMap.add_action(` finds calls only in the designated input loader. | C.1, E-19 |
| AC-MAP-04 | No gameplay or UI `.gd` file contains a raw key/button check (`event.keycode`, `event.button_index` as a primary gate, `KEY_ESCAPE`, `MOUSE_BUTTON_LEFT`, `MOUSE_BUTTON_RIGHT`) in place of a named action query. Static code scan returns zero violations. | C.3 |
| AC-MAP-05 | All named action queries in hot paths (`_process`, `_physics_process`) use StringName literals (`&"action_name"`), not plain string literals. Static code scan returns zero plain-string usages in polling contexts. | C.3 |

### AC-ROUTE — Input Routing Hierarchy (C.2)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-ROUTE-01 | When a modal is active, pressing `select` (LMB click on globe) produces no territory selection. The modal remains open. Selection state is unchanged after the click. | C.2 |
| AC-ROUTE-02 | When a modal is active, pressing `reset_camera` (Space) does not move the camera. Modal remains open; camera position unchanged. | C.2 |
| AC-ROUTE-03 | When a modal is active, pressing `end_turn` (Enter) does not advance the turn. Turn counter and active player are unchanged. The modal handles Enter as `confirm` if applicable. | C.2, E-18 |
| AC-ROUTE-04 | When a Panel is open with no modal, clicking inside the Panel's bounding rectangle does not produce a territory selection behind the Panel. | C.2 |
| AC-ROUTE-05 | When a Panel is open with no modal, clicking outside the Panel's bounding rectangle on the globe does produce a territory selection (or camera action) as normal. | C.2, E-5 |
| AC-ROUTE-06 | When no modal and no Panel are active, a globe click reaches the gameplay layer and selects the territory under cursor (or fires a camera action if appropriate). | C.2 |
| AC-ROUTE-07 | **[E-1 — High Risk]** A modal that becomes visible on the same frame as a globe click consumes that click. Territory selection does NOT occur. Verified by simulating a `select` event on the same frame that `modal.visible = true` is assigned; post-frame state shows no selected territory and modal still open. | C.2, E-1 |
| AC-ROUTE-08 | **[E-3]** When a modal is dismissed by clicking its confirm/close button and that button is positioned over a territory, the territory beneath is NOT selected on that same click. Only a subsequent independent click can select the territory. | E-3 |
| AC-ROUTE-09 | **[E-4]** A UI context change signalled mid-frame takes effect on the next input event, not retroactively on events already dispatched in the current `_input()` pass. No event is double-dispatched or re-routed. | E-4 |

### AC-CANCEL — Cancel Walk and Context Rules (C.5)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-CANCEL-01 | When a modal is open, pressing `cancel` (Escape) dismisses the modal. Modal closes; input returns to next layer. Gameplay state (selected territory, turn state) is unchanged. | C.5 |
| AC-CANCEL-02 | When a modal is open and a territory is selected, a single `cancel` press dismisses only the modal. The territory remains selected. A second `cancel` then clears the selection. | C.5, E-6 |
| AC-CANCEL-03 | When no modal is open and a territory or unit is selected, pressing `cancel` clears the selection. No irreversible state change occurs (no unit moved, no turn ended, no claim submitted). | C.5 |
| AC-CANCEL-04 | When a Recruitment Panel is open and no modal is active, pressing `cancel` closes the Panel. No modal appears; no gameplay state changes. | C.5 |
| AC-CANCEL-05 | When no modal, no Panel, no active selection exist and no pause menu is implemented, pressing `cancel` produces no visible change and no error. Game continues normally. | C.5, E-10 |
| AC-CANCEL-06 | **[E-9]** Pressing Escape while a `camera_rotate` RMB drag is in progress processes `cancel` normally (dismiss modal / deselect) without interrupting the ongoing camera rotation. Camera continues rotating until RMB is released. | E-9 |

### AC-RMB — Right-Click Disambiguation (C.5 / TK-1)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-RMB-01 | RMB pressed and released with cursor travel < 4 px fires `cancel`. No camera movement occurs. | C.5, TK-1 |
| AC-RMB-02 | RMB pressed and cursor dragged to exactly 4 px travel fires `camera_rotate`. `cancel` does NOT fire. Camera rotation begins at threshold crossing, not on button release. | C.5, E-8, TK-1 |
| AC-RMB-03 | RMB pressed and cursor dragged to > 4 px travel fires `camera_rotate`. `cancel` does NOT fire on button release. | C.5, TK-1 |
| AC-RMB-04 | **[E-7 — High Risk]** RMB dragged ≥ 4 px then dragged back within 4 px before release: `camera_rotate` remains committed. `cancel` does NOT fire on release. Threshold crossing is one-way and irreversible within a single press/release cycle. | E-7, TK-1 |
| AC-RMB-05 | `DRAG_THRESHOLD_PX` is defined in the input routing layer only. No gameplay system, Camera System, or UI system reads this constant or independently tracks RMB position. They receive only the resolved action name. | C.5, TK-1 |
| AC-RMB-06 | **[TK-1 boundary]** Setting `DRAG_THRESHOLD_PX = 2`: drag of exactly 2 px fires `camera_rotate`; 1 px fires `cancel`. Setting to `8`: exactly 8 px fires `camera_rotate`; 7 px fires `cancel`. Both values produce correct binary outcomes with no crash or undefined behavior. | TK-1 |

### AC-WEB — Web and Platform Scope (C.4, C.6)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-WEB-01 | `InputEventScreenTouch` events are not handled by any system in MVP. Firing a synthetic `InputEventScreenTouch` produces no state change, no `select`, no `cancel`. No `accept_event()` is called in response to this event type. | C.6, E-13 |
| AC-WEB-02 | A single finger tap on a touch-capable laptop browser (which synthesizes `InputEventMouseButton`) produces a `select` action identical to a mouse click. The `InputEventScreenTouch` component is silently ignored. | C.6, E-21 |
| AC-WEB-03 | `camera_zoom_in` and `camera_zoom_out` fire correctly from Scroll Wheel events in the Godot Web export tested in Chrome, Firefox, and Safari on macOS or Windows. No raw `event.factor` is read by the Camera System — the action fires as a boolean event. | C.6, E-14 |
| AC-WEB-04 | Connecting a gamepad to the web build does not disrupt mouse+keyboard input. Pressing gamepad buttons produces no named action. The `joy_connection_changed` signal fires but causes no behavioral change. | C.4, E-20 |
| AC-WEB-05 | **[E-12 — High Risk]** Browser window losing focus during an active RMB drag (simulated via `NOTIFICATION_WM_WINDOW_FOCUS_OUT`) cancels all in-progress drag gestures. After refocusing, moving the mouse does not produce continued `camera_rotate` events. | E-12 |
| AC-WEB-06 | **[E-23]** When embedded in an iframe and keyboard focus has not yet been granted, the HUD "End Turn" button remains clickable via mouse and successfully ends the turn. The player is never forced to use keyboard to complete their first turn. | E-23 |
| AC-WEB-07 | **[E-24 — Documented Limitation]** On iOS Safari, all gameplay interaction being non-functional is the accepted, documented state. A tester records "Confirmed non-functional on iOS Safari — expected per E-24, deferred to Tier 3" and does NOT file a bug. | C.4, E-24 |

### AC-CONTRACT — Naming and Polling Contract (C.3)

| ID | Criterion | Rule Ref |
|----|-----------|----------|
| AC-CONTRACT-01 | **[E-18 — High Risk]** `confirm` (Enter) is handled event-driven via `_input()` + `accept_event()` in the Modal system. When a modal is active, pressing Enter closes the modal and does NOT advance the turn. `end_turn` in `_unhandled_input()` never receives the Enter event while a modal is active. | E-18, C.3 |
| AC-CONTRACT-02 | **[E-16]** Querying an action not in the C.1 map (e.g., `&"territory_select"`) in a debug build produces a Godot `ERR_DOES_NOT_EXIST` error. This error is treated as a blocking bug in CI — build does not pass QA hand-off with any such error in the log. | E-16, C.3 |
| AC-CONTRACT-03 | **[E-17]** No `.gd` file in `src/` uses `event.keycode == KEY_ESCAPE` or equivalent raw escape-key check as a primary gate. Static code scan using `grep -r "KEY_ESCAPE\|KEY_ENTER\|MOUSE_BUTTON_RIGHT\|MOUSE_BUTTON_LEFT" src/` returns zero matches in production game code. | E-17, C.3 |
| AC-CONTRACT-04 | **[E-19]** `InputMap.add_action()` is called only from the designated input loader. Static code scan confirms no other autoload or UI/gameplay script calls it. | E-19, C.3 |
| AC-CONTRACT-05 | **[E-11]** Scrolling while hovering over a HUD element fires `camera_zoom_in` or `camera_zoom_out`. HUD elements do not consume scroll events. (Re-evaluate if a scrollable Panel is introduced.) | E-11 |

### AC-RISK — High-Risk Regression Targets

The four highest-risk edge cases (E-1, E-7, E-12, E-18) are surfaced as a standalone regression checklist. Any regression in these behaviors is an **S1 defect**.

| ID | Criterion | Severity | Rule Ref |
|----|-----------|----------|----------|
| AC-RISK-01 | Modal-on-same-frame click: modal opens and click lands in the same frame → territory NOT selected, modal open. | S1 | E-1 |
| AC-RISK-02 | RMB drag-back: drag ≥ 4 px then return within 4 px before release → `camera_rotate` committed, `cancel` NOT fired on release. | S2 | E-7 |
| AC-RISK-03 | Focus-loss mid-drag: `NOTIFICATION_WM_WINDOW_FOCUS_OUT` during RMB drag → all drag gestures cancelled, no runaway rotation after refocus. | S1 | E-12 |
| AC-RISK-04 | Confirm polling: Enter while modal active → modal closes, turn does NOT advance. `confirm` is event-driven, not polled. | S1 | E-18 |

### Deferred Criteria (Tier 1.5+)

Explicitly out of scope for MVP. Recorded to prevent omission when the relevant tier begins.

| Deferred Item | Tier | Prerequisite |
|---------------|------|--------------|
| Key remapping UI: player changes `end_turn` binding; new binding fires `end_turn`; old binding no longer fires it. | 1.5 | Remapping UI; `confirm`/`end_turn` split to distinct default keys |
| Remapping guard: player cannot remove Escape as a `cancel` fallback (iframe focus requirement, E-23). | 1.5 | Remapping UI with binding validation |
| Modifier key shortcuts (Ctrl+Z, Shift+click): combos fire correctly and don't conflict with named actions. | 1.5 | Modifier shortcut spec |
| Touch gesture parity: pinch-to-zoom fires `camera_zoom_in`/`camera_zoom_out`; two-finger drag fires `camera_rotate` on mobile. | 3 | Touch Input ADR, Mobile Platform Integration (#32) |
| `InputEventScreenTouch` becomes authoritative: `InputEventMouseButton` synthesis suppressed at Tier 3 (inverts C.6 rule). | 3 | Tier 3 Touch Input ADR |
| iOS Safari functional testing: all 8 named actions verified on touch-only platform. | 3 | Apple Developer account, Xcode, Tier 3 milestone |
| Scrollable Panel scroll containment: scroll inside a scrollable Panel does not fire zoom actions. | When first scrollable Panel is introduced | Panel scroll spec |

## Open Questions

### Resolved Design Questions
None open — all design decisions in this GDD are resolved at the design level.

### Architecture Decisions Required Before Implementation

The following questions are resolved at the design level (this GDD defines the required behavior) but unresolved at the implementation level. Each requires an ADR before coding begins:

| ADR Candidate | Decision Needed | Risk if Deferred |
|---------------|----------------|-----------------|
| **ADR: Input Routing Architecture** | Godot native `_input()`/`_unhandled_input()` cascade + `mouse_filter` vs. custom `InputRouter` Autoload. Both approaches implement the same routing hierarchy; they differ on who owns routing logic. | High — wrong architecture causes invisible input blocking bugs. The phantom-select from E-17 (raw key check bypasses routing) and the same-frame race from E-1 are both consequences of unresolved routing ownership. |
| **ADR: InputMap Loading Strategy** | Default bindings authored in Project Settings UI vs. a `.tres` config resource vs. programmatic registration at startup. | Medium — affects testability (can tests reset bindings between runs?) and Tier 1.5 remapping implementation path. |
| **ADR: Modal Blocking Implementation** | How `modal.visible = true` is guaranteed to process before pointer event dispatch on the same frame (AC-ROUTE-07 / E-1). Options: process modals in `_physics_process` (before `_input`); use a deferred signal; use `call_deferred` to defer the pointer event. | High — the same-frame race is the most likely source of phantom territory selections in testing if left unresolved. |
| **ADR: Touch/Mouse Deduplication (Tier 3)** | How to invert C.6 at Tier 3: switch from `InputEventMouseButton` to `InputEventScreenTouch` as the authoritative event while avoiding double-fire. | Low for MVP — but the inversion intent should be documented before Tier 3 begins, so the architecture is not surprised by the behavioral flip. |

---

## G-10 Addendum — camera_rotate Drag Threshold Override (2026-05-03)

**Source**: Camera Control GDD (#20), CC-8 and Section F (Dependencies).

**Change**: The `camera_rotate` action uses `CAMERA_DRAG_THRESHOLD_PX = 8` instead of the global `DRAG_THRESHOLD_PX = 4`.

**Rationale**: Globe rotation drag at 4px produces accidental globe rotation when the player intends to click territory name labels in Globe Overview. The UX Designer determined that 8px provides reliable click-vs-drag discrimination for the globe interaction specifically, while remaining responsive enough that intentional drags do not feel sluggish.

**Impact on existing rules**:
- TK-1 (`DRAG_THRESHOLD_PX = 4`) remains the global default for all actions **except** `camera_rotate`.
- AC-RMB-02 and AC-RMB-03 must be updated: replace "4 px" with "8 px" for `camera_rotate` test cases.
- AC-RMB-06 remains valid (boundary test now uses CAMERA_DRAG_THRESHOLD_PX, not DRAG_THRESHOLD_PX).
- Camera Control owns `CAMERA_DRAG_THRESHOLD_PX` as a tuning knob (see Camera Control GDD, Section G). The Input System routing layer reads this value from Camera Control and applies it to the `camera_rotate` action only.

**AC-RMB-02 (updated)**: RMB pressed and cursor dragged to exactly 8 px fires `camera_rotate`. `cancel` does NOT fire. Camera rotation begins at threshold crossing.

**AC-RMB-03 (updated)**: RMB pressed and cursor dragged to > 8 px fires `camera_rotate`. `cancel` does NOT fire on button release.

---

## RT-EXT-1 Addendum — `end_turn` Action Removal (2026-05-04)

*Required by UI Shell GDD DG-1 + Multiplayer Networking real-time-revision context*

**The `end_turn` action is removed from the action map.** Real-time simultaneous play (per game-concept.md 2026-05-02 revision) has no turn boundaries — there is no "end of turn" event for the player to commit. The action was a hot-seat-era leftover that should not have survived the real-time revision.

### Action Map Change (effective 2026-05-04)

The MVP action map is reduced from 8 actions to 7:
- `select` — LMB
- `cancel` — Escape / RMB-no-drag
- `confirm` — Enter (Modal only)
- `reset_camera` — Space
- `camera_rotate` — RMB+drag
- `camera_zoom_in` — Scroll Up
- `camera_zoom_out` — Scroll Down
- ~~`end_turn`~~ — **REMOVED**

Any consumer that previously referenced `end_turn` as a routed action must be updated:
- HUD's "End Turn" button: removed (UI Shell GUS-5 — only Concede/Yield button remains in HUD)
- Game Session's `end_turn()` entry point: removed (per Game Session real-time revision)

### Vestigial References in This GDD

The following sections contain references to `end_turn` that predate this addendum and should be cleaned up in the next Input System revision pass (deferred — not blocking GDD authoring or implementation since the action genuinely doesn't exist):

- Section A Overview (line 11) — example list mentioning `end_turn`
- Section C.1 action map row — flagged with strikethrough (this addendum)
- Section C.1 shared-binding note — flagged with strikethrough
- Section D naming-format examples — `end_turn` cited as example of valid naming
- Interactions table (Game Session row) — `end_turn` action name referenced
- Edge cases E-18, E-23 — `end_turn` referenced
- Dependencies table (UI Shell, Game Session rows) — `end_turn` referenced
- Acceptance criteria AC-MAP-01, AC-MAP-02, AC-ROUTE-03, AC-CONTRACT-01 — `end_turn` test conditions

These references are historically accurate to the hot-seat era but no longer functionally apply. The action map change above is authoritative.

### Cross-System Updates

- **UI Shell (#21)**: GUS-5 already specifies Concede as the HUD's only player input. UI-Shell DG-1 closes.
- **Game Session Lifecycle (#1)**: Real-time revision (2026-05-02) already removed the `end_turn()` entry point. Aligned.
- **No other downstream systems**: `end_turn` had no consumer outside HUD button → Session entry point. Both removed.

### Confirmation

This addendum closes UI Shell DG-1 and resolves the cross-GDD inconsistency surfaced during /review-all-gdds preparation. The Input System GDD's full cleanup of vestigial references is deferred to a future revision pass.
