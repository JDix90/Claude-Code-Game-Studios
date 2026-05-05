---
name: Empire Globe Project Context
description: Core UX constraints and platform facts for Empire Globe — informs every design decision
type: project
---

Empire Globe is a territory-control grand strategy RTS played on a real 3D globe.

**Platform**: Web browser (primary, all tiers). iOS/Android deferred to Tier 3+.
**Engine**: Godot 4.6, Compatibility renderer (required for web export).
**Input**: Mouse + keyboard only. No gamepad. Touch deferred.
**Why:** Web-first means browser key conflicts, canvas focus issues, and scroll event interception are real constraints that affect every input design decision.
**How to apply:** Always check web-specific caveats before finalizing any input binding or interaction pattern. Browser-reserved keys (Ctrl+W, F5, F12, etc.) must never be captured.
