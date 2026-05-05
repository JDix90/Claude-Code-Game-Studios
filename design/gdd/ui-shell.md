# UI Shell

> **Status**: Complete — CD-GDD-ALIGN REVISED 2026-05-03
> **Author**: User + Agents
> **Last Updated**: 2026-05-03
> **Implements Pillar**: 4 (Decisive Inputs, primary), 1 (At a Glance the World), 3 (Ownership Feels Real); reinforces Pillar 2 (Placement is the Puzzle) by asymmetric information disclosure (opponent Gold hidden — see GUS-1 item 3)

## Overview

The UI Shell is the presentation and routing layer that sits between Empire Globe's gameplay systems and the player's screen. It is organized into four named subsystems — **HUD** (persistent match-state display), **Modal** (full-capture confirmation dialogs), **Notification Queue** (transient event callouts), and **Panel** (contextual detail overlays) — and owns the active UI context that the Input System uses to route input events. **MVP delivers HUD and Modal**; Notification Queue and Panel are Tier 1.5 additions. The UI Shell does not compute gameplay outcomes — it observes game-state signals from Session, Territory State, and Win Condition Tracker, and presents their outputs. It calls Session's `concede()` entry point in MVP, always pre-conditioned by a Modal confirmation; Session's `begin_match()` and `reset_session()` are owned by the pre-match flow and Victory Screen respectively, not by UI Shell.

**HUD** is the command table that is always visible during a match: the per-player territory count (SECURED vs `win_threshold_count`), the Gold reserve, faction color indicators, and the Concede affordance. It subscribes to `ownership_changed` (Territory State) for live territory counts, and to `gold_changed` (Game Session) for the Gold display. When `victory_achieved` fires, the HUD hides within one frame — the Victory Screen takes over.

**Modal** is the system that ensures irreversible decisions are never accidental. A concession confirmation, a "claim this territory?" dialog — these are Modal's territory. While a Modal is active, all input is captured by the Modal; no globe tap, no unit order, no HUD button can fire underneath it. This is the Input System's CONTEXT_MODAL state, which UI Shell is responsible for entering and exiting.

**Notification Queue** (Tier 1.5) is the transient callout layer — a capital conquest alert, a territory-loss flash, a "player disconnected" banner. Events queue and appear sequentially; they do not block input (no modal capture). **Panel** (Tier 1.5) is the contextual detail layer — recruitment interfaces, territory inspection panels — that partially occlude the game view while remaining dismissible.

The player never names the subsystems. They experience their absence when a click registers somewhere it shouldn't, or when a modal fails to precede a concession. Done right, the UI Shell is invisible — and that invisibility is the design.

## Player Fantasy

You stand at the war room table. The HUD is not a screen overlay — it is the instruments arrayed before a commander who needs to know, at a glance, whether the empire holds. Territory counts and Gold reserves don't scroll past; they report.

The modals are aides-de-camp. When you reach for an irreversible action — conceding, claiming — one steps forward: *"Are you certain, Commander?"* Not to slow you down. To make sure the action is yours.

The moment this earns: the game is close, your finger moves toward Concede, the dialog appears — and you realize you'd misread the count. You're still in it. The UI just saved your campaign.

*Pillars: 4 (Decisive Inputs, primary) · 1 (At a Glance the World) · 3 (Ownership Feels Real)*

## Detailed Design

### Core Rules

#### HUD Rules

**GUS-1 — HUD displays exactly four data elements during PLAYING.** No more, no less:
1. **Local player's territory count**: integer SECURED count vs. `win_threshold_count` (e.g., "3/7"), faction-colored.
2. **Opponent's territory count**: integer SECURED count vs. `win_threshold_count`, opponent-faction-colored. Territory ownership is public information (visible on the globe), so the count is too.
3. **Local player's Gold reserve**: integer Gold value, with the local faction color marker. **Opponent's Gold is NEVER displayed** — opponent economy is private information (Pillar 2 reinforcement).
4. **Concede affordance**: a single labeled button (see GUS-5).

No turn indicator, no clock, no opponent-Gold display. The HUD shows only what the commander needs to know "at a glance."

**GUS-2 — HUD visibility lifecycle.**
1. Default state: invisible (`visible = false`). UI Shell starts in `INACTIVE`.
2. On `match_started(faction_ids)`: HUD becomes visible. Faction colors are read once from Faction Data via `get_faction_color(faction_id)`. Local Gold counter seeds via `GameSession.get_gold_reserve(local_faction_id)` (only local; opponent value is not requested).
3. During `PLAYING`: HUD remains continuously visible — including while a modal is open (the modal renders ABOVE the HUD; the HUD data must remain readable behind it — see GUS-12).
4. On `victory_achieved(winner_faction_id)`: HUD hides on the same frame the signal is received. Same-frame contract: `visible = false` is assigned synchronously inside the signal handler. No transition animation.
5. On `match_cancelled(reason)`: HUD hides immediately; UI Shell returns to `INACTIVE`.

**GUS-3 — HUD signal subscriptions** (all established at `match_started`, all torn down on `victory_achieved` / `match_cancelled`):
- `Territory_State.ownership_changed(territory_id, old_owner_faction_id, new_owner_faction_id)` → updates territory counters per GUS-4
- `GameSession.gold_changed(faction_id, new_amount)` → updates Gold display **only if `faction_id == local_player_faction_id`**; `gold_changed` events for the opponent are received but discarded
- `GameSession.player_connected(faction_id)` / `player_disconnected(faction_id)` → reserved for Tier 1.5 Notification Queue; no MVP visual
- `WinConditionTracker.victory_achieved(winner_faction_id)` → triggers `VICTORY` transition (GUS-2.4)
- `GameSession.match_cancelled(reason)` → triggers `INACTIVE` transition (GUS-2.5)

Stale signal handlers on a hidden HUD are a bug. All connections must be torn down on hide.

**GUS-4 — Territory counter delta protocol.** On `ownership_changed(territory_id, old_owner, new_owner)`:
1. If `old_owner` is one of the two participating factions: decrement that faction's territory counter by 1.
2. If `new_owner` is one of the two participating factions: increment that faction's territory counter by 1.
3. If either is `NEUTRAL_FACTION_ID` (registry: `"neutral"`): no counter change for that side.
4. Counters floor at 0. A negative computed count indicates a signal-ordering bug; clamp to 0 and log a warning.

Counters are updated by delta — never by re-querying Territory State for a full faction-territory list (which would be O(N) per event).

**GUS-5 — The Concede affordance is the HUD's only player input.** The button — labeled "Yield" for verb-consistency with the modal copy in GUS-13 — is positioned in a corner of the HUD with a minimum 44×44 px touch target (web accessibility / future mobile). It is enabled when match state is `PLAYING` AND no modal is currently active.

> Naming note: throughout this GDD the affordance is called the "Concede affordance" or "Concede button" as design vocabulary; the player-visible label is "Yield." The function this button ultimately triggers (`GameSession.concede(faction_id)`) retains its API name — it is a locked cross-system contract.

A `select` action on the Concede button bounds opens the concession confirmation modal (GUS-13) — it does NOT call `GameSession.concede()` directly. The button is wired to display the modal; the modal's Confirm button is wired to call `concede()`.

**GUS-6 — There is no "Back" affordance during PLAYING.** "Back" exists only in Panel context (Tier 1.5) as a panel-dismissal label. In MVP HUD, there is no Back button, no pause menu, no "leave match" affordance other than Concede. The real-time simultaneous model has no "previous screen" to return to mid-match.

**GUS-7 — HUD does not handle keyboard shortcuts in MVP.** The Concede button is mouse/touch only. There is no keyboard binding for concession — making the action keyboard-accessible would lower the friction below the deliberation threshold the modal exists to enforce.

#### Modal Rules

**GUS-8 — In MVP, exactly one modal type exists: the concession confirmation modal.** No claim confirmation, no "are you sure" for any other action. The modal LIFO stack depth is effectively 1 in MVP. New modal types added at Tier 1.5+ must extend this enumeration explicitly — ad-hoc modal construction is forbidden.

**GUS-9 — Modal input-capture contract (same-frame guarantee).** When a modal opens:
1. UI Shell sets `modal.visible = true` and signals `→ CONTEXT_MODAL` to the Input routing layer **in the same synchronous call**. These two operations are atomic — they cannot be split across frames.
2. From that frame onward, ALL input events route to the modal. The Input System's routing hierarchy (locked TD-SYSTEM-BOUNDARY: Modal > Panel > HUD > Gameplay) guarantees no leakage to lower layers.
3. **Same-frame click safety**: if the click that triggered the modal coincidentally overlaps a territory or other gameplay element, that click does NOT reach gameplay. The modal receives all events for the frame it appears.
4. The modal must visually cover the full screen area (or render at a CanvasLayer above all other UI) so that visual coverage and input capture agree. Click-through by pointer position alone must be impossible.

This rule and Input System rules C.2 + AC-ROUTE-07 are joint invariants between UI Shell and Input System.

**GUS-10 — Modal LIFO queuing (Tier 1.5 readiness).** Although MVP has only one modal type, the queuing protocol is specified here for forward compatibility:
1. If a second modal is requested while one is active, the new modal pushes onto a LIFO stack (max depth 2 in MVP).
2. When the active modal dismisses, the next stacked modal becomes visible — re-applying the same-frame contract from GUS-9.
3. A third simultaneous modal is a bug; log an error and discard the request.

**GUS-11 — Modal dismiss behavior.** A modal is dismissed by:
- Activating its **Confirm** button
- Activating its **Cancel** button
- Pressing the `cancel` action (Escape) — equivalent to Cancel

On dismiss, in order, all synchronous within the same frame:
1. The dismiss handler (Confirm or Cancel) executes.
2. `modal.visible = false`.
3. If the LIFO stack has a queued modal: the next modal becomes active (`CONTEXT_MODAL` remains).
4. If the stack is empty: signal `→ CONTEXT_GAMEPLAY` (or `→ CONTEXT_PANEL` if Tier 1.5 Panel was open beneath).

**GUS-12 — HUD remains visible behind modals.** When a modal is active, the HUD is NOT hidden. The modal renders above the HUD on a higher CanvasLayer. The HUD's territory counts and Gold values remain readable through/around the modal.

This is not incidental — it is the core mechanism of the Player Fantasy ("you realize you'd misread the count"). The player must be able to verify the HUD state while the concession modal is open.

**GUS-13 — Concession confirmation modal — copy and flow.**

| Element | Content |
|--------|---------|
| Header | "Yield the campaign?" |
| Body | "Your empire stands at [N] of [W] territories. To yield is to end the campaign for both commanders." |
| Confirm button | "Yield" |
| Cancel button | "Continue commanding" |

Body text resolves dynamically: `[N]` = local faction's current territory count; `[W]` = `win_threshold_count` from Win Condition Tracker. The wording is in the Carved Empire register — measured, period-flavored, not flippant. The verb "yield" pairs with the Cancel verb "commanding" to form a coherent verb-noun frame; "concede" was rejected as too modern-PvP for the most pillar-loaded interaction in the MVP.

Flow:
1. Player activates Concede button on HUD → UI Shell creates the modal, signals `→ CONTEXT_MODAL`.
2. **Confirm**: modal dismisses; UI Shell calls `GameSession.concede(local_player_faction_id)`; Game Session processes (C.5.3) → `victory_achieved(other_faction_id)` → HUD hides.
3. **Cancel** or `cancel` action: modal dismisses; `→ CONTEXT_GAMEPLAY`; HUD's Concede button returns to ready state; match continues.
4. `GameSession.concede()` is **never** called without a confirmed modal. This invariant is locked by Game Session C.5.3 ("A confirmation modal in UI Shell precedes the `concede()` call").

#### Context Ownership Rules

**GUS-14 — UI Shell is the sole owner of UI context state.** The Input routing layer is a passive responder. UI Shell signals `CONTEXT_GAMEPLAY` / `CONTEXT_PANEL` / `CONTEXT_MODAL`; Input applies routing rules. No other system may emit context signals.

| Transition | Triggered by | Frame timing |
|----|----|----|
| `→ CONTEXT_MODAL` | Modal subsystem on `modal.visible = true` | Same frame as visibility |
| `→ CONTEXT_PANEL` *(Tier 1.5)* | Panel subsystem on panel open | Same frame as panel open |
| `→ CONTEXT_GAMEPLAY` | Modal LIFO empty AND no panel open | Same frame as last dismiss |

**GUS-15 — UI Shell's responsibility boundary.**

UI Shell IS responsible for:
- Rendering the HUD's four data elements
- Modal lifecycle: creation, display, LIFO queue, dismiss
- Signalling context transitions
- Calling `GameSession.concede(faction_id)` after confirmed concession
- Hiding the HUD on `victory_achieved` and `match_cancelled`

UI Shell IS NOT responsible for:
- Input routing enforcement (Input System owns this)
- Win condition evaluation (Win Condition Tracker #16)
- Match state transitions (Game Session #1)
- The Victory Screen itself (#33 is a sibling system; UI Shell hands off by hiding)
- Calling `reset_session()` after a match (owned by Victory Screen #33)

**GUS-16 — Notification Queue (Tier 1.5 placeholder).** When designed at Tier 1.5: notifications must NOT block input; render in a designated screen region; auto-dismiss after a duration; FIFO queue (unlike modals which are LIFO); no UI Shell state transition on appearance.

**GUS-17 — Panel (Tier 1.5 placeholder).** When designed at Tier 1.5: partially occludes view; dismissible by `cancel` or a Panel-owned "Back" affordance; opens triggers `→ CONTEXT_PANEL`; a modal opened over a Panel does not dismiss the Panel — Panel remains beneath.

### States and Transitions

UI Shell has a single top-level state machine. Subsystems do NOT have independent state machines.

| State | HUD visible | Modal visible | Panel visible | Active context | When entered |
|------|---|---|---|---|---|
| `INACTIVE` | No | No | No | `CONTEXT_GAMEPLAY` | Initial state; on `match_cancelled` |
| `PLAYING_HUD_ACTIVE` | Yes | No | No | `CONTEXT_GAMEPLAY` | On `match_started(faction_ids)` |
| `MODAL_ACTIVE` | Yes | Yes | No | `CONTEXT_MODAL` | On modal open from `PLAYING_HUD_ACTIVE` |
| `VICTORY` | No | No | No | `CONTEXT_GAMEPLAY` | On `victory_achieved` (HUD hides same frame) |
| `PANEL_ACTIVE` *(T1.5)* | Yes | No | Yes | `CONTEXT_PANEL` | On panel open from `PLAYING_HUD_ACTIVE` |
| `PANEL_MODAL_ACTIVE` *(T1.5)* | Yes | Yes | Yes | `CONTEXT_MODAL` | On modal open from `PANEL_ACTIVE` |

**Transition table:**

| From | Trigger | Condition | To | Side effects |
|---|---|---|---|---|
| `INACTIVE` | `match_started(faction_ids)` | Always | `PLAYING_HUD_ACTIVE` | Subscribe signals; seed Gold + faction colors; show HUD; `→ CONTEXT_GAMEPLAY` |
| `PLAYING_HUD_ACTIVE` | Concede button activated | Match state = PLAYING | `MODAL_ACTIVE` | Show concession modal; `→ CONTEXT_MODAL` (same frame) |
| `PLAYING_HUD_ACTIVE` | `victory_achieved(winner_faction_id)` | Always | `VICTORY` | Hide HUD same frame; unsubscribe all signals; `→ CONTEXT_GAMEPLAY` |
| `PLAYING_HUD_ACTIVE` | `match_cancelled(reason)` | Always | `INACTIVE` | Hide HUD; unsubscribe signals; `→ CONTEXT_GAMEPLAY` |
| `MODAL_ACTIVE` | Confirm activated | Concession modal | `VICTORY` (eventually) | Dismiss modal; call `concede(local_faction_id)`; Session emits `victory_achieved`; HUD hides same frame |
| `MODAL_ACTIVE` | Cancel / `cancel` action | LIFO stack empty | `PLAYING_HUD_ACTIVE` | Dismiss modal; `→ CONTEXT_GAMEPLAY` |
| `MODAL_ACTIVE` | Cancel / `cancel` action | LIFO has queued modal | `MODAL_ACTIVE` | Dismiss current modal; show queued; `CONTEXT_MODAL` remains |
| `MODAL_ACTIVE` | `victory_achieved` arrives during open modal | Always | `VICTORY` | Force-dismiss modal; hide HUD same frame |
| `VICTORY` | Game Session returns to `PRE_MATCH` | Triggered by Victory Screen calling `reset_session()` | `INACTIVE` | All UI Shell display state cleared |

**Prohibited transitions:**
- `INACTIVE` → opening a modal or panel (no match active)
- `VICTORY` → opening a modal (match over; no confirmations apply)
- `MODAL_ACTIVE` → opening a second modal that bypasses the LIFO stack
- `PLAYING_HUD_ACTIVE` → `INACTIVE` directly without `match_cancelled` (must pass through `VICTORY`)

### Interactions with Other Systems

| System | Data into UI Shell | Data out of UI Shell | Owner | Hard/Soft |
|---|---|---|---|---|
| **Game Session Lifecycle (#1)** | `match_started(faction_ids)`, `match_ended(winner_faction_id, elapsed_time)`, `match_cancelled(reason)`, `gold_changed(faction_id, new_amount)`, `player_connected/disconnected(faction_id)`. Query: `get_gold_reserve(local_faction_id)` once at `match_started`; `is_match_active()` to gate Concede button. | Calls: `concede(local_faction_id)` after confirmed modal. NEVER calls `reset_session()` — that is owned by Victory Screen (#33). | Session owns entry points; UI Shell consumes signals. | **Hard** |
| **Input System (#6)** | Named action events (`select` on Concede button bounds; `confirm` / `cancel` while modal open). | Active context signal: `CONTEXT_GAMEPLAY` / `CONTEXT_PANEL` / `CONTEXT_MODAL`. UI Shell sets context; Input enforces routing. | UI Shell owns context; Input owns routing enforcement. | **Hard** — same-frame contract (GUS-9) is a joint invariant. |
| **Territory State (#8)** | `ownership_changed(territory_id, old_owner, new_owner)` → updates territory counters (delta protocol GUS-4). | None. | Territory State emits; UI Shell observes. | **Hard** (MVP) |
| **Win Condition Tracker (#16)** | `victory_achieved(winner_faction_id)` → `VICTORY` state; HUD hides same frame. | None. | Win Condition Tracker emits; UI Shell observes. | **Hard** |
| **Faction Data (#2)** | `get_faction_color(faction_id)` → faction color indicators. Read once at `match_started`; no ongoing subscription. | None. | Faction Data owns colors. | **Hard** |
| **Victory Screen (#33)** | None directly — Victory Screen observes `match_ended` independently. | None directly — UI Shell hands off by hiding the HUD. Victory Screen owns the "Play Again" affordance and the `reset_session()` call. | Sibling, not child. | **Soft (MVP)** — Victory Screen is Tier 1.5 scoped per systems index; UI Shell must hide cleanly even if Victory Screen is not yet implemented. |

**Design gaps flagged for resolution outside this GDD:**
- **DG-1 — Input System `end_turn` action stale**: Input System GDD lists `end_turn` as a HUD action from the hot-seat era. Real-time revision removed turns. The `end_turn` action row in Input System should be removed in its next revision. UI Shell's HUD does not bind `end_turn`.
- **DG-2 — `match_cancelled` recovery flow**: When `match_cancelled` fires (disconnect timeout), UI Shell hides cleanly but does not own the "match cancelled" explanation screen. This is a gap between UI Shell and a future lobby/menu system. Flag for Multiplayer Networking (#26) GDD.
- **DG-3 — Disconnect indicator deferral**: `player_disconnected` is subscribed but produces no MVP visual. The non-disconnected player sees opponent's units stop moving but receives no explicit signal that the opponent has dropped. Tier 1.5 Notification Queue addresses this.

## Formulas

UI Shell is intentionally formula-light — most behavior is event-driven and discrete. The formulas below cover viewport-responsive sizing only; layout positioning and visual styling belong to the Art Bible and asset specs, not this GDD.

### F-GUS-1 — Concede button minimum touch target size

```
CONCEDE_BUTTON_PX = clamp(round(min(VIEWPORT_WIDTH, VIEWPORT_HEIGHT) × CONCEDE_BUTTON_FRACTION), 44, 80)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `VIEWPORT_WIDTH` | Active viewport width in pixels | (runtime) | — |
| `VIEWPORT_HEIGHT` | Active viewport height in pixels | (runtime) | — |
| `CONCEDE_BUTTON_FRACTION` | Fraction of shorter viewport dimension | 0.06 | 0.05–0.08 |

**Floor (44 px)**: WCAG 2.5.5 minimum touch target. Required for web accessibility and future mobile.
**Ceiling (80 px)**: prevents visual dominance on ultrawide displays — the Concede button is a deliberate, infrequent action, not a primary affordance.

Example calculations:
- 1920×1080: shorter = 1080 → `clamp(round(1080 × 0.06), 44, 80)` = `clamp(65, 44, 80)` = **65 px**
- 1366×768 (laptop): shorter = 768 → `clamp(round(768 × 0.06), 44, 80)` = `clamp(46, 44, 80)` = **46 px**
- 800×600 (minimum web): shorter = 600 → `clamp(round(600 × 0.06), 44, 80)` = `clamp(36, 44, 80)` = **44 px** (floor enforced)
- 3840×2160 (4K): shorter = 2160 → `clamp(round(2160 × 0.06), 44, 80)` = `clamp(130, 44, 80)` = **80 px** (ceiling enforced)

### F-GUS-2 — Modal dialog width

```
MODAL_WIDTH_PX = clamp(round(VIEWPORT_WIDTH × MODAL_WIDTH_FRACTION), 320, 600)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `VIEWPORT_WIDTH` | Active viewport width in pixels | (runtime) | — |
| `MODAL_WIDTH_FRACTION` | Fraction of viewport width | 0.40 | 0.30–0.55 |

**Floor (320 px)**: minimum width to fit the body text "Your empire stands at [N] of [W] territories. Concession ends the match for both players." in two lines at the standard body font size.
**Ceiling (600 px)**: prevents over-wide dialogs on ultrawide displays — the dialog should feel like a card on the table, not a wall of text.

Modal dialog height is content-driven (header + body + button row); no formula required. The dialog is centered horizontally; vertically anchored to viewport center.

Example calculations:
- 1920×1080: `clamp(round(1920 × 0.40), 320, 600)` = `clamp(768, 320, 600)` = **600 px** (ceiling enforced)
- 1366×768: `clamp(round(1366 × 0.40), 320, 600)` = `clamp(546, 320, 600)` = **546 px**
- 800×600: `clamp(round(800 × 0.40), 320, 600)` = `clamp(320, 320, 600)` = **320 px** (floor enforced)

### F-GUS-3 — Modal scrim opacity

```
SCRIM_ALPHA = MODAL_SCRIM_BASE_ALPHA
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `MODAL_SCRIM_BASE_ALPHA` | Opacity of the dim layer behind a modal | 0.55 | 0.30–0.75 |

The scrim is a black (or art-bible-defined dim color) full-screen overlay between the HUD/world and the modal. It darkens the underlying view enough to focus attention on the modal but leaves the HUD legible (per GUS-12 — the player must be able to verify territory counts behind the scrim). No viewport scaling — opacity is a tonal decision, not a sizing decision.

> **Note**: Final scrim color and gradient (if any) are owned by the Art Bible. This formula specifies only the alpha value used at runtime.

### Non-formulas — explicitly out of scope for this section

- HUD anchor positions (corner placement) → discrete layout, owned by HUD scene file + asset spec
- LIFO stack max depth (`MAX_MODAL_STACK = 2` in MVP) → constant tuning knob, see Section H (Tuning Knobs)
- Territory counter delta logic (GUS-4) → algorithmic procedure, not a formula
- Modal content text → declarative copy (GUS-13), not computed
- Same-frame race timing → architectural contract (GUS-9), enforced by code structure not arithmetic

## Edge Cases

Each entry states the trigger condition, the exact resolution, and any logging or signal behavior.

**E-GUS-1 — Modal opens on the same frame a globe click lands.** The modal consumes the click. Territory selection does NOT fire. Resolution is the joint contract with Input System (rules GUS-9 + Input System AC-ROUTE-07). Verified in code by ensuring `modal.visible = true` and `→ CONTEXT_MODAL` are assigned before pointer event dispatch completes within the frame.

**E-GUS-2 — `victory_achieved` arrives while a modal is open.** The modal is force-dismissed without firing its handler. HUD hides on the same frame. UI Shell transitions `MODAL_ACTIVE → VICTORY` directly (per state table). The dismiss is silent — no signal is emitted to indicate the modal was abandoned mid-flow. Log: `"Modal force-dismissed by victory_achieved during MODAL_ACTIVE"`.

**E-GUS-3 — `match_cancelled` arrives while a modal is open.** Same resolution as E-GUS-2 but transitions to `INACTIVE` instead of `VICTORY`. Modal force-dismissed; HUD hides; signal subscriptions torn down. Log: `"Modal force-dismissed by match_cancelled during MODAL_ACTIVE; reason: [reason]"`.

**E-GUS-4 — Concede button activated while another modal is already open.** Cannot occur in MVP — there is only one modal type, and the Input System guarantees the Concede button receives no `select` events while `CONTEXT_MODAL` is active. If it somehow fires (a routing bug), defensive code: ignore the second activation and log: `"Concede button activated during CONTEXT_MODAL — ignoring"`.

**E-GUS-5 — Confirm button activated multiple times in same frame.** Only the first activation fires `GameSession.concede()`. The handler must mark the modal as "dismissing" on first activation and reject subsequent activations within the same modal instance. This prevents double-concession submission if a click registers as multiple events. Log on second activation: `"Confirm activated on already-dismissing modal — ignored"`.

**E-GUS-6 — `ownership_changed` fires before `match_started`.** Discard. UI Shell is in `INACTIVE`; HUD is not subscribed. If the signal somehow arrives via stale connection (e.g., a previous match's signal handler not torn down), discard and log: `"ownership_changed received in INACTIVE state — discarded (subscription leak?)"`. This is the canary for E-GUS-16 (subscription leak).

**E-GUS-7 — `ownership_changed` fires after `victory_achieved` but before `INACTIVE`.** Discard at the HUD subscription tear-down boundary. The HUD must unsubscribe `ownership_changed` synchronously inside the `victory_achieved` handler, before the next frame. Any `ownership_changed` that arrives between `victory_achieved` and the tear-down completing in the same frame is processed as a no-op (HUD already hidden; counter mutation has no visible effect). Log only if a counter mutation is attempted on a hidden HUD: `"Counter update on hidden HUD — signal handler tear-down race"`.

**E-GUS-8 — `gold_changed` fires for the opponent's faction.** Discarded by the local-faction filter in GUS-3. Not logged — this is expected behavior, not an error. If logging is added for telemetry, it is at DEBUG level only.

**E-GUS-9 — `gold_changed` fires before `match_started` for any faction.** Same as E-GUS-6: discard. If signal arrives in `INACTIVE`, log: `"gold_changed received in INACTIVE state — discarded"`.

**E-GUS-10 — Two `ownership_changed` events fire on the same frame.** Both apply. Counters update with both deltas. The HUD displays the final post-both-deltas count. No batching, no deduplication. The delta protocol (GUS-4) is commutative: order does not affect final counts.

**E-GUS-11 — Computed territory count goes negative.** Clamp to 0 and log: `"Territory counter for faction [id] went negative ([N]) — clamped to 0; signal ordering bug"`. This indicates Territory State emitted `ownership_changed` with an `old_owner` that did not actually own the territory at the time the HUD subscribed. The display continues with 0, not the negative value.

**E-GUS-12 — `match_started` fires twice without intervening `match_cancelled` or `match_ended`.** Defensive: tear down all existing subscriptions (as if a hide event had occurred), then proceed with the new `match_started` initialization. Log: `"match_started received in [non-INACTIVE] state — tearing down stale state and re-initializing"`. This defends against Game Session bugs where the lifecycle skips a state.

**E-GUS-13 — Modal scrim clicked.** Treated as **Cancel** — same as pressing the Cancel button or `cancel` action. The modal dismisses. This is consistent with web modal conventions and reduces friction for the common case where a player wants to back out without explicit Cancel button targeting. The Confirm button area still requires a deliberate click; only out-of-modal-bounds clicks count as Cancel.

Scrim-click-as-Cancel is a Pillar 4 (Decisive Inputs) safe-default: a non-deliberate input can only route the player away from an irreversible action, never toward one. Confirm always requires deliberate targeting.

**E-GUS-14 — Window resize during active modal.** Modal recomputes width via F-GUS-2 on viewport size change; re-centers. HUD recomputes Concede button size via F-GUS-1 on viewport size change. No state transition. Log only if resize triggers a layout exception: `"UI Shell layout exception on resize: [error]"`.

**E-GUS-15 — Browser tab loses focus while modal is open.** The browser pauses input event delivery. UI Shell takes no special action — the modal remains visible, `CONTEXT_MODAL` remains active, and game time may be paused independently by Game Session. When focus returns, input resumes; modal continues normal flow. The `cancel` action on focus return does NOT fire automatically. (Behavior of Game Session on focus loss is owned by that GDD; UI Shell does not introduce its own pause.)

**E-GUS-16 — Subscription leak across matches.** After `victory_achieved` or `match_cancelled`, all HUD signal subscriptions must be torn down before the next match's `match_started`. If a subscription persists, the next match's HUD will receive double-counted events from two handlers. Defensive check at `match_started`: assert all signal connections from previous matches are disconnected; if any remain, disconnect them and log: `"Subscription leak detected at match_started — [signal_name] had [N] connections"`. This is also AC-tested.

**E-GUS-17 — `victory_achieved` arrives in `INACTIVE`.** Discard. Log: `"victory_achieved received in INACTIVE state — discarded (Win Condition Tracker connected before match_started?)"`. Mirrors Game Session's E-33 — UI Shell defends against the same signal misordering.

**E-GUS-18 — `victory_achieved` arrives twice.** First fires the `VICTORY` transition. Second arrives in `VICTORY` and is discarded. Log: `"victory_achieved received in VICTORY state — discarded (second signal?)"`. Mirrors Game Session's E-30.

**E-GUS-19 — Concede button bounds change due to viewport resize during a click.** The `select` event resolves against the bounds at the time the button was hit-tested (input frame). If the button moved during the same frame, the original click target stands. Subsequent clicks resolve against the new bounds. No mid-click bound migration.

## Dependencies

### Upstream — Systems UI Shell Depends On

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **#1 Game Session Lifecycle** | Consumes signals, calls entry points | Signals: `match_started(faction_ids)`, `match_ended(winner_faction_id, elapsed_time_seconds)`, `match_cancelled(reason)`, `gold_changed(faction_id, new_amount)`, `player_connected(faction_id)`, `player_disconnected(faction_id)`. Queries: `get_gold_reserve(faction_id)`, `is_match_active()`. Calls: `concede(faction_id)`. | **Hard** — HUD cannot display without Session signals; concession path requires `concede()` entry point. |
| **#6 Input System** | Consumes named action events; sets active context | Action events: `select` (Concede button hit-test), `confirm` and `cancel` (modal dismiss). Context: UI Shell signals `CONTEXT_GAMEPLAY` / `CONTEXT_PANEL` / `CONTEXT_MODAL`; Input applies routing. | **Hard** — modal input capture only as strong as Input System's routing. Same-frame contract (GUS-9 / Input AC-ROUTE-07) is a joint invariant. |
| **#8 Territory State** | Consumes signal | `ownership_changed(territory_id, old_owner_faction_id, new_owner_faction_id)` → drives territory counter delta protocol (GUS-4). | **Hard** — territory count display is a core HUD data point. |
| **#16 Win Condition Tracker** | Consumes signal | `victory_achieved(winner_faction_id)` → triggers `VICTORY` state; HUD hides same frame. | **Hard** — HUD must not remain visible during Victory Screen; this is a correctness requirement. |
| **#2 Faction Data** | Reads at match start | `get_faction_color(faction_id)` → populates HUD faction color indicators. Read once at `match_started`; no ongoing subscription. | **Hard** — faction colors are a HUD requirement. |

### Downstream — Systems That Depend on UI Shell

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **#1 Game Session Lifecycle** | Receives `concede()` calls from UI Shell modal flow only | C.5.3 (locked): "A confirmation modal in UI Shell precedes the `concede()` call — Session does not present confirmation itself." | **Hard** — Session's design assumes UI Shell is the gatekeeper for irreversible actions. |
| **#6 Input System** | Receives context state from UI Shell | UI Shell is the sole owner of `CONTEXT_*` transitions. Input System has no other source for context. | **Hard** — Input cannot route correctly without UI Shell's context signals. |
| **#33 Victory Screen** | Sibling — takes over rendering when UI Shell hides on `victory_achieved` | Visual handoff only; no direct API. Victory Screen observes `match_ended` independently and owns the "Play Again" → `reset_session()` call. | **Soft (MVP)** — Victory Screen is Tier 1.5; UI Shell must hide cleanly even if Victory Screen is not yet implemented. |
| **#34 Globe Overview Minimap** | Reads camera state independently; not dependent on UI Shell directly | Minimap observes `Camera_Control.camera_state_changed` for show/hide. UI Shell does not gate the minimap. | **None** — sibling Presentation systems with no interface coupling. |

### Indirect / Cross-Cutting Concerns

- **Art Bible** — Owns final visual styling: HUD colors, Concede button typography, modal scrim color/gradient, faction color values. UI Shell consumes Faction Data's faction-color values but the *palette assignment* is established by Art Bible.
- **Audio System (future GDD)** — Modal open/close chimes, button-click feedback, victory cue. UI Shell will emit signals (e.g., `modal_opened`, `modal_dismissed`) that Audio subscribes to. No MVP audio dependency.
- **Localization (future)** — Modal copy (header, body, button labels) is a localization surface. MVP ships English-only; copy strings will move to a localization table when localization is scoped.

### Bidirectional-Dependency Audit

Per the project's design-doc rule "Dependencies must be bidirectional — if system A depends on B, B's doc must mention A," the following cross-references are required:

| This GDD says | Verify in target GDD |
|---|---|
| UI Shell consumes `match_started`, `gold_changed`, etc. from Game Session | ✅ `game-session-lifecycle.md` Interactions table lists UI Shell as a signal consumer |
| UI Shell calls `concede(faction_id)` | ✅ `game-session-lifecycle.md` C.5.3 names UI Shell as the sole caller |
| UI Shell signals `CONTEXT_MODAL` to Input System | ✅ `input-system.md` rule C.2 references UI Shell as the context owner |
| UI Shell consumes `ownership_changed` from Territory State | ✅ `territory-state-system.md` (#8) — verify Interactions table lists UI Shell |
| UI Shell consumes `victory_achieved` from Win Condition Tracker | ✅ `win-condition-tracker.md` (#16) — verify Interactions table lists UI Shell |
| UI Shell calls `Faction_Data.get_faction_color(faction_id)` | ✅ `faction-data.md` exposes color query API |
| Victory Screen takes over on UI Shell hide | ⚠ `victory-screen.md` (#33) not yet authored — verify on creation |

Items marked ⚠ are flagged for verification when the target GDDs are authored. None block MVP.

## Tuning Knobs

| ID | Knob | Default | Safe Range | Affects | Notes |
|---|---|---|---|---|---|
| **TK-1** | `CONCEDE_BUTTON_FRACTION` | 0.06 | 0.05 – 0.08 | Concede button size relative to shorter viewport dimension (F-GUS-1). | Below 0.05, button drops below the 44 px floor on small viewports → fails WCAG. Above 0.08, button visually competes with HUD data. |
| **TK-2** | `MODAL_WIDTH_FRACTION` | 0.40 | 0.30 – 0.55 | Modal dialog width relative to viewport width (F-GUS-2). | Below 0.30, body text wraps awkwardly even on large displays. Above 0.55, modal feels overwhelming and breaks the "card on the table" tone. |
| **TK-3** | `MODAL_SCRIM_BASE_ALPHA` | 0.55 | 0.30 – 0.75 | Opacity of the dim layer behind a modal (F-GUS-3). | Below 0.30, focus shift is too subtle; HUD competes with modal. Above 0.75, HUD becomes hard to read behind scrim — violates GUS-12 "verify count behind dialog" requirement. |
| **TK-4** | `MAX_MODAL_STACK` | 2 | 1 – 4 | LIFO queue depth for modals (GUS-10). | MVP only uses depth 1 in practice. Depth 2 is reserved headroom for Tier 1.5. Above 4 indicates a UI design problem — players cannot follow nested modal flows. |
| **TK-5** | `HUD_HIDE_FRAME_DELAY` | 0 | 0 – 8 | Frames between `victory_achieved` arrival and HUD `visible = false` assignment (GUS-2.4). | Default 0 enforces same-frame hide. Above 0 introduces a brief stale-data window. **If Victory Screen (#33) requires a HUD-still beat for emotional pacing (Pillar 3 — "Ownership Feels Real"), this knob is the negotiation point.** A 6–8 frame hold (~100–130 ms) is imperceptible as latency but lets the moment of victory register before the HUD recedes. |
| **TK-6** | `MODAL_FADE_DURATION_MS` | 0 | 0 – 250 | Optional fade-in/fade-out duration for the modal scrim. | MVP default is 0 (instant) for clarity. A short fade (≤120 ms) softens the modal entry but must NOT delay input capture — `→ CONTEXT_MODAL` still fires on frame 0 of the fade. |
| **TK-7** | `MODAL_CONFIRM_DEBOUNCE_MS` | 100 | 50 – 250 | Minimum interval between Confirm button activations on the same modal instance (E-GUS-5). | Below 50 ms, double-clicks may register as separate confirms. Above 250 ms, deliberate fast-clickers hit a perceptible delay. |

### Tuning Authority

| Knob | Owner | Modification Process |
|---|---|---|
| TK-1, TK-2, TK-3 | UX Designer | Update via playtest feedback; Art Director consult on TK-3 |
| TK-4 | Lead Programmer | Architectural decision; consult on Tier 1.5 modal expansion |
| TK-5 | Technical Director | Touch only if Victory Screen GDD requires it |
| TK-6 | Art Director | Aesthetic decision; UX Designer signs off on accessibility |
| TK-7 | UX Designer | Adjust based on observed double-confirm reports in QA |

### Excluded from Tuning

The following are NOT tuning knobs — they are architectural contracts:
- Same-frame `→ CONTEXT_MODAL` signal timing (GUS-9) — must be 0 frames; not adjustable
- Signal subscription tear-down on hide (GUS-3) — must be synchronous; not adjustable
- LIFO ordering for modals (GUS-10) — fixed; queue order is a design rule not a knob
- Concession requires modal (GUS-13) — invariant; locked by Game Session C.5.3
- Modal copy strings (GUS-13) — declarative content, owned by Localization (future) not tuning

## Visual/Audio Requirements

This section specifies what UI Shell needs from Art Direction and Sound Design. It does NOT prescribe final visuals or audio — those are owned by the Art Bible, asset specs, and Sound Design GDDs respectively.

### Visual Requirements

**V-GUS-1 — HUD typographic hierarchy.**
- Territory counts (e.g., "3/7"): largest readable element on HUD; legible at a glance from typical play distance
- Win threshold (the "/7"): visually distinguishable from current count (lighter weight or muted color) so the player parses "current" first
- Gold reserve: secondary weight; positioned distinctly from territory count
- Faction labels (if any text accompanies color): tertiary weight or icon-only

**V-GUS-2 — Faction color application.**
- Each player's territory count is color-keyed by `Faction_Data.get_faction_color(faction_id)`
- Colors must pass the contrast tests defined in the Art Bible's Color System section (semantic-color-with-shape-or-icon-backup for colorblind safety)
- The local player's color must be visually distinguishable from the opponent's at a glance — never two reds, never two blues

**V-GUS-3 — Concede button visual treatment.**
- Visually subordinate to HUD data — it is an action affordance, not the primary information
- Carved Empire register: must read as a physical instrument, not a digital flat-style button. The exact artifact treatment (brass plaque, inked parchment label, etched control panel, etc.) is owned by Art Director — see **OQ-GUS-11**
- Hover and pressed states required for desktop; press state required for touch
- The label "Yield" is rendered in the body face from the Art Bible, NOT a decorative display face — readability over flourish

**V-GUS-4 — Modal visual treatment.**
- The modal renders as a "card on the table": elevated, bordered, with a clear edge against the scrim
- Carved Empire register: parchment-toned background acceptable; etched-brass border acceptable; not glossy / not glassmorphic
- Header text: heavier weight than body
- Body text: standard reading weight; left-aligned in English; word-wrapping inside the F-GUS-2 width
- Confirm button: visually distinguished from Cancel (e.g., different color treatment) — must not be so similar that a misclick is plausible
- Cancel button: defaults to the lighter / less emphatic visual treatment

**V-GUS-5 — Modal scrim.**
- Full-viewport overlay covering HUD and globe view
- Color: black or art-bible-defined dim color (TBD — Art Bible decision)
- Opacity: TK-3 default 0.55 (see F-GUS-3)
- No gradient unless Art Bible specifies one

**V-GUS-6 — Victory Screen handoff visual.**
- HUD's `visible = false` is instant (no fade) by default (TK-5)
- Victory Screen owns its own entry animation; UI Shell is responsible only for hiding cleanly, not for any transition flourish
- No HUD fade-out competes with Victory Screen fade-in — clean cut is intentional

### Audio Requirements

**A-GUS-1 — Modal open cue.**
- Played once at the same frame `modal.visible = true` is assigned
- Carved Empire register: a measured, weighty sound — wax seal pressing, parchment unfurling, signet-ring tap. NOT a digital UI "ding"
- Duration: ≤200 ms — must not delay player attention to the dialog
- Mix: foreground; ducks ambient/world audio briefly

**A-GUS-2 — Modal dismiss cue (Confirm path — concession).**
- Played on Confirm activation, before `concede()` call
- Carved Empire register: measured, period-flavored — quill dipping, ink stamp, paper folding. The audio mirrors the gravity of the action being confirmed
- Distinct from Modal Cancel cue (A-GUS-3) — players should be able to identify which choice was made by audio alone
- **Tonal intent**: the player authors their own concession. The audio metaphor (signet, stamp, seal) reinforces that this is a deliberate act of authorship, not a passive defeat — the same physical gravity used elsewhere for territorial claiming. Audio Director must preserve this tonal intent — do not substitute a generic "loss" or "failure" cue.

**A-GUS-3 — Modal dismiss cue (Cancel path).**
- Played on Cancel activation or `cancel` action
- Lighter than A-GUS-2: a soft retraction sound — paper sliding, brass snapping closed
- Duration: ≤150 ms

**A-GUS-4 — Concede button activation feedback.**
- Subtle tactile click on button press, before the modal opens
- Quieter than A-GUS-1 — this is the precursor, not the moment

**A-GUS-5 — HUD update audio.**
- **MVP: NONE.** The HUD updates territory counts on every `ownership_changed`. A per-event sound would create audio spam during sweep play. HUD audio cues are deliberately omitted.
- Tier 1.5+: consider an optional discrete chime on win-threshold-approaching counts (e.g., when the player reaches `win_threshold_count - 1`). Defer.

### Cross-References to Art Bible & Audio Director

| Concern | Owner | Status |
|---|---|---|
| Modal scrim color and gradient | Art Bible | Pending — UI Shell consumes Art Bible's decision (OQ-GUS-1) |
| **Concede button artifact treatment** | Art Director / Art Bible | **Pending — see OQ-GUS-11** |
| Faction color values (the actual hex codes) | Art Bible Color System | Already established |
| HUD typography (font selection, weights) | Art Bible | UI Shell defers to Art Bible's body face / display face decisions |
| Audio cue palette (modal open / dismiss / confirm) | Audio Director (future GDD) | Specifications above are requirements; final selection deferred |
| Carved Empire physicality language | Art Bible Visual Identity Statement | Already established; UI Shell aligns with it |

## UI Requirements

This section specifies the UI surfaces, layout requirements, and accessibility/platform requirements UI Shell must satisfy.

### Required UI Surfaces (MVP)

| Surface | Location | Persistence | Owner |
|---|---|---|---|
| **HUD** | Top-of-screen or corner overlay (exact placement owned by asset spec) | Visible during `PLAYING_HUD_ACTIVE` and `MODAL_ACTIVE` | UI Shell |
| **Concede Button** | Inside HUD, in a corner away from primary game-view interactions | Visible while HUD is visible; enabled when no modal active (GUS-7) | UI Shell |
| **Concession Confirmation Modal** | Centered horizontally and vertically, with full-viewport scrim | Active during `MODAL_ACTIVE` only | UI Shell |

### Required UI Surfaces (Tier 1.5)

| Surface | Owner |
|---|---|
| Notification Queue area | UI Shell |
| Panel container | UI Shell |
| Panel "Back" button | Panel subsystem (within UI Shell) |

### Layout Requirements

**UI-GUS-1 — HUD does not occlude the globe interaction surface.** The HUD's bounding rectangle must leave the central globe view fully clickable. Specifically: the HUD occupies edge real estate (top, corner) and does NOT extend into the central viewport area where territory selection and unit-order clicks must succeed.

**UI-GUS-2 — Modal centers in the viewport regardless of HUD position.** The modal does not respect HUD bounds — it overlays the full viewport (the scrim covers HUD; the modal card centers regardless). Players' eyes go to the modal; HUD remains visible behind the scrim per GUS-12.

**UI-GUS-3 — Concede button position must be reachable but not accident-prone.** The button cannot share an edge zone with frequently-used territory targets. It must be at least 200 px (default) from the cursor's hot zone during typical play. Asset spec sets the exact corner.

**UI-GUS-4 — Both factions' territory counters must be visible simultaneously.** The HUD shows local AND opponent counts side-by-side or stacked. Hiding one to show the other is forbidden — Pillar 1 requires "at a glance" comprehension of both standings.

### Web Platform Compliance

**UI-GUS-5 — All UI elements work without hover.** Touch and mobile inputs do not produce hover events. All UI affordances must be discoverable and usable without hover. Tooltip-only information is forbidden in MVP. Hover states may exist as polish but no information may be hover-only.

**UI-GUS-6 — Touch targets meet 44×44 px minimum.** Concede button: enforced by F-GUS-1's 44 px floor. Modal Confirm and Cancel buttons: minimum 44×44 px each, with at least 8 px gap between them to prevent fat-finger misclicks.

**UI-GUS-7 — Compatibility renderer constraints respected.**
- No compute shaders for UI effects
- HUD and modals must render within the 200/500/1000 draw call budgets (mobile/web/desktop)
- Reasonable expectation: HUD (~10 draw calls), Modal when active (+~5 draw calls including scrim). Total UI Shell budget: ≤ 25 draw calls

**UI-GUS-8 — iframe focus fallback.** If the web build is embedded in an iframe (e.g., itch.io), the player may need to click into the iframe before keyboard input is delivered. UI Shell's MVP does not depend on keyboard input for any action — the Concede button is mouse/touch only (GUS-7) and modal Confirm/Cancel are mouse/touch first (Escape works once focus is granted). This is consistent with Input System E-23 / AC-WEB-06.

### Accessibility Requirements

**UI-GUS-9 — Color-blind safety on faction indicators.** Per V-GUS-2 and Art Bible Color System: faction indicators must include a non-color cue (shape, icon, or text label) so colorblind players can distinguish their counter from the opponent's. Colorblind-only color pairs (red/green) cannot be the sole differentiator.

**UI-GUS-10 — Text contrast ratio.** HUD text and modal text must meet WCAG AA contrast (4.5:1 for body, 3:1 for large text) against their backgrounds. The modal scrim's contribution to the underlying contrast must be considered when the HUD is visible behind it.

**UI-GUS-11 — Modal must be dismissible without a mouse.** The `cancel` action (Escape) dismisses the modal as Cancel (GUS-11). This is required so keyboard-only users can back out of a confirmation.

**UI-GUS-12 — No flashing.** HUD updates and modal entry must not include flashing > 3 Hz (WCAG 2.3.1 — seizure prevention). Bloom pulses or color flashes on counter updates are forbidden in MVP. (Globe Overview Minimap GOM-16 has its own bloom rule scoped to ownership change at ~250 ms which complies.)

**UI-GUS-13 — Screen reader compatibility (deferred).** MVP does not implement screen reader support. Tier 1.5+ scope. Flag: the HUD's information density (territory count, Gold, win threshold, faction colors) creates a non-trivial screen reader specification problem; scope it explicitly when accessibility expansion is sequenced.

### Localization Readiness

**UI-GUS-14 — No baked-in text in art assets.** "Concede" button label, modal header, body, and button labels must all be string-table-fetched (even if the string table is English-only in MVP). No text rendered as image. This unblocks future localization with no UI Shell rework.

**UI-GUS-15 — Modal text width tolerance.** F-GUS-2's 320 px floor is set against English copy. Localized strings (German, Russian) may exceed English length by 30-50%. The modal layout must wrap gracefully or — if a localized string demands more space — the height grows; modal width is fixed by F-GUS-2.

## Acceptance Criteria

Each criterion is testable pass/fail. **BLOCKING** = must pass for MVP. **ADVISORY** = ship-blocker only at QA Lead's discretion.

### HUD Lifecycle

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-HUD-01** | On `match_started(faction_ids)` from `INACTIVE`, HUD becomes visible within the same frame, with both faction colors populated and the local Gold counter seeded from `get_gold_reserve()`. | GdUnit4 unit test | BLOCKING |
| **AC-HUD-02** | On `victory_achieved(winner_faction_id)`, HUD hides on the same frame the signal is received. Verified by frame-stepping: at frame N the signal fires; at the end of frame N, HUD `visible == false`. | GdUnit4 unit test | BLOCKING |
| **AC-HUD-03** | On `match_cancelled(reason)`, HUD hides; UI Shell returns to `INACTIVE`. | GdUnit4 unit test | BLOCKING |
| **AC-HUD-04** | All signal subscriptions established at `match_started` are torn down at `victory_achieved` / `match_cancelled`. After hide, `Territory_State.ownership_changed.get_connections()` returns no UI Shell connections. | GdUnit4 unit test | BLOCKING |
| **AC-HUD-05** | HUD remains visible when a modal is active. With concession modal open, HUD `visible == true` and HUD child nodes are renderable behind the scrim. | GdUnit4 unit test | BLOCKING |

### Counters & Display

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-CTR-01** | On `ownership_changed(t, NEUTRAL, faction_A)`, faction A's territory counter increments by 1; faction B's counter unchanged; neutral does not affect any counter. | GdUnit4 unit test | BLOCKING |
| **AC-CTR-02** | On `ownership_changed(t, faction_A, faction_B)`, faction A decrements and faction B increments — both deltas applied from a single signal. | GdUnit4 unit test | BLOCKING |
| **AC-CTR-03** | Two `ownership_changed` events on the same frame both apply (E-GUS-10). Final count reflects sum of deltas. | GdUnit4 unit test | BLOCKING |
| **AC-CTR-04** | If a counter would go negative, it clamps to 0 and a warning is logged (E-GUS-11). Display continues with 0. | GdUnit4 unit test | BLOCKING |
| **AC-GOLD-01** | On `gold_changed(local_faction_id, new_amount)`, local Gold display updates to `new_amount`. | GdUnit4 unit test | BLOCKING |
| **AC-GOLD-02** | On `gold_changed(opponent_faction_id, new_amount)`, the local Gold display is **unchanged**; no UI element exposes opponent Gold. (E-GUS-8) | GdUnit4 unit test | BLOCKING |
| **AC-GOLD-03** | Inspecting all rendered HUD nodes during PLAYING reveals exactly one Gold display element. No second Gold-bearing node exists. | GdUnit4 unit test or manual inspection | BLOCKING |

### Concede Flow

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-CON-01** | Activating the Concede button while in `PLAYING_HUD_ACTIVE` opens the concession modal and signals `→ CONTEXT_MODAL` on the same frame. | GdUnit4 unit test | BLOCKING |
| **AC-CON-02** | Activating Confirm on the concession modal calls `GameSession.concede(local_faction_id)` exactly once. Verified by counting calls into a mock `GameSession`. | GdUnit4 unit test | BLOCKING |
| **AC-CON-03** | Activating Cancel on the concession modal does NOT call `GameSession.concede()`. Match continues in `PLAYING`. | GdUnit4 unit test | BLOCKING |
| **AC-CON-04** | Pressing the `cancel` action while concession modal is open dismisses it as Cancel — no `concede()` call. | GdUnit4 unit test | BLOCKING |
| **AC-CON-05** | Clicking the modal scrim (outside the modal card) dismisses the modal as Cancel (E-GUS-13). | GdUnit4 integration test | BLOCKING |
| **AC-CON-06** | Multiple Confirm activations within a single modal instance result in exactly one `concede()` call (E-GUS-5 debounce). | GdUnit4 unit test | BLOCKING |
| **AC-CON-07** | Concede button is disabled (does not respond to `select`) while a modal is active. | GdUnit4 unit test | BLOCKING |

### Modal & Context

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MOD-01** | At the same frame `modal.visible = true` is assigned, `→ CONTEXT_MODAL` is signalled. The two operations are observable in the same frame, not split. | GdUnit4 unit test | BLOCKING |
| **AC-MOD-02** | A globe click on the same frame the concession modal opens does NOT result in territory selection. The modal receives the click. (Joint test with Input System AC-ROUTE-07.) | GdUnit4 integration test | BLOCKING — joint with Input System |
| **AC-MOD-03** | On modal dismiss with empty LIFO stack, `→ CONTEXT_GAMEPLAY` is signalled on the same frame. | GdUnit4 unit test | BLOCKING |
| **AC-MOD-04** | Modal renders on a CanvasLayer above the HUD. Z-order test verifies modal is in front. | GdUnit4 integration test | BLOCKING |

### Edge Cases

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-EDGE-01** | `victory_achieved` while modal is open force-dismisses the modal, hides the HUD, and transitions to `VICTORY` on the same frame. (E-GUS-2) | GdUnit4 unit test | BLOCKING |
| **AC-EDGE-02** | `match_cancelled` while modal is open force-dismisses the modal and transitions to `INACTIVE`. (E-GUS-3) | GdUnit4 unit test | BLOCKING |
| **AC-EDGE-03** | Signals received while in `INACTIVE` (`ownership_changed`, `gold_changed`, `victory_achieved`) are discarded with appropriate log messages and do NOT mutate any HUD state. (E-GUS-6, E-GUS-9, E-GUS-17) | GdUnit4 unit test | BLOCKING |
| **AC-EDGE-04** | Second `victory_achieved` fires harmlessly while in `VICTORY` — no second hide, no error. (E-GUS-18) | GdUnit4 unit test | BLOCKING |
| **AC-EDGE-05** | Subscription leak detection at `match_started` — if any prior connection persists, it's disconnected and logged. (E-GUS-16) | GdUnit4 unit test | BLOCKING |

### Formula Compliance

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-FORM-01** | At viewport 1920×1080, Concede button computes to 65 px (F-GUS-1 default 0.06). | GdUnit4 unit test | BLOCKING |
| **AC-FORM-02** | At viewport 800×600, Concede button clamps to floor 44 px. | GdUnit4 unit test | BLOCKING |
| **AC-FORM-03** | At viewport 1366×768, modal width computes to 546 px (F-GUS-2 default 0.40). | GdUnit4 unit test | BLOCKING |
| **AC-FORM-04** | Modal scrim alpha equals `MODAL_SCRIM_BASE_ALPHA` value (default 0.55). | GdUnit4 unit test | BLOCKING |

### Platform & Accessibility

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-PLAT-01** | All UI Shell affordances (Concede button, modal Confirm, modal Cancel) function with mouse-only input — no keyboard required for any path. (UI-GUS-8) | Manual QA on Web build | BLOCKING |
| **AC-PLAT-02** | All UI Shell affordances function with keyboard-only input where applicable: Escape dismisses modal as Cancel. (UI-GUS-11) | Manual QA on Web build | BLOCKING |
| **AC-PLAT-03** | UI Shell renders within 25 draw calls when modal is active (HUD ~10 + modal ~5–15). Profiled in Compatibility renderer on Web build. (UI-GUS-7) | Performance test | BLOCKING |
| **AC-A11Y-01** | Faction indicators include a non-color cue (shape/icon/label) such that the indicators are distinguishable in deuteranopia and protanopia simulations. (UI-GUS-9) | Manual QA with colorblind sim | BLOCKING |
| **AC-A11Y-02** | HUD text and modal text meet 4.5:1 contrast ratio (body) / 3:1 (large text) per WCAG AA. (UI-GUS-10) | Contrast checker | BLOCKING |
| **AC-A11Y-03** | No element flashes faster than 3 Hz. (UI-GUS-12) | Manual QA | BLOCKING |
| **AC-LOC-01** | All player-facing strings in HUD and modal are fetched from a string table; no hard-coded literals in scene files. (UI-GUS-14) | Code review | ADVISORY |

### Player Fantasy Verification

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-FAN-01** | When the concession modal is open, the HUD's territory counts and Gold value are readable behind the scrim — the player can verify their standing before confirming. (GUS-12, Player Fantasy anchor) | Manual QA / playtest | BLOCKING |
| **AC-FAN-02** | The concession modal copy reads in the Carved Empire register — measured, period-flavored, not flippant. (GUS-13) | Creative Director sign-off | ADVISORY |

## Open Questions

Each entry classifies the question, names the owner who must resolve it, and notes when resolution is needed.

### BLOCKING for Implementation

**OQ-GUS-1 — Modal scrim color and gradient.**
- Owner: Art Bible / Art Director
- Needed by: First UI Shell asset spec
- Question: Is the scrim solid black at TK-3 alpha, or an art-bible-defined dim color (e.g., near-black with warm tint to match Carved Empire palette)? Is there a vignette gradient?
- Impact: Blocks final scrim implementation. Default fallback for prototyping: solid black at 0.55 alpha.

**OQ-GUS-2 — HUD anchor position and layout.**
- Owner: UX Designer + Art Bible
- Needed by: First UI Shell scene file
- Question: Is the HUD anchored top-left, top-center, or top-right? Are both faction territory counters in the same anchor zone (side-by-side) or split (left for local, right for opponent)? Where exactly does the Gold display sit?
- Impact: Blocks the HUD scene file's anchor definitions. Asset spec must resolve before implementation.

**OQ-GUS-11 — Concede button artifact treatment.**
- Owner: Art Director (Art Bible expansion)
- Needed by: First UI Shell asset spec
- Question: V-GUS-3 names the Concede button as a "physical instrument" but does not specify the artifact form. Is it a brass plaque mounted in the HUD chrome? An inked parchment label? An etched control on a wooden panel? The exact treatment determines the visual weight of the only HUD action and is the most pillar-loaded element on screen during PLAYING.
- Impact: Blocks final Concede button visual implementation. Pillar 5 (Carved Empire) lives or dies on the artifact metaphor — a generic web-UI button collapses the entire HUD's "instruments arrayed before a commander" framing around its one interactive element.

### INFORMATIONAL — Defer Until Tier 1.5

**OQ-GUS-3 — Notification Queue scope and design.**
- Owner: Game Designer + UX Designer
- Needed by: Tier 1.5 GDD expansion
- Question: What events trigger notifications? (Capital conquest, territory loss, opponent disconnect, win-threshold-1 warning?) What is the visual treatment? How long do they linger? What is the FIFO depth limit?
- Impact: GUS-16 placeholder cannot be implemented until this is answered. Not MVP.

**OQ-GUS-4 — Panel scope and design.**
- Owner: Game Designer + UX Designer
- Needed by: Tier 1.5 GDD expansion (when first Panel-using feature is scoped, e.g., Recruitment UI)
- Question: What Panel-using systems exist? What is the Panel chrome (header, close button, "Back" button placement)? Does Panel close on out-of-Panel click or only on the explicit Back affordance?
- Impact: GUS-17 placeholder cannot be implemented until this is answered. Not MVP.

**OQ-GUS-5 — Screen reader compatibility strategy.**
- Owner: Accessibility Specialist (when role is filled) + UX Designer
- Needed by: Tier 1.5+ accessibility expansion
- Question: How are HUD territory counts, Gold, and modal text exposed to screen readers? Does Godot 4.5/4.6's AccessKit integration cover the Compatibility renderer, or is custom narration required? What is the announcement timing for `ownership_changed` updates (immediate vs. polled)?
- Impact: Not MVP. Flagged as a non-trivial scope problem in UI-GUS-13.

**OQ-GUS-6 — Localization string table format.**
- Owner: Localization Lead (when role is filled) + Lead Programmer
- Needed by: When second locale is added (post-MVP)
- Question: Godot's built-in `tr()` + `.po` files vs. custom string table? Where do strings live in the project tree? How are dynamic substitutions ([N] / [W] in modal body) handled?
- Impact: UI-GUS-14 mandates string-table fetch in MVP — but the table format can be locked when actual localization begins.

### CROSS-SYSTEM — Resolve Outside This GDD

**OQ-GUS-7 — Victory Screen ownership: sibling or child of UI Shell?**
- Owner: Creative Director + Game Designer (when Victory Screen GDD is authored)
- Needed by: Victory Screen GDD #33 authoring
- Question: Is Victory Screen a sibling Presentation system (UI Shell's recommendation, GUS-15) or a child subsystem of UI Shell? This determines who owns the "Play Again" affordance and the `reset_session()` call.
- UI Shell's recommendation: Sibling. UI Shell's responsibility ends at hiding the HUD on `victory_achieved`.
- Impact: Affects Victory Screen GDD's interactions table and ownership of `reset_session()`.

**OQ-GUS-8 — `match_cancelled` recovery flow.**
- Owner: Game Designer (Multiplayer Networking GDD #26 author)
- Needed by: Multiplayer Networking GDD authoring
- Question: When `match_cancelled` fires (disconnect timeout), the player needs to return to a pre-match flow. Who shows the "match cancelled" explanation? Does UI Shell display anything, or does a sibling lobby/menu system take over?
- UI Shell's current behavior: returns to `INACTIVE`, hides cleanly, takes no further action.
- Impact: Cross-system gap. Not MVP-blocking if a placeholder error display exists, but is required before launch.

**OQ-GUS-9 — Disconnect indicator strategy.**
- Owner: Game Designer + UX Designer
- Needed by: Tier 1.5 Notification Queue design (linked to OQ-GUS-3)
- Question: When `player_disconnected(opponent_faction_id)` fires, what does the local player see? A banner? A timer ("opponent reconnecting: N seconds")? A pause overlay?
- UI Shell's current behavior: subscribes but renders nothing in MVP. Player infers from opponent unit immobility.
- Impact: Strongly recommended for Tier 1.5 — current MVP is functional but cold.

**OQ-GUS-10 — Input System `end_turn` action stale entry.**
- Owner: Input System GDD author (#6, already complete — needs revision)
- Needed by: Next Input System revision
- Question: Input System GDD lists `end_turn` as a HUD action from the hot-seat era. Real-time revision (2026-05-02) removed turns. Is the `end_turn` row still in Input System GDD? If so, it should be removed.
- Impact: Documentation drift between Input System and UI Shell. Not implementation-blocking — UI Shell does not bind `end_turn` regardless. (Flagged as DG-1 in Section C.)
