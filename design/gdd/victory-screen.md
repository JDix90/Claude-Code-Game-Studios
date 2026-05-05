# Victory Screen

> **Status**: Complete — CD-GDD-ALIGN REVISED 2026-05-03
> **Author**: User + Agents
> **Last Updated**: 2026-05-03
> **Implements Pillar**: 3 (Ownership Feels Real, primary), 5 (Carved Empire), 4 (Decisive Inputs)

## Overview

The Victory Screen is the moment Empire Globe stops being a game and becomes a verdict. When the final territory falls or the last capital is conquered, the world goes still — the ambient battle sounds cut, the HUD recedes, and the screen that takes over has one job: to make the outcome land. The Victory Screen owns the most pillar-3 loaded second of the entire experience. Done right, it gives weight to ten minutes of decisions the player has just made, whether they won or lost.

The Victory Screen presents one of two distinct sequences — branching on the `reason` carried by `victory_achieved`. **Capital conquest** is the thunderclap: fast, unambiguous, final, the visual register of a citadel falling. **Territory threshold** is the cumulative achievement: the empire's reach has crossed the line, the slow tide of conquest has resolved. The local player's framing — *you won* vs. *you lost* — runs on top of both branches but does not duplicate the logic; one screen, two banners, two voices.

Mechanically, Victory Screen is a sibling of UI Shell, not a child. UI Shell hides its HUD on the same frame `victory_achieved` fires; Victory Screen takes over visual ownership. Victory Screen subscribes to Game Session's `match_ended(winner_faction_id, elapsed_time_seconds)` (which arrives one frame later with the cleaner payload), reads the `reason` from the preceding `victory_achieved`, and presents the appropriate sequence. It owns the **"Play Again"** affordance and the call to `Game_Session.reset_session()` — UI Shell delegates this responsibility per UI Shell's GUS-15 boundary rule. In MVP, "Play Again" is the only player input the Victory Screen accepts; "Quit" is deferred until a lobby/menu destination exists (cross-system gap with Multiplayer Networking #26).

The Victory Screen does **not** evaluate win conditions — that is Win Condition Tracker's job. It does not transition the match state — that is Game Session's job. It does not show ongoing match state (territory counts, Gold, etc.) — those belong to the HUD which is by then hidden. Its sole responsibility is the moment of conclusion: receive the verdict, present it with the gravity it deserves, and route the player back to a fresh match when they're ready.

## Player Fantasy

**The Verdict Is Read Aloud.**

The match has been adjudicated. Someone older than the player is now reading the result from a record already written.

The second the player remembers: ambient battle audio cuts to silence. The HUD vanishes. The globe remains — stilled, the way a chessboard looks after the king has fallen and no one has moved yet. A single line of period-flavored text resolves into a parchment overlay: *"The campaign is decided."* The player's eye goes first to the globe (territory frozen in its final shape), then to the line of text, then to the outcome marker. Three beats. The screen does not hurry them.

Neither player is congratulated. Neither is consoled. Both are *informed*. The winner feels the weight of what they have taken. The loser feels the weight of what has been taken. The asymmetry is in the territory itself, visible on the globe behind the text — the screen does not need to add to it.

The voice does not change register between victory and defeat — it changes content. The closing clause is the same in both branches and both outcomes: *"The campaign is decided."* Past-tense for capital_conquest (*"[Capital] has fallen. The campaign is decided."*); past-perfect for territory_threshold (*"The empire has reached the dominion threshold. The campaign is decided."*) — the verb tense itself encodes the slower, accumulated nature of one win versus the thunderclap of the other.

*Pillars: 3 (Ownership Feels Real, primary) · 5 (Carved Empire) · 4 (Decisive Inputs)*

*Anti-fantasy*: NOT celebration (no fanfare, no "great job, commander!"). NOT punishment (no "DEFEATED" stamp). NOT bureaucratic detachment (the voice must feel like *someone* is reading this, not a database returning a row). NOT closure — a small unresolved hum should remain, the hook into the next match.

## Detailed Design

### Core Rules

#### Activation & Lifecycle

**VS-1 — Activation trigger.** Victory Screen activates on the same frame `victory_achieved(winner_faction_id, reason)` is received from Win Condition Tracker (#16). It does NOT wait for `match_ended`. Activating on `victory_achieved` is required so that Victory Screen and HUD-hide (UI Shell GUS-2.4) coordinate within the same frame — there is no gap where neither is visible. `match_ended` arrives one frame later (Game Session C.5.2) and supplies `elapsed_time_seconds`.

**VS-2 — Signal subscription lifecycle.** Victory Screen subscribes at scene `_ready()` and holds for the scene's lifetime (no per-match subscribe/unsubscribe):
- `victory_achieved(winner_faction_id, reason)` from Win Condition Tracker (#16)
- `match_ended(winner_faction_id, elapsed_time_seconds)` from Game Session (#1)
- `match_started(faction_ids)` from Game Session (#1) — used as the "new match started" signal that returns `RESETTING → INACTIVE`

Duplicate signals (e.g., a second `victory_achieved`) are filtered by the state machine (must be `INACTIVE` to begin a new sequence; per VS-13).

**VS-3 — Branch selection from `reason`.** On `victory_achieved`, the `reason` field selects the presentation branch:

| `reason` | Branch | Character |
|---|---|---|
| `"capital_conquest"` | CONQUEST | Single-beat thunderclap; all body text resolves at once |
| `"territory_threshold"` | THRESHOLD | Two-beat reckoning; body text staggered by ~300 ms |

Any other value is a contract violation: log error, fall back to THRESHOLD branch (the less abrupt of the two), continue. The branch selection is cached as `_win_reason: String` and is never recomputed.

**VS-4 — Win/Loss framing — symmetric body, asymmetric variable substitution.**

The local player's win/loss state is computed once on `victory_achieved`:

```
_player_won = (winner_faction_id == _local_faction_id)
```

`_local_faction_id` is read once at match start from Game Session (see DG-VS-1). **Critical creative invariant**: the body copy is *identical* for win and lost outcomes. Only the variable substitution (`[Winner.name]` vs `[Loser.name]`) and the header (`Victory` vs `Defeat`) differ. The historian does not editorialize. The player's *position* in the sentence — whether their faction is `[Winner.name]` or `[Loser.name]` — is the emotional register. Breaking this symmetry breaks the Player Fantasy.

The `loser_faction_id` is derived by Faction-Data set-difference: in MVP 2-player matches, the loser is the participating faction that is not the winner. See DG-VS-2 for cleaner alternative.

#### Sequence & Timing

**VS-5 — Canonical timing sequence (both branches).** All times are from frame N where `victory_achieved` is received. Frame counts assume 60 fps; millisecond targets are authoritative under variable framerate.

| Beat | Time | Event |
|---|---|---|
| Frame N | 0 ms | `victory_achieved` received. Input disabled (VS-7); audio hard-cuts to silence (per Win Condition A-WCT-2 — owned by audio bus, not Victory Screen). State: `INACTIVE → RESOLVING`. |
| Frame N+9 | ~150 ms | HUD fade complete (per UI Shell TK-5; default 0 = same-frame, but UX recommendation is to allow ~150 ms HUD fade — see DG-VS-3). Globe-only beat begins. |
| Frame N+30 | ~500 ms | Parchment overlay begins resolving over ~400 ms. State: `RESOLVING → PRESENTING`. |
| Frame N+54 | ~900 ms | Body text reveals. **CONQUEST**: all at once. **THRESHOLD**: beat 1 now; beat 2 at frame N+72 (~1.2 s). |
| Frame N+90 | ~1.5 s | Closing line *"The campaign is decided."* appears. CTA button visible but **muted** (~60% opacity, disabled, not focusable). |
| Frame N+120 | ~2.0 s | CTA button becomes interactive. State: `PRESENTING → AWAITING_REPLAY`. `grab_focus()` called for keyboard accessibility. |

**VS-6 — Skippable text reveal.** A click or keypress between frames N+9 and N+90 accelerates the parchment + text + closing line to fully resolved (skip animation). The button still gates at N+120 — text reveal is skippable; the deliberation pause before "Play Again" becomes interactive is NOT.

**VS-7 — Pre-N+120 silence is NOT skippable in MVP.** Frames N to N+9 (the audio-cut + HUD-fade window) cannot be bypassed. This protects the gravity-of-the-moment beat. After the 50th match a player may resent it; that's a Tier 1.5 question for skip-on-input.

#### Same-Frame Coordination with UI Shell

**VS-8 — Same-frame contract with UI Shell.** UI Shell hides HUD on the same frame `victory_achieved` is received (UI Shell GUS-2.4). Victory Screen enters `RESOLVING` on that same frame but shows NO UI elements during `RESOLVING` — only the globe is visible. This means brief HUD/Victory Screen co-presence is impossible (HUD is gone before Victory Screen has anything to render). UI Shell's TK-5 (`HUD_HIDE_FRAME_DELAY`, 0–8) is the negotiation point if a HUD-still beat is wanted; default 0 keeps the cut clean. **Recommendation: keep TK-5 = 0 in MVP.**

#### Input Capture

**VS-9 — Input behavior per state.**

| State | Input behavior |
|---|---|
| `INACTIVE` | Victory Screen consumes nothing; gameplay input flows normally |
| `RESOLVING` | Globe is visible but non-interactive (Game Session `MATCH_OVER` already suppresses gameplay actions; see DG-VS-4). Click/keypress accelerates text reveal (VS-6). |
| `PRESENTING` | Same as `RESOLVING`. CTA button visible but disabled — no `select` events reach it. |
| `AWAITING_REPLAY` | CTA button is interactive. All other input ignored. Globe still non-interactive. **Escape (cancel action) is captured and consumed** — it does NOT route to gameplay or browser back-navigation. |
| `RESETTING` | All input suppressed including CTA (button is disabled/hidden during `reset_session()` await). |

#### "Play Again" Flow

**VS-10 — "Play Again" CTA flow.** When the player activates the CTA button in `AWAITING_REPLAY`:

1. State transitions: `AWAITING_REPLAY → RESETTING` synchronously.
2. CTA button label changes to "Marshalling forces..." with disabled state.
3. Victory Screen calls `Game_Session.reset_session()` directly.
4. Victory Screen does NOT block on the call — it is fire-and-await-signal.
5. Victory Screen waits for `match_started(faction_ids)` from Game Session indicating a new match has begun. On receipt: state `RESETTING → INACTIVE`; Victory Screen hides all UI; `_local_faction_id` is re-cached from Game Session.
6. Timeout: if `match_started` does not arrive within `TK-VS-RESET-TIMEOUT` (default 10 s), CTA label changes to error state ("The field is not ready. Try again.") and button re-enables for retry.

**VS-11 — No "Play Again" confirmation modal in MVP.** The match has already ended; `reset_session()` is not destructive in the Pillar 4 sense (no in-progress action is being aborted). A confirmation modal would be bureaucratic friction directly opposed to the Player Fantasy's "small unresolved hum, hook into the next match." Single-tap, no confirmation.

> Contrast with UI Shell GUS-13 (concession requires a modal): concession DURING play is irreversibly destructive of an in-progress match; "Play Again" AFTER play is a fresh start. Different contexts, different friction levels — both Pillar 4-aligned.

#### Carved Empire Register

**VS-12 — Copy invariants.** The following are creative invariants enforced by this GDD; full copy bank lives in Section H (Visual/Audio Requirements):

1. Past tense for all verbs ("took," "secured," "fell," "decided")
2. No exclamation points; no celebratory language; no punitive language
3. Closing line is invariant across all four variants: *"The campaign is decided."*
4. Faction names always rendered as `Faction_Data.get_faction_name(faction_id)` — never as "Player 1" / "Player 2" / faction_id strings
5. Body copy is byte-identical for win/loss within each branch — only header (`Victory` / `Defeat`) and variable substitution differ
6. Header relies on the *word*, not color, for win/loss differentiation (accessibility — colorblind safety)

#### Camera Framing of Decisive Evidence

**VS-14 — Camera frames the verdict's evidence between frames N and N+30.**

The body-copy symmetry between win and loss (VS-4) requires that the player can *see* the asymmetric evidence on the dimmed globe — otherwise the symmetric body text reads as abstract for whichever player is at a less informative camera angle. To make the historian's voice land for both players equally, the camera must frame the decisive evidence before the parchment fades in:

| Branch | Camera framing target |
|---|---|
| **CONQUEST** (capital_conquest) | Camera centers on the fallen capital. The territory whose `capital_conquered` event triggered the win is centered in the visible globe area (above the parchment's bottom edge). |
| **THRESHOLD** (territory_threshold) | Camera pulls to a wide overview showing the full territorial split between both factions. Neither player's holdings dominate the frame; the proportional split IS the evidence. |

**Implementation owner**: Camera Control (#20) on receiving `victory_achieved`. This is cross-system work — Victory Screen does not move the camera directly. See **DG-VS-5** for the cross-system task.

**Timing**: Camera transition completes by frame N+30 (when parchment begins fade-in). If the camera is already in `CC_GLOBE` and well-framed, the transition may be instantaneous; if camera is in `CC_TERRITORY` zoomed elsewhere, the transition takes the full N to N+30 window (~500 ms).

**Why this matters**: Without VS-14, a CONQUEST loss with the camera off the fallen capital reduces the player to reading abstract text — they cannot point at the screen and say "there, that's where I lost." With VS-14, the body copy `[Winner.name] took the field at [Capital.name]` is paired with a visible capital. The historian's voice is anchored to seen evidence. **Pillar 3 (Ownership Feels Real) requires this rule** — without it, the symmetric copy is a documentational principle the player cannot verify with their eyes.

#### Edge Cases (Signal & State)

**VS-13 — Signal duplicate / out-of-state handling.**

| Edge case | Resolution |
|---|---|
| `victory_achieved` received while in `RESOLVING / PRESENTING / AWAITING_REPLAY / RESETTING` | Discard. Log: `"Duplicate victory_achieved received in [state] — ignored"`. |
| `match_ended` arrives before `victory_achieved` | Cache `elapsed_time_seconds`; wait for `victory_achieved` to begin sequence. (Should not occur per Game Session ordering, but defensive.) |
| `match_ended.winner_faction_id` differs from `victory_achieved.winner_faction_id` | Trust `victory_achieved` (Win Condition Tracker is authoritative). Log discrepancy as error. |
| `match_ended` never arrives | Present without elapsed time. Attribution line omitted. |
| `reset_session()` call fails or hangs > timeout | Error state on CTA button (VS-10 step 6). |
| `reason` outside `{"capital_conquest", "territory_threshold"}` | Log error; fall back to THRESHOLD branch. |

### States and Transitions

| State | Description | Visible elements | Active context (Input System) |
|---|---|---|---|
| `INACTIVE` | Idle; no UI shown | None | `CONTEXT_GAMEPLAY` (UI Shell may own this; Victory Screen does not signal context) |
| `RESOLVING` | Silence + globe-only beat (frames N to N+30) | Globe only | `CONTEXT_GAMEPLAY` (gameplay input already suppressed by `MATCH_OVER`) |
| `PRESENTING` | Parchment + text revealed (frames N+30 to N+120) | Globe (dimmed) + parchment + copy + muted CTA | `CONTEXT_GAMEPLAY` (CTA disabled) |
| `AWAITING_REPLAY` | CTA active; player can replay | Globe (dimmed) + parchment + copy + active CTA | Victory Screen captures input on its CTA bounds |
| `RESETTING` | `reset_session()` in flight | Parchment with "Marshalling forces..." CTA label | All input suppressed |

**Transition table:**

| From | Trigger | Condition | To | Side effects |
|---|---|---|---|---|
| `INACTIVE` | `victory_achieved` received | Always | `RESOLVING` | Cache `_win_reason`; compute `_player_won`; cache `_loser_faction_id` |
| `RESOLVING` | Frame N+30 (timer elapsed) | Always | `PRESENTING` | Begin parchment fade; begin text reveal at N+54 |
| `RESOLVING` / `PRESENTING` | Click or keypress | Frame ≥ N+9 | (state unchanged) | Skip text-reveal animation to fully resolved |
| `PRESENTING` | Frame N+120 (timer elapsed) | Always | `AWAITING_REPLAY` | Activate CTA; `grab_focus()` |
| `AWAITING_REPLAY` | CTA activated | Always | `RESETTING` | Disable CTA; change label to "Marshalling forces..."; call `Game_Session.reset_session()` |
| `RESETTING` | `match_started(faction_ids)` received | Always | `INACTIVE` | Hide all UI; re-cache `_local_faction_id` |
| `RESETTING` | `TK-VS-RESET-TIMEOUT` elapses | No `match_started` arrived | `AWAITING_REPLAY` | CTA label = "The field is not ready. Try again."; CTA re-enabled |
| Any non-`INACTIVE` | `victory_achieved` received | Duplicate | (state unchanged) | Logged + discarded |

**Prohibited transitions:**
- `INACTIVE → AWAITING_REPLAY` directly (must pass through `RESOLVING` / `PRESENTING`)
- `RESETTING → INACTIVE` without `match_started` (only valid signal-driven exit)
- Re-entering `RESOLVING` from any state other than `INACTIVE` (per VS-13 dedup)

### Interactions with Other Systems

| System | Direction | Interface | Owner | Hard / Soft |
|---|---|---|---|---|
| **#16 Win Condition Tracker** | IN | `victory_achieved(winner_faction_id, reason)` — primary activation trigger; `reason` drives branch selection | Win Condition Tracker emits | **Hard** |
| **#1 Game Session Lifecycle** | IN | `match_ended(winner_faction_id, elapsed_time_seconds)` — supplies elapsed time for attribution copy | Game Session emits | **Hard** |
| **#1 Game Session Lifecycle** | IN | `match_started(faction_ids)` — signals new match begun; returns Victory Screen `RESETTING → INACTIVE` | Game Session emits | **Hard** |
| **#1 Game Session Lifecycle** | OUT | `reset_session()` direct call on CTA activation | Victory Screen calls | **Hard** — UI Shell GUS-15 explicitly delegates this to Victory Screen |
| **#1 Game Session Lifecycle** | IN | Local-player faction ID source — see DG-VS-1 | TBD | **Hard** but contract not yet locked |
| **#21 UI Shell** | NONE (sibling) | No direct calls. Coordination via UI Shell TK-5 only. | Sibling Presentation systems | **Soft** — both observe `victory_achieved` independently |
| **#2 Faction Data** | OUT | `get_faction_name(faction_id) → String` (winner + loser names); `get_faction_color(faction_id)` only for header word color (defer to Art Bible); optional `get_faction_sigil(faction_id)` if parchment design uses heraldic emblems | Faction Data exposes queries | **Hard** for names; soft for sigils |
| **#18 Globe View Rendering** | NONE (visual coexistence) | Globe remains visible behind parchment (dimmed ~50% brightness). Globe View reacts to `victory_achieved` independently per V-WCT-5 (capital_conquest globe reaction). | No coupling — both observe globe state | **Soft** (visual dependency) |
| **#20 Camera Control** | NONE (cross-system risk flagged) | If camera is in CC_TERRITORY (zoomed-in) when `victory_achieved` fires, parchment appears over a terrain patch, not the globe overview. Pulling camera back to CC_GLOBE on `victory_achieved` is cross-system work. **Flag for Camera Control GDD revision.** | Camera Control owns camera state | **Soft** but risk-flagged (DG-VS-5) |
| **Audio Bus / #23 Audio Feedback (Tier 1.5)** | IN (passive) | Ambient battle audio cuts to silence on `victory_achieved` (per A-WCT-2). Owned by audio bus / Audio Feedback GDD when authored. Victory Screen assumes silence by frame N+1. | Audio Feedback owns | **Soft** — Victory Screen functions if audio scope is omitted from MVP |

### Design Gaps Flagged for Resolution

- **DG-VS-1 — Local player faction ID source.** Game Session (#1) does not currently expose `get_local_faction_id() → String` or include local-player identification in `match_started`. Victory Screen (and UI Shell) need this to determine win/loss framing. Recommend: extend `match_started` payload to include `local_faction_id`, OR add a query API on Game Session. *Owner: Game Session GDD revision.*
- **DG-VS-2 — Loser faction ID source.** `victory_achieved` delivers only `winner_faction_id`. In 2-player MVP, loser can be derived from Faction Data set-difference (winner XOR participating factions). Recommend: extend `victory_achieved` to include `loser_faction_id` for clean cross-system contract. *Owner: Win Condition Tracker GDD revision.*
- **DG-VS-3 — UI Shell HUD-fade timing.** UX recommends ~150 ms HUD fade. UI Shell TK-5 default is 0 (instant). If a 9-frame delay is wanted, UI Shell TK-5 must be raised to 9 OR Victory Screen's HUD-still beat begins later. Coordination needed. *Owner: UX Designer + UI programmer.*
- **DG-VS-4 — `MATCH_OVER` gameplay input suppression.** Victory Screen relies on Game Session's `MATCH_OVER` state already suppressing gameplay input by the time Victory Screen activates. Confirm in Game Session GDD; if not, Victory Screen must implement its own block. *Owner: Game Session GDD audit.*
- **DG-VS-5 — Camera framing on `victory_achieved` (expanded per CD-GDD-ALIGN concern 2).** Camera Control (#20) must observe `victory_achieved` and execute camera framing of the decisive evidence per VS-14, completing by frame N+30. Two sub-requirements:
  1. **CC_GLOBE pull-back**: if camera is in `CC_TERRITORY`, transition to `CC_GLOBE` (so the parchment appears over the globe, not a terrain patch).
  2. **Verdict framing**: within `CC_GLOBE`, frame the branch-appropriate evidence — fallen capital centered (CONQUEST) or wide territorial split (THRESHOLD).
  
  Both are cross-system work: Victory Screen does NOT move the camera. *Owner: Camera Control GDD revision — G-13 addendum candidate, parallel to G-11/G-12. UX HIGH risk; Pillar 3 evidence requirement per VS-14.*

## Formulas

Like UI Shell, Victory Screen is mostly event-driven; formulas cover viewport-responsive sizing and timing. Frame counts assume 60 fps target framerate; millisecond targets are authoritative under variable framerate.

### F-VS-1 — Parchment overlay width

```
PARCHMENT_WIDTH_PX = clamp(round(VIEWPORT_WIDTH × PARCHMENT_WIDTH_FRACTION), 480, 960)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `VIEWPORT_WIDTH` | Active viewport width in pixels | (runtime) | — |
| `PARCHMENT_WIDTH_FRACTION` | Fraction of viewport width | 0.60 | 0.55 – 0.65 |

**Floor (480 px)**: minimum width to fit the longest projected body string in two lines at the standard body font size. Below this, copy wraps awkwardly (THRESHOLD branch's two-beat structure especially) and the historian's voice loses its measured cadence.

**Ceiling (960 px)**: prevents the parchment from dominating ultrawide displays. The globe must remain the dominant visual artifact behind the parchment per Pillar 3 (Ownership Feels Real).

Examples:
- 1920×1080: `clamp(round(1920 × 0.60), 480, 960)` = `clamp(1152, 480, 960)` = **960 px** (ceiling)
- 1366×768: `clamp(round(1366 × 0.60), 480, 960)` = `clamp(820, 480, 960)` = **820 px**
- 800×600 (web min): `clamp(round(800 × 0.60), 480, 960)` = `clamp(480, 480, 960)` = **480 px** (floor)

### F-VS-2 — Parchment vertical anchor

```
PARCHMENT_TOP_PX = round(VIEWPORT_HEIGHT × PARCHMENT_TOP_FRACTION)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `VIEWPORT_HEIGHT` | Active viewport height in pixels | (runtime) | — |
| `PARCHMENT_TOP_FRACTION` | Top edge as fraction of viewport height | 0.18 | 0.10 – 0.30 |

The parchment sits in the upper-middle. Its top edge anchors at `PARCHMENT_TOP_PX` from the top of the viewport. The southern hemisphere of the globe (lower 35–45% of viewport) remains fully unobscured — this is the territorial evidence the player reads alongside the verdict.

Parchment height is content-driven (header + body + closing + attribution + CTA) — no formula. Total height must not exceed `VIEWPORT_HEIGHT - PARCHMENT_TOP_PX - VIEWPORT_HEIGHT × 0.20` (i.e., a minimum 20% bottom margin must be preserved for globe visibility).

### F-VS-3 — Globe dim factor while parchment is visible

```
GLOBE_DIM_FACTOR = GLOBE_DIM_BASE
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `GLOBE_DIM_BASE` | Multiplicative brightness applied to globe rendering during PRESENTING / AWAITING_REPLAY / RESETTING | 0.50 | 0.30 – 0.75 |

Below 0.30, the globe becomes too dark to read territory ownership at a glance — Pillar 3 evidence is lost.
Above 0.75, the globe competes with the parchment text for attention — the verdict feels secondary to the residual game state.

The dim is applied as a multiplicative overlay or post-process, NOT as a fade-out animation on the globe nodes themselves (which would be expensive). Implementation owned by Globe View Rendering (#18) or a CanvasLayer scrim.

> **Note**: this is distinct from UI Shell's modal scrim (`MODAL_SCRIM_BASE_ALPHA` = 0.55, F-GUS-3) — different system, different purpose. The parchment-globe relationship is "evidence behind verdict," not "modal blocking world."

### F-VS-4 — CTA button minimum size

```
CTA_BUTTON_HEIGHT_PX = clamp(round(min(VIEWPORT_WIDTH, VIEWPORT_HEIGHT) × CTA_BUTTON_FRACTION), 44, 64)
CTA_BUTTON_WIDTH_PX  = clamp(round(PARCHMENT_WIDTH_PX × CTA_WIDTH_FRACTION), 200, 400)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `CTA_BUTTON_FRACTION` | Height as fraction of shorter viewport dimension | 0.05 | 0.04 – 0.07 |
| `CTA_WIDTH_FRACTION` | Width as fraction of parchment width | 0.40 | 0.30 – 0.55 |

**Height floor (44 px)**: WCAG 2.5.5 touch target.
**Width floor (200 px)**: minimum width for the longest expected CTA label ("Begin a New Campaign") in standard body face without truncation.
**Height ceiling (64 px)** and **Width ceiling (400 px)**: prevent the button from dominating the parchment composition.

The button is centered inside the parchment, last in the reading flow (Header → Body → Closing → Attribution → CTA).

### F-VS-5 — Threshold-branch second-beat delay

```
THRESHOLD_BEAT2_DELAY_FRAMES = round(THRESHOLD_BEAT2_DELAY_MS / 16.66)
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `THRESHOLD_BEAT2_DELAY_MS` | Delay between body-text beat 1 and beat 2 (THRESHOLD branch only) | 300 ms | 200 – 600 ms |

In the THRESHOLD branch, beat 1 reveals at frame N+54 (~900 ms); beat 2 reveals `THRESHOLD_BEAT2_DELAY_FRAMES` later. At default 300 ms ≈ 18 frames @ 60 fps, beat 2 lands at frame N+72 (~1.2 s). The two-beat structure is the THRESHOLD branch's tonal differentiator — without it, threshold reads as a flat statement instead of a reckoning.

The CONQUEST branch has no second beat (single thunderclap reveal); this formula does not apply.

### Non-formulas — explicitly out of scope

- Specific copy strings (Header, Body, Closing, Attribution) → declarative content, owned by Section H Visual/Audio Requirements
- HUD-fade timing → owned by UI Shell TK-5
- Audio cut timing → owned by Audio Bus / Win Condition A-WCT-2
- `reset_session()` timeout (`TK-VS-RESET-TIMEOUT` = 10 s default) → constant tuning knob, see Section G
- Frame-by-frame beat schedule (N, N+9, N+30, N+54, N+90, N+120) → architectural sequence (VS-5), not a formula

## Edge Cases

**E-VS-1 — `victory_achieved` arrives in non-`INACTIVE` state.** Discard. Log: `"Duplicate victory_achieved received in [state] — ignored"`. State machine prevents double-presentation. Mirrors Win Condition Tracker WR-10 (single-emission contract).

**E-VS-2 — `match_ended` never arrives.** Victory Screen presents without elapsed time. Attribution line omits the "[ElapsedTime] elapsed." clause, or replaces with the literal string from a fallback table. No timeout — Victory Screen is functional without `match_ended`. Log on entering `AWAITING_REPLAY` without elapsed time: `"match_ended not received before AWAITING_REPLAY — attribution incomplete"`.

**E-VS-3 — `match_ended.winner_faction_id` differs from `victory_achieved.winner_faction_id`.** Trust `victory_achieved` (Win Condition Tracker is the authoritative source). Use `victory_achieved.winner_faction_id` for both branch logic and copy variable substitution. Log: `"match_ended winner_faction_id mismatch with victory_achieved — using victory_achieved value"`. The `match_ended.elapsed_time_seconds` is still used (it's an independent data field).

**E-VS-4 — `reason` is outside `{"capital_conquest", "territory_threshold"}`.** Fall back to THRESHOLD branch (the less abrupt of the two — a misrouted thunderclap is worse than a misrouted reckoning). Log error: `"victory_achieved reason '[value]' not recognized — falling back to territory_threshold branch"`.

**E-VS-5 — `winner_faction_id` is `NEUTRAL_FACTION_ID` or unknown.** Cannot occur per Win Condition Tracker contract (it never emits with neutral as winner; mirrors WCT E-31). Defensive: log error and present with `[Winner.name] = "the campaign"` placeholder copy ("The campaign was decided by neither standard"). Better than a crash; never expected to fire.

**E-VS-6 — CTA activated multiple times within same frame.** Only the first activation fires `reset_session()`. The handler marks the CTA as "dispatching" on first activation and rejects subsequent activations within the same Victory Screen instance. Log on second activation: `"CTA activated on already-dispatching button — ignored"`. Prevents double-`reset_session()` calls under fast-click conditions.

**E-VS-7 — `reset_session()` call hangs / `match_started` does not arrive within timeout.** After `TK-VS-RESET-TIMEOUT` (default 10 s), CTA label changes to error state ("The field is not ready. Try again."), CTA re-enables, state remains `RESETTING` semantically but accepts a second activation. Player may retry. If retry succeeds (`match_started` arrives), normal `RESETTING → INACTIVE` transition. If multiplayer is the cause (opponent disconnected after match end), the cross-system gap with #26 Multiplayer Networking is exposed — flag for that GDD.

**E-VS-8 — Window resize during `RESOLVING`.** No special action — globe is the only visible element and it's owned by Globe View Rendering. Victory Screen recomputes parchment dimensions from F-VS-1/F-VS-2 on the next frame using the new viewport size. The transition to `PRESENTING` proceeds with the resized parchment.

**E-VS-9 — Window resize during `PRESENTING` / `AWAITING_REPLAY`.** Parchment recomputes width/anchor (F-VS-1/F-VS-2) and re-centers. CTA button recomputes size (F-VS-4). Text reflows within the new parchment width. No state transition. If text reflow exceeds parchment height limit, the parchment height grows (content-driven height has no ceiling other than F-VS-2's 20% bottom margin requirement).

**E-VS-10 — Browser tab loses focus during `RESOLVING` / `PRESENTING`.** Browser pauses the timing timer naturally (`get_tree().process_frame` halts). When focus returns, sequence continues from where it was. The player does NOT see beats N+30, N+54, N+90 fire all at once on focus return — the timer is monotonic against in-game frame, not wall-clock. The skip-by-click rule (VS-6) still applies; the player can press a key to fast-forward to fully resolved.

**E-VS-11 — Browser tab loses focus during `AWAITING_REPLAY`.** No action. Victory Screen waits indefinitely. When focus returns, CTA is still active.

**E-VS-12 — Browser tab loses focus during `RESETTING`.** `reset_session()` runs in-engine, not browser-blocked. `match_started` will arrive when ready. On focus return, transition to `INACTIVE` proceeds. If timeout fires while focus is lost, error state is shown on focus return.

**E-VS-13 — Camera is in `CC_TERRITORY` (zoomed-in to a territory) when `victory_achieved` fires.** Without a camera pull-back, parchment will appear over a terrain patch instead of the globe overview — this defeats Pillar 3's "globe is the verdict's evidence" anchor. Cross-system fix required: Camera Control (#20) should observe `victory_achieved` and transition to `CC_GLOBE` on the same frame. Until that GDD revision lands, Victory Screen functions but visually weakens the moment. **Tracked as DG-VS-5 (HIGH risk).**

**E-VS-14 — Click or keypress between frames N and N+9.** Ignored. The pre-N+9 silence is not skippable (VS-7). Skip becomes available at frame N+9 (after HUD has finished fading).

**E-VS-15 — Click or keypress at exactly frame N+90.** Skip is in effect through N+90 (VS-6). The closing line resolves immediately with the rest of the text. CTA still gates at N+120 — skip cannot bring CTA forward.

**E-VS-16 — Escape (cancel action) pressed during `AWAITING_REPLAY`.** Captured and consumed by Victory Screen — no action. The `cancel` action does NOT trigger CTA, does NOT exit the screen, does NOT route to gameplay or browser back-navigation. There is no exit from Victory Screen other than CTA + `reset_session()`. (In Tier 1.5+ when "Quit" is added, Escape may dismiss to the lobby/menu via that affordance.)

**E-VS-17 — `match_started` arrives unexpectedly while in `AWAITING_REPLAY` or `PRESENTING`.** Cannot occur per Game Session state machine (PLAYING → MATCH_OVER → reset_session() → PRE_MATCH → CONNECTING → PLAYING; `match_started` is only emitted on the final transition). Defensive: if it does arrive, transition `→ INACTIVE` and hide UI immediately. Log: `"match_started received unexpectedly in [state] — Victory Screen returning to INACTIVE"`.

**E-VS-18 — Two consecutive `match_started` events with same faction IDs.** Treated as one. Victory Screen is already `INACTIVE`; the second `match_started` re-caches `_local_faction_id` (idempotent). Log only at DEBUG level.

**E-VS-19 — `_local_faction_id` was never cached when `victory_achieved` fires.** Defensive: if `_local_faction_id` is empty / null, query Game Session via `get_local_faction_id()` (DG-VS-1). If still unavailable, log error and fall back to `_player_won = false` (default to defeat framing — a neutral choice that doesn't falsely celebrate a player who may have lost). Log: `"local_faction_id unresolved at victory_achieved — defaulting framing to defeat"`.

**E-VS-20 — `reset_session()` succeeds but `match_started` payload omits local faction.** Should not occur per Game Session contract, but if `match_started` arrives without `_local_faction_id` resolvable, query via `get_local_faction_id()` again. If still null, the next match's HUD/Victory Screen flow is degraded; log error.

**E-VS-21 — Globe View not yet visible when `RESOLVING` enters (e.g., camera transition still in flight from CC_TRANSITIONING).** The globe's visibility is owned by Globe View / Camera Control. Victory Screen does not gate on globe being fully rendered. If the globe is mid-transition, the player sees the transition complete behind the parchment as it resolves. Acceptable — not visually ideal but not a correctness failure.

**E-VS-22 — Reduced motion preference is set in browser/OS.** Per UX-designer accessibility note: parchment cuts in (no fade), text reveals all at once, CTA appears fully active at frame N+120 (no opacity ramp). HUD-fade becomes 1-frame cut. THRESHOLD branch's two-beat structure is preserved via typographic separator (em-dash or extra line spacing) NOT animation. Implementation reads `OS.has_feature("reduced_motion")` or equivalent.

## Dependencies

### Upstream — Systems Victory Screen Depends On

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **#16 Win Condition Tracker** | Consumes signal | `victory_achieved(winner_faction_id: String, reason: String)` — primary activation trigger; `reason` drives branch logic (capital_conquest vs. territory_threshold). | **Hard** — Victory Screen cannot activate without this signal. |
| **#1 Game Session Lifecycle** | Consumes signals + calls entry point | Signals: `match_ended(winner_faction_id, elapsed_time_seconds)` (supplies elapsed time); `match_started(faction_ids)` (signals new match begun, returns RESETTING → INACTIVE). Entry point: `reset_session()` (called on CTA activation). Query: local-player faction ID source — see DG-VS-1. | **Hard** — match conclusion data + replay path depend on this. |
| **#2 Faction Data** | Reads queries | `get_faction_name(faction_id) → String` (winner + loser names for copy). Optional: `get_faction_color(faction_id)` (header color treatment, deferred to Art Bible); `get_faction_sigil(faction_id)` (heraldic emblem if parchment design uses it). | **Hard** for names; **Soft** for color/sigil. |
| **#18 Globe View Rendering** | Visual coexistence | Globe remains visible behind parchment (dimmed via F-VS-3). Globe View also reacts to `victory_achieved` independently per Win Condition V-WCT-5 (capital_conquest globe reaction). No direct calls. | **Soft** (visual dependency) |
| **#20 Camera Control** | Cross-system requirement (flagged) | Camera should pull back to `CC_GLOBE` on `victory_achieved` if currently in `CC_TERRITORY`. Without this, parchment appears over a terrain patch (E-VS-13 / DG-VS-5). | **Soft** but **HIGH** risk-flagged |
| **Audio Bus / #23 Audio Feedback (Tier 1.5)** | Passive observation | Ambient battle audio cuts to silence on `victory_achieved` per Win Condition A-WCT-2. Owned by audio bus / Audio Feedback GDD. Victory Screen assumes silence by frame N+1. | **Soft** — Victory Screen functions if audio scope is omitted from MVP |
| **Input System (#6)** | Consumes named action events | `select` action on CTA bounds (CTA activation); `cancel` action consumed during AWAITING_REPLAY (E-VS-16). Click/keypress events used for skip (VS-6). | **Hard** during `AWAITING_REPLAY` |

### Downstream — Systems That Depend on Victory Screen

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **#1 Game Session Lifecycle** | Receives `reset_session()` calls from Victory Screen exclusively | UI Shell GUS-15 explicitly delegates this entry point to Victory Screen — UI Shell does NOT call `reset_session()`. Without Victory Screen, no path exists for the player to start a new match in MVP. | **Hard** |
| **#21 UI Shell** | Sibling — Victory Screen takes over rendering when UI Shell hides on `victory_achieved` | Visual handoff only; no direct API. UI Shell GUS-15 explicitly notes Victory Screen as sibling and owner of `reset_session()`. | **Hard** (handoff is in UI Shell's contract) |

### Indirect / Cross-Cutting Concerns

- **Art Bible** — Owns final visual styling: parchment texture/color, header typography (Victory/Defeat word treatment), CTA button artifact treatment, globe-dim visual approach (overlay vs. shader). Victory Screen consumes Art Bible's parchment palette decision but the *palette assignment* is the Art Bible's.
- **Audio System (future)** — Historian voice-over (if scoped) for closing line "The campaign is decided" plus optional body recitation. Stinger SFX after silence. Not MVP-required; functional without.
- **Localization (future)** — All four copy variants (Header, Body × CONQUEST/THRESHOLD, Closing, Attribution, CTA labels) are localization surfaces. MVP English-only; structure in Section H is localization-ready (string-table-fetched per UI-VS-X).
- **Accessibility / WCAG** — Reduced motion handling (E-VS-22), screen reader order (header → body → closing → attribution → CTA), keyboard focus (`grab_focus()` at frame N+120).

### Bidirectional-Dependency Audit

| This GDD says | Verify in target GDD |
|---|---|
| Victory Screen subscribes to `victory_achieved` from Win Condition Tracker | ✅ `win-condition-tracker.md` references Victory Screen at line 339 + UI-WCT-9 lists "Victory Screen" presentation |
| Victory Screen subscribes to `match_ended` + `match_started` from Game Session | ⚠ `game-session-lifecycle.md` Interactions table lists UI Shell as consumer; Victory Screen needs to be added |
| Victory Screen calls `reset_session()` (UI Shell does NOT) | ⚠ `game-session-lifecycle.md` C.5.5 says "When UI Shell triggers `reset_session()`" — needs revision per UI Shell GUS-15 + this GDD; should say "When Victory Screen triggers `reset_session()` (UI Shell delegates)" |
| Victory Screen reads `get_faction_name(faction_id)` from Faction Data | ⚠ `faction-data.md` Interactions table — verify Victory Screen is listed as consumer |
| Victory Screen is sibling of UI Shell | ✅ `ui-shell.md` GUS-15 explicitly states "Victory Screen #33 is a sibling system" |
| Camera Control should pull back to CC_GLOBE on `victory_achieved` | ⚠ `camera-control.md` does not yet specify this — needs revision (G-13 addendum candidate, parallel to G-11/G-12) |

Items marked ⚠ require cross-GDD revisions. **Two of these (`reset_session()` ownership in Game Session, camera pull-back in Camera Control) are MVP-blocking once Victory Screen implementation begins.** Not blocking GDD authoring.

## Tuning Knobs

| ID | Knob | Default | Safe Range | Affects | Notes |
|---|---|---|---|---|---|
| **TK-VS-1** | `PARCHMENT_WIDTH_FRACTION` | 0.60 | 0.55 – 0.65 | Parchment width relative to viewport (F-VS-1) | Below 0.55, body text wraps awkwardly even on large displays. Above 0.65, parchment dominates the globe — Pillar 3 evidence is reduced. |
| **TK-VS-2** | `PARCHMENT_TOP_FRACTION` | 0.18 | 0.10 – 0.30 | Parchment top edge as fraction of viewport height (F-VS-2) | Below 0.10, parchment crowds the top of viewport. Above 0.30, parchment slides over the globe's southern hemisphere — territorial evidence is occluded. |
| **TK-VS-3** | `GLOBE_DIM_BASE` | 0.50 | 0.30 – 0.75 | Globe brightness multiplier behind parchment (F-VS-3) | Below 0.30, globe ownership colors become unreadable — Pillar 3 is lost. Above 0.75, globe competes with parchment for attention. |
| **TK-VS-4** | `CTA_BUTTON_FRACTION` | 0.05 | 0.04 – 0.07 | CTA button height fraction of shorter viewport dimension (F-VS-4) | Floor enforces 44 px WCAG touch target. Above 0.07, button visually competes with parchment header. |
| **TK-VS-5** | `CTA_WIDTH_FRACTION` | 0.40 | 0.30 – 0.55 | CTA button width fraction of parchment width (F-VS-4) | Below 0.30, "Take the Field Again" label may truncate. Above 0.55, button dominates parchment composition. |
| **TK-VS-6** | `THRESHOLD_BEAT2_DELAY_MS` | 300 ms | 200 – 600 | Delay between THRESHOLD-branch body beat 1 and beat 2 (F-VS-5) | Below 200 ms, two-beat structure is imperceptible — flattens to single beat. Above 600 ms, the pause reads as a UI hiccup, not a deliberate cadence. |
| **TK-VS-7** | `PARCHMENT_FADE_DURATION_MS` | 400 ms | 200 – 800 | Parchment fade-in duration during transition `RESOLVING → PRESENTING` | Below 200 ms, fade is too abrupt — breaks the historian's measured pace. Above 800 ms, the fade itself becomes the moment instead of the parchment. |
| **TK-VS-8** | `CTA_DELIBERATION_FRAMES` | 30 | 18 – 60 | Frames between closing-line reveal (N+90) and CTA becoming interactive (N+120). | Default 30 frames ≈ 500 ms. Below 18 (~300 ms), the closing line cannot be read before the CTA grabs attention. Above 60 (~1 s), players become impatient. |
| **TK-VS-9** | `TK-VS-RESET-TIMEOUT` | 10 s | 5 – 30 | Time `RESETTING` state waits for `match_started` before showing CTA error state (E-VS-7). | 10 s accommodates web cold-start `reset_session()`. Below 5 s, false-positive timeouts fire on slow connections. Above 30 s, players assume the game is broken. |

### Tuning Authority

| Knob | Owner | Modification Process |
|---|---|---|
| TK-VS-1, TK-VS-2, TK-VS-4, TK-VS-5 | UX Designer | Update via playtest feedback; Art Director consult on TK-VS-2 |
| TK-VS-3 | Art Director + UX Designer | Tonal decision (how prominent should the globe remain?); accessibility consult |
| TK-VS-6, TK-VS-7, TK-VS-8 | UX Designer + Creative Director | Pacing of the historian's voice — Pillar 5 critical; do not adjust without creative-director check |
| TK-VS-9 | Lead Programmer + Network Programmer | Tied to `reset_session()` and (eventually) network reset round-trip cost |

### Excluded from Tuning

The following are NOT tuning knobs — they are architectural contracts or creative invariants:

- Frame N activation on `victory_achieved` (VS-1) — must be 0 frames; not adjustable
- Branch selection from `reason` (VS-3) — fixed mapping, not a knob
- Body copy symmetry between win/loss (VS-4) — creative invariant; breaking this breaks the Player Fantasy
- Closing line text *"The campaign is decided."* (VS-12) — invariant; the franchise sound
- Pre-N+9 silence non-skippability (VS-7) — creative invariant; defends gravity beat
- "Play Again" requires no confirmation modal (VS-11) — design rule, not a knob
- Same-frame contract with UI Shell HUD-hide (VS-8) — architectural invariant
- Escape consumption during AWAITING_REPLAY (VS-9 / E-VS-16) — design rule

## Visual/Audio Requirements

### Visual Requirements

**V-VS-1 — Parchment surface treatment.**
- Parchment-toned background (warm off-white or aged-paper palette). Carved Empire register: paper, ink, etched brass borders. NOT glossy, NOT digital flat-style.
- Edge treatment: rough/torn or framed by an etched brass border (Art Bible decision).
- Surface must hold body text legibly at the F-VS-1 width range (480–960 px); no decorative texture should compete with copy readability.

**V-VS-2 — Header word treatment ("Victory" / "Defeat").**
- The word is the primary differentiator (UI-VS-9 / accessibility) — not color alone.
- Typographic distinction between Victory and Defeat: the Victory word may be heavier/larger; the Defeat word may use a different stroke or accent — Art Bible decision. The two must be visually distinct without relying solely on color.
- Color, if applied, layers ON TOP of typographic distinction (not a substitute).
- Carved Empire tone: rendered as if etched into brass or inked into the parchment header, NOT as a sans-serif modern UI title.

**V-VS-3 — Body and closing typography.**
- Body face: from Art Bible's body face; standard reading weight; left-aligned in English.
- Closing line *"The campaign is decided."* is visually distinct from the body — heavier weight, italic, or set on its own line with extra leading. The closing is the franchise sound; it must be visually rhythmic with the rest but typographically marked as the verdict.

**V-VS-4 — Attribution line.**
- Smaller than body. Lighter weight. Positioned below closing line, above CTA.
- Renders period-flavored elapsed time (e.g., "After a campaign of forty-three days" — exact time-to-language conversion is owned by Localization / Writer; a mathematical seconds-to-string formula is a candidate Section D formula but deferred to MVP+1).
- For MVP: simple format `"[X seconds] elapsed."` is acceptable as a placeholder; flag the period-flavored conversion for narrative-director.

**V-VS-5 — CTA button artifact treatment.**
- Carved Empire register: must read as a physical instrument, NOT a digital flat-style button. Brass plate / inked label / etched control panel — Art Bible decision (mirrors UI Shell OQ-GUS-11).
- States: muted (~60% opacity, disabled), active (full opacity), loading ("Marshalling forces..." with subtle activity indicator), error ("The field is not ready. Try again." with re-enabled state).
- Hover and pressed states for desktop; press state for touch.

**V-VS-6 — Globe behind parchment.**
- Visible at `GLOBE_DIM_BASE = 0.50` brightness (TK-VS-3) during PRESENTING / AWAITING_REPLAY / RESETTING.
- Implementation: multiplicative overlay or post-process scrim — NOT a fade-out animation on globe nodes (too expensive).
- Camera position: per DG-VS-5, Camera Control should pull back to CC_GLOBE on `victory_achieved`. Until that fires, Victory Screen tolerates whatever camera state was active.

**V-VS-7 — No HUD elements visible during Victory Screen lifetime.**
- HUD is hidden by UI Shell on `victory_achieved` (UI Shell GUS-2.4); Victory Screen does not re-introduce any HUD-equivalent overlays. No territory count, no Gold display, no faction sigils outside the parchment.
- The parchment IS the only UI element; the globe IS the only world element.

### Audio Requirements

**A-VS-1 — Pre-Victory ambient cut.**
- On `victory_achieved` (frame N): all ambient battle audio cuts immediately to silence per Win Condition A-WCT-2.
- Owned by audio bus / Audio Feedback (#23) — Victory Screen does NOT initiate the cut; it observes the silence that results.
- No crossfade, no fade-out — abrupt silence is part of the emotional impact.

**A-VS-2 — Stinger on parchment reveal (optional MVP, planned Tier 1.5).**
- A single short audio cue marks the parchment fade-in (frame N+30, ~500 ms after victory_achieved). Carved Empire register: a wax-seal pressing, a parchment unfurling, a chord struck on a far instrument — measured, period-flavored.
- Branch differentiation:
  - **CONQUEST**: heavier, more final stinger — the seal of conquest pressed
  - **THRESHOLD**: softer, more deliberate stinger — a ledger closed
- Distinct from UI Shell modal cues (A-GUS-1/2/3) — this is the verdict, not a confirmation.
- MVP scope: deferred unless audio designer scope expands. Victory Screen functions in silence after the cut.

**A-VS-3 — Closing line emphasis (optional MVP, planned Tier 1.5).**
- Optional historian voice-over reads the closing line *"The campaign is decided."* at frame N+90.
- Single voice; period-flavored register (the historian voice the Player Fantasy names).
- Single voice across both branches and both outcomes — the voice does not change for win vs. loss, only the body content does.
- MVP scope: deferred. Closing line works as text-only.

**A-VS-4 — CTA button audio.**
- Subtle activation cue on CTA hover (desktop) and press — same vocabulary as UI Shell A-GUS-4 button feedback.
- On CTA activation: a "marshalling" cue marking the new-match prep — distinct from concession's signet/seal (UI Shell A-GUS-2). The new match begins; this is its first sound.

**A-VS-5 — Reduced motion / audio sensitivity preference.**
- If reduced motion preference is set, the stinger duration is shortened and any swelling element is removed — the cue marks the moment without dramatic emphasis.
- A separate accessibility option to mute Victory Screen audio entirely is Tier 1.5 scope.

### Copy Bank (Authoritative)

All copy is string-table-fetched (UI-VS-14). Variable substitutions: `[Winner.name]`, `[Loser.name]`, `[Capital.name]`, `[ElapsedTime]`, `[TerritoriesHeld]` (winner's count), `[LoserTerritoriesHeld]`, `[WinThreshold]`.

Critical invariant (VS-4): **body copy is byte-identical for win and loss within each branch.** Only the header and the variable values differ. The historian does not editorialize.

#### CONQUEST Branch (capital_conquest)

| Element | String key | Content |
|---|---|---|
| Header (won) | `VICTORY_HEADER_WIN` | `Victory` |
| Header (lost) | `VICTORY_HEADER_LOSS` | `Defeat` |
| Body | `VICTORY_BODY_CONQUEST` | `[Winner.name] took the field at [Capital.name] and struck true. The banner of [Loser.name] was brought down.` |
| Closing | `VICTORY_CLOSING` | `The campaign is decided.` |
| Attribution | `VICTORY_ATTRIBUTION_CONQUEST` | `[ElapsedTime] elapsed.` |

#### THRESHOLD Branch (territory_threshold)

| Element | String key | Content |
|---|---|---|
| Header (won) | `VICTORY_HEADER_WIN` | `Victory` |
| Header (lost) | `VICTORY_HEADER_LOSS` | `Defeat` |
| Body — Beat 1 | `VICTORY_BODY_THRESHOLD_BEAT1` | `[Winner.name] had secured dominion over [TerritoriesHeld] of [WinThreshold] territories before the hour turned.` |
| Body — Beat 2 (revealed +300 ms) | `VICTORY_BODY_THRESHOLD_BEAT2` | `[Loser.name] held [LoserTerritoriesHeld] when the hour turned.` |
| Closing | `VICTORY_CLOSING` | `The campaign is decided.` |
| Attribution | `VICTORY_ATTRIBUTION_THRESHOLD` | `[TerritoriesHeld] of [WinThreshold] territories held. [ElapsedTime] elapsed.` |

#### CTA Button Labels

| State | String key | Content |
|---|---|---|
| Active (primary) | `VICTORY_CTA_PLAY_AGAIN` | `Begin a New Campaign` |
| Active (localization fallback) | `VICTORY_CTA_PLAY_AGAIN_FALLBACK` | `Begin Anew` |
| Loading (during `RESETTING`) | `VICTORY_CTA_LOADING` | `Marshalling forces...` |
| Error (timeout) | `VICTORY_CTA_ERROR` | `The field is not ready. Try again.` |

### Cross-References to Art Bible & Audio Director

| Concern | Owner | Status |
|---|---|---|
| Parchment texture, border, header word treatment | Art Bible | Pending — UI Shell OQ-GUS-11 (Concede button artifact) is the parallel decision |
| Globe dim implementation (overlay vs. shader) | Globe View Rendering / Technical Artist | Pending — coordinated with TK-VS-3 |
| CTA button artifact treatment | Art Director | Pending — pattern parallels UI Shell OQ-GUS-11; see OQ-VS-3 |
| Audio cue palette (silence, stinger, voice-over) | Audio Director (future GDD) | Specifications above are requirements; final selection deferred to Audio Feedback (#23, Tier 1.5) |
| Period-flavored elapsed-time conversion | Writer / Narrative Director | "After a campaign of forty-three days" — Tier 1.5 enhancement; MVP uses simple `[X] seconds elapsed` |

## UI Requirements

### Required UI Surfaces (MVP)

| Surface | Location | Persistence | Owner |
|---|---|---|---|
| **Globe (dimmed)** | Full viewport, behind parchment | Visible during `RESOLVING / PRESENTING / AWAITING_REPLAY / RESETTING` | Globe View (#18) — Victory Screen does not own; coexists with |
| **Parchment overlay** | Centered horizontal; upper-middle anchor (TK-VS-2 = 0.18) | Visible during `PRESENTING / AWAITING_REPLAY / RESETTING` | Victory Screen |
| **Header word** | Top of parchment | Same as parchment | Victory Screen |
| **Body text** | Below header, above closing | Same as parchment | Victory Screen |
| **Closing line** | Below body, above attribution | Same as parchment | Victory Screen |
| **Attribution line** | Below closing line, above CTA | Same as parchment (omitted if `match_ended` not received per E-VS-2) | Victory Screen |
| **CTA button** | Inside parchment, last in reading flow | Visible from frame N+90; interactive from N+120 | Victory Screen |

### Layout Requirements

**UI-VS-1 — Reading flow (top to bottom).** Header → Body (single block for CONQUEST; two staggered blocks for THRESHOLD) → Closing line → Attribution → CTA button. Screen reader order matches visual order.

**UI-VS-2 — Globe must remain partially visible.** The southern hemisphere of the globe (lower 35–45% of viewport) must remain unobscured by the parchment per F-VS-2. The territorial state IS the verdict's evidence — Pillar 3 cannot land if the globe is hidden.

**UI-VS-3 — CTA button is the last interactive element in tab order.** When `grab_focus()` fires at frame N+120, focus lands on the CTA. Tab cycles back to CTA (it is the only focusable element on the screen during AWAITING_REPLAY).

**UI-VS-4 — Parchment does not occlude beyond designated bounds.** F-VS-1 width and F-VS-2 vertical anchor define the parchment's box. The parchment must not extend beyond these dimensions. If the localized copy demands more height, the bottom margin (20% minimum per F-VS-2) constraint trumps copy length — the copy must shrink (smaller body face) before the parchment grows.

**UI-VS-5 — Reading order matches screen reader order.** Implemented via Godot's accessibility tree (`accessible_name` / `accessible_description` properties or Godot 4.5+ AccessKit integration).

### Web Platform Compliance

**UI-VS-6 — All UI elements work without hover.** Touch and mobile inputs do not produce hover events. CTA must be discoverable and pressable without hover. (Hover styles may exist as polish, but no information is hover-only.)

**UI-VS-7 — Touch targets meet 44×44 px minimum.** Enforced for CTA via F-VS-4 floor.

**UI-VS-8 — Compatibility renderer constraints respected.**
- No compute shaders for parchment effect
- Globe-dim implementation: prefer multiplicative CanvasLayer scrim over per-node opacity animation (per V-VS-6)
- Total Victory Screen draw call budget: ≤ 15 (parchment + text labels + CTA + scrim)

**UI-VS-9 — iframe focus fallback.** If the web build is embedded in an iframe, keyboard focus may be deferred until first click into the iframe. CTA must remain mouse/touch-clickable as the keyboard-focus-independent fallback. The `grab_focus()` call at frame N+120 succeeds only if the iframe has focus; if not, the player can still mouse-click the CTA.

### Accessibility Requirements

**UI-VS-10 — Header relies on the *word*, not color.** "Victory" / "Defeat" must be visually distinguishable through typography, not color alone (per V-VS-2). Colorblind players read the word.

**UI-VS-11 — Faction names render via Faction Data — no hex codes or faction_id strings.** Per VS-12 invariant. Players see "Octavia" (or whatever faction name) — never "faction_a" or `#FF5733`.

**UI-VS-12 — Text contrast ratio.** Body text on parchment background must meet WCAG AA contrast (4.5:1 for body, 3:1 for large text). The Header word is large text (3:1 minimum). The CTA button label is body weight (4.5:1).

**UI-VS-13 — No flashing.** Parchment fade-in and text reveal must not flash > 3 Hz (WCAG 2.3.1). Stinger audio must not coincide with rapid visual flashes.

**UI-VS-14 — Reduced motion preference.** Per E-VS-22:
- Parchment cuts in (no fade)
- Body text reveals all at once (no per-character animation, no two-beat stagger)
- THRESHOLD's two-beat structure is preserved via typographic separator (em-dash or extra line spacing) — NOT animation
- HUD-fade becomes a 1-frame cut
- CTA appears fully active at frame N+120 with no opacity ramp

**UI-VS-15 — Keyboard navigation.** Tab focuses the CTA. Enter / Space activates. Escape is consumed (no action; per E-VS-16). No other keyboard shortcuts in MVP.

**UI-VS-16 — Screen reader compatibility (basic, MVP).** The parchment content (header → body → closing → attribution → CTA) is announced in reading order at the moment text resolves on screen. THRESHOLD branch's beat 2 is announced 300 ms after beat 1 (or together if reduced-motion is set). CTA's interactable state change at N+120 is announced.

### Localization Readiness

**UI-VS-17 — All strings fetched from string table.** No hard-coded literals in scene files. Variable substitutions resolve at render time, not bake time.

**UI-VS-18 — Variable substitution failure tolerance.**
- Missing `[Winner.name]` or `[Loser.name]`: render the faction_id string as fallback (defensive — should never happen, but better than literal `[Winner.name]` showing).
- Missing `[Capital.name]` (CONQUEST only): substitute "the capital."
- Missing `[ElapsedTime]`: omit attribution line per E-VS-2.
- Missing `[TerritoriesHeld]` / `[WinThreshold]`: render `?` placeholders. These should never be missing — flag log.

**UI-VS-19 — Modal text width tolerance.** F-VS-1's 480 px floor is set against English copy. Localized strings may exceed English length by 30–50% (German, Russian, Polish). Parchment height grows; width remains within F-VS-1 bounds. The 20% bottom-margin floor (F-VS-2) is the hard constraint — if localized copy plus CTA would violate it, body face shrinks first.

**UI-VS-20 — RTL languages (deferred to MVP+1).** If Hebrew / Arabic localization is added: parchment text reading direction inverts; CTA position flips horizontally; reading flow preserved as a logical (not pixel) order.

## Acceptance Criteria

Each criterion is testable pass/fail. **BLOCKING** = must pass for MVP. **ADVISORY** = ship-blocker only at QA Lead's discretion.

### Activation & Signal Handling

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-ACT-01** | Victory Screen subscribes to `victory_achieved`, `match_ended`, `match_started` at scene `_ready()`. Subscriptions persist across matches (no per-match unsubscribe/resubscribe). | GdUnit4 unit test | BLOCKING |
| **AC-VS-ACT-02** | On `victory_achieved`, Victory Screen transitions `INACTIVE → RESOLVING` on the same frame the signal is received. | GdUnit4 unit test | BLOCKING |
| **AC-VS-ACT-03** | On `victory_achieved`, Victory Screen does NOT wait for `match_ended` before activating. | GdUnit4 unit test | BLOCKING |
| **AC-VS-ACT-04** | Duplicate `victory_achieved` while in `RESOLVING / PRESENTING / AWAITING_REPLAY / RESETTING` is discarded. State remains unchanged. (E-VS-1) | GdUnit4 unit test | BLOCKING |

### Branch Logic

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-BR-01** | `victory_achieved(_, "capital_conquest")` selects CONQUEST branch (single-beat reveal, no two-beat stagger). | GdUnit4 unit test | BLOCKING |
| **AC-VS-BR-02** | `victory_achieved(_, "territory_threshold")` selects THRESHOLD branch (two-beat reveal with `THRESHOLD_BEAT2_DELAY_MS` stagger). | GdUnit4 unit test | BLOCKING |
| **AC-VS-BR-03** | `victory_achieved(_, "unknown_reason")` falls back to THRESHOLD branch. Error logged. (E-VS-4) | GdUnit4 unit test | BLOCKING |

### Win/Loss Framing

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-FRAME-01** | When `winner_faction_id == _local_faction_id`, header renders `Victory`. | GdUnit4 unit test | BLOCKING |
| **AC-VS-FRAME-02** | When `winner_faction_id != _local_faction_id`, header renders `Defeat`. | GdUnit4 unit test | BLOCKING |
| **AC-VS-FRAME-03** | **Body copy is byte-identical** for win and loss within the same branch. Comparison test: render both win and loss for CONQUEST → string-compare body text (with same variable substitutions) → must be identical. (VS-4 invariant) | GdUnit4 unit test | BLOCKING |
| **AC-VS-FRAME-04** | When `_local_faction_id` is unresolved, framing defaults to defeat. (E-VS-19) | GdUnit4 unit test | BLOCKING |

### Timing Sequence

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-TIME-01** | At frame N (signal received): state = `RESOLVING`; no parchment visible. | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-02** | At frame N+30: parchment begins fade-in; state = `PRESENTING`. | GdUnit4 unit test (60fps fixed-step harness) | BLOCKING |
| **AC-VS-TIME-03** | At frame N+54 (CONQUEST): all body text reveals at once. | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-04** | At frame N+54 (THRESHOLD): body beat 1 reveals; beat 2 NOT yet visible. | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-05** | At frame N+72 (THRESHOLD): body beat 2 reveals (300 ms after beat 1). | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-06** | At frame N+90: closing line reveals; CTA visible but disabled. | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-07** | At frame N+120: CTA becomes interactive; `grab_focus()` is called. | GdUnit4 unit test | BLOCKING |
| **AC-VS-TIME-08** | Click or keypress between N+9 and N+90 fast-forwards text reveal to fully resolved. (VS-6) | GdUnit4 integration test | BLOCKING |
| **AC-VS-TIME-09** | Click or keypress between N and N+9 has no effect. Pre-N+9 is not skippable. (VS-7) | GdUnit4 unit test | BLOCKING |

### "Play Again" Flow

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-PA-01** | CTA activation in `AWAITING_REPLAY` calls `Game_Session.reset_session()` exactly once. Verified via mock GameSession call counter. | GdUnit4 unit test | BLOCKING |
| **AC-VS-PA-02** | UI Shell does NOT call `reset_session()`. Verified by inspecting UI Shell call sites — no GameSession.reset_session() reference. | Static code review | BLOCKING |
| **AC-VS-PA-03** | CTA activation transitions `AWAITING_REPLAY → RESETTING` synchronously; CTA label changes to "Marshalling forces..."; CTA is disabled. | GdUnit4 unit test | BLOCKING |
| **AC-VS-PA-04** | On `match_started` receipt while in `RESETTING`: state → `INACTIVE`; all UI hidden; `_local_faction_id` re-cached. | GdUnit4 unit test | BLOCKING |
| **AC-VS-PA-05** | If `match_started` does not arrive within `TK-VS-RESET-TIMEOUT` (default 10 s), CTA label changes to error state and CTA re-enables for retry. (E-VS-7) | GdUnit4 unit test (mock timer) | BLOCKING |
| **AC-VS-PA-06** | Multiple CTA activations within same frame fire `reset_session()` exactly once. (E-VS-6) | GdUnit4 unit test | BLOCKING |

### Input Behavior

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-INPUT-01** | During `RESOLVING / PRESENTING / RESETTING`, CTA does not respond to `select` events. | GdUnit4 unit test | BLOCKING |
| **AC-VS-INPUT-02** | During `AWAITING_REPLAY`, only the CTA bounds receive `select` events. Globe is non-interactive. | GdUnit4 integration test | BLOCKING |
| **AC-VS-INPUT-03** | Escape (cancel action) during `AWAITING_REPLAY` is consumed — does not exit screen, does not trigger CTA, does not route to gameplay/browser. (E-VS-16) | GdUnit4 unit test | BLOCKING |

### Edge Cases

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-EDGE-01** | `match_ended` never arrives → Victory Screen presents without elapsed time; attribution line omits the time clause. (E-VS-2) | GdUnit4 unit test | BLOCKING |
| **AC-VS-EDGE-02** | `match_ended.winner_faction_id` mismatches `victory_achieved.winner_faction_id` → trust `victory_achieved`; log discrepancy. (E-VS-3) | GdUnit4 unit test | BLOCKING |
| **AC-VS-EDGE-03** | Window resize during `PRESENTING` recomputes parchment width/anchor and CTA size on next frame. No state transition. (E-VS-9) | GdUnit4 integration test | BLOCKING |
| **AC-VS-EDGE-04** | Browser tab focus loss during `PRESENTING` pauses timing; resumes on focus return. Beats do not fire all at once. (E-VS-10) | Manual QA on Web build | ADVISORY |

### Formula Compliance

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-FORM-01** | At viewport 1920×1080, parchment width clamps to ceiling 960 px (F-VS-1). | GdUnit4 unit test | BLOCKING |
| **AC-VS-FORM-02** | At viewport 800×600, parchment width clamps to floor 480 px. | GdUnit4 unit test | BLOCKING |
| **AC-VS-FORM-03** | Parchment top edge anchors at 18% of viewport height (TK-VS-2 default). | GdUnit4 unit test | BLOCKING |
| **AC-VS-FORM-04** | Globe brightness behind parchment is 0.50 of normal (TK-VS-3 default). | GdUnit4 unit test or visual inspection | BLOCKING |
| **AC-VS-FORM-05** | CTA button height clamps to floor 44 px on small viewports (F-VS-4). | GdUnit4 unit test | BLOCKING |
| **AC-VS-FORM-06** | THRESHOLD branch beat 2 reveals 300 ms (~18 frames @ 60fps) after beat 1 (F-VS-5). | GdUnit4 unit test | BLOCKING |

### Platform & Accessibility

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-PLAT-01** | All Victory Screen affordances (CTA) function with mouse-only input — no keyboard required. (UI-VS-9) | Manual QA on Web build | BLOCKING |
| **AC-VS-PLAT-02** | All Victory Screen affordances function with keyboard-only: Tab focuses CTA, Enter/Space activates. (UI-VS-15) | Manual QA on Web build | BLOCKING |
| **AC-VS-PLAT-03** | Victory Screen renders within 15 draw calls in Compatibility renderer (UI-VS-8). | Performance test | BLOCKING |
| **AC-VS-A11Y-01** | "Victory" / "Defeat" header is typographically distinguishable without color. (UI-VS-10) | Manual QA with grayscale view | BLOCKING |
| **AC-VS-A11Y-02** | Body text on parchment meets WCAG AA contrast (4.5:1). (UI-VS-12) | Contrast checker | BLOCKING |
| **AC-VS-A11Y-03** | Reduced motion preference: parchment cuts in (no fade); text reveals all at once; THRESHOLD beats render simultaneously with typographic separator. (UI-VS-14) | Manual QA with reduced-motion enabled | BLOCKING |
| **AC-VS-A11Y-04** | No element flashes faster than 3 Hz. (UI-VS-13) | Manual QA | BLOCKING |
| **AC-VS-LOC-01** | All player-facing strings in Victory Screen are fetched from a string table. No hard-coded literals. | Code review | BLOCKING |

### Camera Framing (per VS-14)

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-CAM-01** | On `victory_achieved` with `reason == "capital_conquest"`, the camera centers on the fallen capital territory by frame N+30. (Cross-system AC — verified jointly with Camera Control.) | GdUnit4 integration test | BLOCKING |
| **AC-VS-CAM-02** | On `victory_achieved` with `reason == "territory_threshold"`, the camera pulls to a wide framing showing the full territorial split between factions by frame N+30. | GdUnit4 integration test | BLOCKING |
| **AC-VS-CAM-03** | If camera was already well-framed at `victory_achieved`, no jarring camera motion occurs (transition is instantaneous or skipped). | Manual QA | ADVISORY |

### Player Fantasy Verification

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-VS-FAN-01** | At frame N, ambient battle audio is silent (no crossfade visible/audible). (A-VS-1) | Manual QA | BLOCKING |
| **AC-VS-FAN-02** | The globe is visible behind the parchment throughout `PRESENTING / AWAITING_REPLAY`. The player can read the final territory state alongside the verdict. (UI-VS-2, V-VS-6) | Manual QA / playtest | BLOCKING |
| **AC-VS-FAN-03** | The closing line *"The campaign is decided."* appears in all four variants (CONQUEST/THRESHOLD × Win/Loss). (VS-12) | Manual QA across all branches | BLOCKING |
| **AC-VS-FAN-04** | The Victory Screen copy reads in the historian's register — past tense, no celebratory or punitive language, no exclamation points. (VS-12) | Creative Director sign-off | ADVISORY |
| **AC-VS-FAN-05** | A first-time player who has just lost can identify they lost from the parchment without needing the globe state to interpret it. (UI-VS-10 + Header word; UX risk-flagged at MEDIUM) | Playtest with naïve testers | ADVISORY |

## Open Questions

### BLOCKING for Implementation

**OQ-VS-1 — Local player faction ID source.**
- Owner: Game Session GDD revision
- Needed by: First Victory Screen implementation
- Question: Game Session does not currently expose `get_local_faction_id()` or include local-player identification in `match_started`. Victory Screen needs this to determine win/loss framing. Recommend: extend `match_started(faction_ids, local_faction_id)` payload OR add a `Game_Session.get_local_faction_id() → String` query API.
- Impact: Without resolution, win/loss framing defaults to defeat (E-VS-19) — Victory Screen functions but never shows "Victory" header.

**OQ-VS-2 — Loser faction ID source.**
- Owner: Win Condition Tracker GDD revision
- Needed by: First Victory Screen implementation
- Question: `victory_achieved` delivers only `winner_faction_id`. In 2-player MVP, loser is derivable but contract is fragile. Recommend: extend `victory_achieved(winner_faction_id, loser_faction_id, reason)` for clean cross-system contract.
- Impact: MVP can ship with set-difference fallback; contract becomes brittle if faction count ever changes.

**OQ-VS-3 — Parchment, header, and CTA artifact treatment.**
- Owner: Art Director (Art Bible expansion)
- Needed by: First Victory Screen asset spec
- Question: Three coordinated visual decisions:
  1. Parchment surface (texture, edge treatment, brass border?)
  2. Victory / Defeat header word treatment (etched? inked? typographic differentiation specifics)
  3. CTA button artifact form (parallels UI Shell OQ-GUS-11 — brass plaque vs. inked label vs. etched control)
- Impact: Pillar 5 (Carved Empire) lives or dies on this. Generic web-UI styling collapses the historian's voice into a Steam game-over screen.

**OQ-VS-4 — Camera pull-back on `victory_achieved`.**
- Owner: Camera Control GDD revision (G-13 addendum candidate)
- Needed by: First Victory Screen implementation
- Question: If camera is in `CC_TERRITORY` when `victory_achieved` fires, parchment appears over a terrain patch instead of the globe. Camera Control should emit a transition to `CC_GLOBE` on `victory_achieved`. Pattern parallels G-11 (`camera_state_changed`) and G-12 (`request_minimap_snapshot`) addenda already applied to Camera Control during Globe Overview Minimap design.
- Impact: HIGH UX risk per UX-designer flag — without this, the moment of victory's "globe is the verdict's evidence" anchor (Pillar 3) is broken.

### INFORMATIONAL — Defer to MVP+1 / Tier 1.5

**OQ-VS-5 — Victory Screen audio scope.**
- Owner: Audio Director (when Audio Feedback #23 is authored)
- Needed by: Tier 1.5 audio expansion
- Question: Are A-VS-2 (stinger on parchment reveal) and A-VS-3 (historian voice-over on closing line) in MVP scope? Both are currently marked "optional MVP, planned Tier 1.5." Victory Screen functions in silence-only after the cut.
- Impact: Without stinger, the parchment reveal lands in continuing silence — workable but flatter. Without voice-over, the closing line is text-only.

**OQ-VS-6 — Period-flavored elapsed-time conversion.**
- Owner: Writer / Narrative Director
- Needed by: Tier 1.5+ narrative polish
- Question: How does seconds-to-language conversion work for the attribution line? "After a campaign of forty-three days" reads better than "657 seconds elapsed" — but the conversion rule is non-trivial (real-time minutes mapped to in-fiction days/weeks/months). MVP fallback: literal `[X] seconds elapsed`.
- Impact: Tonally significant but not blocking. The historian's voice is weaker with raw seconds.

**OQ-VS-7 — "Quit" affordance design.**
- Owner: Game Designer + UX Designer (when lobby/menu destination exists)
- Needed by: When Multiplayer Networking #26 lands or a main-menu system is scoped
- Question: When "Quit" is added to Victory Screen, what does it do? Return to a lobby? To a main menu? Does it require modal confirmation (Pillar 4 — destructive in the sense of leaving the post-match flow)?
- Impact: Not MVP-blocking. Single-CTA Victory Screen ships fine. Quit is a Tier 1.5 expansion when there's somewhere to quit *to*.

**OQ-VS-8 — Skip-on-input for pre-N+9 silence.**
- Owner: UX Designer + Creative Director
- Needed by: Tier 1.5+ playtest feedback
- Question: VS-7 makes the pre-N+9 audio-cut + HUD-fade window non-skippable. After the 50th match a player may resent it. Should there be a skip-after-Nth-match mechanism, an opt-in setting, or remain locked for the gravity beat?
- Impact: Player-experience tuning. The creative argument for keeping it non-skippable is strong (gravity defends against rapid-replay desensitization), but ship data may overrule.

### CROSS-SYSTEM — Resolve Outside This GDD

**OQ-VS-9 — Game Session GDD revision: `reset_session()` caller.**
- Owner: Game Session GDD author
- Needed by: Before Victory Screen implementation begins
- Question: Game Session C.5.5 currently reads "When UI Shell triggers `reset_session()`." Per UI Shell GUS-15 and Victory Screen's design here, the caller is Victory Screen, not UI Shell. Game Session GDD should be revised: "When Victory Screen triggers `reset_session()` (UI Shell delegates this responsibility per UI Shell GUS-15)."
- Impact: Documentation drift — does not block implementation but creates confusion. ⚠ flagged in F bidirectional audit.

**OQ-VS-10 — Faction Data GDD revision: Interactions table.**
- Owner: Faction Data GDD author
- Needed by: Cross-GDD review pass
- Question: Faction Data's Interactions table should list Victory Screen as a consumer of `get_faction_name(faction_id)` (and optionally `get_faction_color`, `get_faction_sigil`). Bidirectional dependency requirement.
- Impact: Documentation hygiene only. ⚠ flagged in F bidirectional audit.

**OQ-VS-11 — `match_cancelled` recovery flow conflict.**
- Owner: Game Designer (Multiplayer Networking #26 author) + UX Designer
- Needed by: Multiplayer Networking GDD authoring
- Question: When `match_cancelled` fires (disconnect timeout), UI Shell goes to `INACTIVE` (UI Shell GUS-2.5). Victory Screen does NOT activate (there is no winner). The player needs to see *something* explaining the cancellation. UI Shell's OQ-GUS-8 already flags this; Victory Screen reaffirms it. Is this a separate "Match Cancelled Screen" system, or does Victory Screen handle a third branch (`reason = "cancelled"`)?
- UI Shell + Victory Screen recommendation: keep Victory Screen scoped to *true conclusions* (winner exists). A separate `match_cancelled` UI is owned by a future lobby/menu system.
- Impact: Cross-system gap. Not MVP-blocking if a placeholder error display exists.
