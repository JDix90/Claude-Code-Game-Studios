---
name: Camera Control GDD UX Decisions
description: UX recommendations for the Camera Control GDD Section C — drag threshold, state locking, touch risks, orientation, home button, velocity ceiling
type: project
---

Camera Control GDD Section C reviewed 2026-05-03.

**Architecture lock (GV-16):** Globe mesh rotates; camera is fixed. Two states: GLOBE_OVERVIEW and TERRITORY_ENTRY (bezier arc transition). This is the canonical navigation model.

**Key UX recommendations:**

- **Drag threshold**: 8px recommended (over-rides the 4px figure in Input System GDD which was a draft value for a different context). Input System GDD should be updated to reference Camera GDD as the canonical source. Flag for accessibility: consider exposing as a settings slider in a later tier for tremor accommodation.
- **Globe rotation in TERRITORY_ENTRY**: Lock rotation (Option A). Allowing rotation in TERRITORY_ENTRY breaks GV-16 (camera would have to compensate). Minimap widget flagged as Tier 2 enhancement for global awareness in this state.
- **Touch mapping (Tier 3)**: Defer decision until mobile layout is designed. Core risk: one-finger vertical drag conflicts with browser page scroll. Resolution depends on whether canvas is full-viewport (use touch-action: none) or embedded (separate scroll region needed). Do not design touch gesture mapping before this is known.
- **Globe orientation after spin**: Free orientation (Option C) — globe stays where it stopped. Snap only on explicit Space / camera_reset input (already locked in Input System GDD). Snap-to-north-on-release violates Decisive Inputs. Note: camera_reset should be described as globe_reset in Camera GDD to avoid label confusion.
- **Home button**: Prefer persistent territory marker on globe surface (Option D) over a HUD button. If the marker is legible at GLOBE_OVERVIEW scale, a home button is redundant (Pillar 4 violation). Depends on art director ensuring marker is readable. Fallback: contextual home button in GLOBE_OVERVIEW only if playtesting shows marker alone is insufficient.
- **Velocity ceiling feedback**: Silent clamping acceptable only if ceiling is set above 95th percentile of natural drag speeds. If players hit it during normal play, recommend momentum/exponential-drag model instead of a hard ceiling (game-designer sign-off needed). Web has no haptic feedback channel — do not budget design time on haptic for Tiers 1-2.

**Cross-cutting risks flagged:**
- TERRITORY_ENTRY exit gesture must be reconciled with Escape routing stack (cancel walks one level — verify it matches TERRITORY_ENTRY exit, not menu open)
- Territory click targets must be minimum 44x44px (WCAG 2.5.5) to avoid accidental globe-drag initiation when clicking small territories
- No feedback should play during the 0-to-8px ambiguous drag window (before intent is classified) — premature animation violates Decisive Inputs
- Velocity ceiling must apply to inertia/coast phase, not just active drag, to prevent a release-at-peak-speed exploit
- Two-state navigation model (GLOBE_OVERVIEW / TERRITORY_ENTRY) must be surfaced explicitly in first-session onboarding; the bezier transition alone is insufficient as a model-teaching signal

**Why:** These decisions align with GV-16 architecture lock, web-platform constraints (no haptic, touch-action risk), and game pillars (Decisive Inputs, At a Glance the World).
**How to apply:** When drafting Camera Control GDD Section C, Section D (feedback), or reviewing Tier 3 mobile touch design, consult these decisions first.
