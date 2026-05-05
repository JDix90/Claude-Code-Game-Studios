---
name: Victory Screen UX Decisions
description: Sequence, copy, layout, affordances, and accessibility spec for the Empire Globe Victory Screen — both branches, both outcomes
type: project
---

Victory Screen UX spec completed 2026-05-03.

**Branches**: capital_conquest (thunderclap — fast, single-beat) and territory_threshold (cumulative — two-beat, staggered 300ms).
**Same screen for win/loss** — body copy is identical; winner/loser variable values carry the emotional register.

## Timing Sequence

- Frame N: `victory_achieved` fires. Input disabled, camera locked, audio hard-cut to silence. HUD begins 150ms fade.
- Frame N+9 (~150ms): HUD gone. Globe-only beat (frozen final territory state). Duration ~350ms.
- Frame N+30 (~500ms): Parchment overlay resolves over ~400ms.
- Frame N+54 (~900ms): Text begins. capital_conquest: all at once. territory_threshold: beat 1 now, beat 2 at N+72.
- Frame N+90 (~1.5s): Closing line appears ("The campaign is decided."). Button visible but muted.
- Frame N+120 (~2.0s): Button becomes interactive. grab_focus() called. Keyboard path: Tab -> Enter/Space.
- Text reveal is skippable (click/keypress from N+9 accelerates to fully resolved). Silence beat is NOT skippable in MVP.

## Copy Bank (exact strings)

### capital_conquest, player WON
Header: `Victory`
Body: `[Winner.name] took the field at [Capital.name] and struck true. The banner of [Loser.name] was brought down.`
Closing: `The campaign is decided.`
Attribution: `[ElapsedTime] elapsed.`

### capital_conquest, player LOST
Header: `Defeat`
Body: (identical to WON — historian does not editorialize)
Closing: `The campaign is decided.`
Attribution: `[ElapsedTime] elapsed.`

### territory_threshold, player WON
Header: `Victory`
Beat 1: `[Winner.name] had secured dominion over [TerritoriesHeld] of [WinThreshold] territories before the hour turned.`
Beat 2 (+300ms): `[Loser.name] had not closed the ground.`
Closing: `The campaign is decided.`
Attribution: `[TerritoriesHeld] of [WinThreshold] territories held. [ElapsedTime] elapsed.`

### territory_threshold, player LOST
Header: `Defeat`
Body: (identical to WON)
Closing: `The campaign is decided.`
Attribution: same.

### CTA Button
Primary: `Take the Field Again` (string key: VICTORY_CTA_PLAY_AGAIN)
Fallback: `Begin Anew` (string key: VICTORY_CTA_PLAY_AGAIN_FALLBACK)
Loading state label: `Marshalling forces...`
Error state label: `The field is not ready. Try again.`

## Layout

- Parchment: centered horizontally, upper-middle anchor (~top 55-65% of screen). Width 55-65% viewport.
- Globe: fully rendered, dimmed (~50% brightness), not hidden. Southern hemisphere fully unobscured.
- Camera: locked at last position before victory_achieved. Camera pull-back to overview (before parchment resolves) is a cross-system dependency — camera-control system domain, not Victory Screen domain.
- CTA button: inside parchment, below attribution. Centered. Min 44×44px, recommended 48×200px.
- Parchment vertical order: Header → Body → Closing line → Attribution → CTA button.

## Button States
- Muted (N+90 to N+120): visible, ~60% opacity, disabled=true, not focusable.
- Active (N+120+): full opacity, disabled=false, grab_focus() called.
- Loading: label changes to "Marshalling forces..." with animated ellipsis.
- Error: label changes to "The field is not ready. Try again." (button re-enabled).

## No Confirmation Modal
Play Again requires no confirmation — match is already over, action is not destructive.

## Accessibility
- Header (Victory/Defeat) must not rely on color alone — word is primary carrier; typographic differentiation or symbol required if color is applied.
- No faction colors on parchment surface — they belong on the globe.
- Screen reader order: Header → Body → Closing → Attribution → Button.
- Reduced motion: parchment cuts in (no fade), text all at once, button appears fully active at N+120 (no opacity animation). HUD fade becomes 1-frame cut.
- In reduced motion, territory_threshold two-beat structure preserved via typographic separator (em-dash or extra line spacing) not animation.
- Escape on Victory Screen: capture and do nothing (prevent browser Escape routing).
- Minimum tested viewport for MVP: 800px wide. Narrow viewport risk flagged for mobile milestone.

## Key Cross-System Dependencies
- Camera-control: camera pull-back to overview on victory_achieved (flagged RISK 1).
- UI-programmer: reset_session latency handling, grab_focus() at N+120, Escape capture, attribution variable fallback (RISK 4), button label wrapping (RISK 5).
- Game-designer: ElapsedTime and TerritoriesHeld must be snapshotted and passed to Victory Screen at match_ended.

## Flagged Risks
1. HIGH — Camera state at victory_achieved may hide geographic evidence. Camera pull-back needed.
2. HIGH — reset_session latency on Web may make loading state feel stuck. Timeout + error state required.
3. MEDIUM — Identical body copy for win/loss may confuse first-time players. Header must be prominent. Monitor in playtesting before adding differentiator.
4. MEDIUM — Attribution line variables must be snapshotted at match_ended. Fallback: omit attribution line if null.
5. MEDIUM — CTA label length problematic in some locales. Fallback key provided. Button must support text wrap.
6. MEDIUM — Reduced motion collapses two-beat reveal. Use typographic structure as substitute.
7. LOW — Web Escape routing: Victory Screen must capture Escape.
8. LOW — Narrow viewport (<480px) parchment copy wrap. MVP minimum 800px; document constraint.

**Why:** These decisions serve the Player Fantasy (historian's voice, "The Verdict Is Read Aloud"), the Carved Empire register, and the locked constraints (two branches, same screen for win/loss, globe visible, audio hard-cut, web-first platform).
**How to apply:** Reference when drafting Victory Screen GDD section, reviewing ui-programmer implementation, or auditing screen against accessibility checklist.
