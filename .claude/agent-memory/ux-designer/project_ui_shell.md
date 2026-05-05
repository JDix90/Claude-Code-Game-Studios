---
name: UI Shell UX Decisions
description: HUD, Modal, Back affordance, and Victory transition UX recommendations for the UI Shell MVP — covers copy, layout, interaction patterns, and flagged risks
type: project
---

UI Shell MVP UX analysis completed 2026-05-03.

**Subsystems in scope**: HUD (MVP), Modal (MVP), Notification Queue (Tier 1.5), Panel (Tier 1.5).
**Input routing locked**: Modal captures ALL > Panel captures pointer+keys > HUD > Gameplay.

## HUD

- **Territory count**: Fraction format `PLAYER_COUNT / WIN_THRESHOLD` per player. Faction-colored numerals, neutral threshold. Two score blocks anchored top-left (P1) and top-right (P2). Progress bar rejected — fraction is already the answer, no translation required (Pillar 1).
- **On ownership_changed**: Gaining player count does a scale pop (1.0→1.15→1.0, ~200ms). Losing player count does a desaturate flash (150ms). Directionality of gain/loss must differ — same animation for both muddies the signal.
- **Gold**: Show own Gold only. Adjacent to own territory count block, within same faction-colored anchor. Icon + numeral, no text label. Opponent Gold hidden by default — game-designer must explicitly decide if symmetry is a design pillar.
- **On gold_changed**: Same pulse animation as territory count.
- **Concede button**: Label "Concede" (not Surrender, not Forfeit). Bottom-center placement. 44×44px minimum, ~60×44px ceiling. Bottom-center avoids Fitts's Law corner-target risk and is away from score clusters.
- **Back and Concede must remain separate buttons** — merging forces the modal to disambiguate what the HUD should have done.

## Modal

- **Concession modal copy:**
  - Title: `Commander — are you certain?`
  - Body: `Conceding ends the match. Your opponent claims victory.`
  - Confirm: `Concede`
  - Cancel: `Stay In`
  - "Stay In" (not "Cancel" or "No") — positively frames the choice to remain, enabling the player fantasy of re-reading the count and realizing they are still in it.
- **Territory claim modal copy:**
  - Title: `Claim Territory`
  - Body: `Send a unit to [TERRITORY_NAME]. This cannot be undone this turn.`
  - Confirm: `Send Unit`
  - Cancel: `Hold`
  - TERRITORY_NAME must be populated dynamically — flag data gap to game-designer if territories have no display names.
- **No modals dismiss on click-outside** — standardize as a system invariant. Escape always dismisses (consistent with input system stack-walk rule). Inconsistent dismiss behavior across modals trains a false convention.
- **Focus on modal open**: Cancel/dismiss button receives focus by default (keyboard path of least resistance is safe action, not irreversible action). On web, `Control.grab_focus()` must be called on modal open — browser focus must leave the globe canvas or Escape may route to browser, not the modal.
- **Modal width**: 40–50% viewport width, centered, globe visible but dimmed behind (art director owns exact dim value, ~40–60%). Partial width is intentional — player should see territory state that prompted their decision.
- **Background globe dim** communicates "paused at this decision" without being opaque.

## Back Affordance

- "Back" during PLAYING is ambiguous. Camera-state return (TERRITORY_ENTRY→GLOBE_OVERVIEW) is already handled by Escape/stack-walk — a HUD Back button for camera nav would be redundant.
- HUD "Back" most likely means "Leave Match / Return to Lobby" — consequence equivalent to conceding.
- If Back = leave match, confirm modal copy:
  - Title: `Leave Match?`
  - Body: `Returning to the lobby ends the match. Your opponent may claim victory.`
  - Confirm: `Leave`
  - Cancel: `Stay`
- **Open question for game-designer**: Does leaving mid-match count as a concession (opponent wins), have no consequence, or is Back simply unavailable during PLAYING? If Back is unavailable, remove the affordance entirely — do not show disabled buttons.

## Victory Transition

- **Recommendation**: 150–200ms HUD fade-out, Victory Screen reveals underneath (overlap in time). Not instant cut (jarring), not slow fade (elegiac). Fast fade is below perceptible "slow" threshold but removes hard visual pop.
- **Globe persistence**: Consider leaving globe frozen at final territory state under Victory Screen overlay — reinforces Carved Empire physicality. Art director decision on overlay treatment.
- **Accessibility**: Instant HUD-hide-in-one-frame risks WCAG 2.3.1 concern; 150ms fade satisfies it while being imperceptible as slow.

## Flagged Risks (see full analysis for detail)

1. **RISK 1 (HIGH)** — Territory claim modal frequency in real-time RTS will block play flow if fired per-action.
2. **RISK 2 (HIGH)** — Faction color accessibility: position/label must carry differentiation, not color alone. Coordinate with art-director on palette.
3. **RISK 3 (MEDIUM)** — Modal dismiss inconsistency: standardize no-click-outside across all modals as a system invariant.
4. **RISK 4 (HIGH)** — Web focus management: `grab_focus()` on modal open is mandatory for Escape routing to work correctly in browser.
5. **RISK 5 (MEDIUM)** — Concede button near equatorial click zone; monitor in playtesting; consider hold-to-activate if misclicks occur.
6. **RISK 6 (LOW-MEDIUM)** — "Stay In" is more words than "Cancel"; monitor in playtesting for players who read it but still don't pause.
7. **RISK 7 (LOW)** — Localization: modal strings must be in a strings file, not hardcoded in scenes.
8. **RISK 8 (LOW)** — Opponent Gold visibility is a game-designer decision, not a UX default.

**Why:** These decisions align with Player Fantasy (Commander's Certainty), Pillars 1/3/4, Carved Empire tone, web-platform constraints, and locked input system rules.
**How to apply:** Reference when drafting the UI Shell GDD, reviewing modal scene implementations, or auditing HUD layout against accessibility checklist.
