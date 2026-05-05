---
name: Input System UX Rules
description: Canonical UX decisions for the Input System GDD — action naming, routing, click disambiguation, cancel, MVP shortcuts
type: project
---

Input System GDD Section C reviewed as of 2026-04-30.

**Key decisions locked:**
- Action naming: verb_noun format, no platform prefixes, no "click" in action names (touch-agnostic)
- Routing hierarchy: Modal > Panel > HUD > Gameplay; single InputRouter autoload owns the stack
- Modal must block input on the same frame it becomes visible (not on animation complete)
- click disambiguation: driven entirely by Godot mouse_filter; no custom rect hit-testing in GDScript
- cancel/Escape walks the stack one level at a time; never causes irreversible state change
- Right-click + camera rotate are mutually exclusive via a 4px drag threshold state machine
- MVP shortcuts: Enter (turn_end), Escape (cancel/menu), Space (camera_reset) only
- No modifier-key shortcuts for MVP; no context menus for MVP

**Why:** Web platform constraints (canvas focus, browser key capture, scroll interception) make the shortcut set deliberately minimal. Routing transparency rules exist because invisible click-blocking is the most common source of "why can't I click the map" bugs in Godot UI.
**How to apply:** Refer to these decisions when reviewing UI scene designs, action map additions, or any new interaction pattern proposal.
