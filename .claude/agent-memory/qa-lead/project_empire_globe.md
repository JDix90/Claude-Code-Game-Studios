---
name: Empire Globe Project Context
description: High-level project context for Empire Globe — engine, platform, stage, and MVP scope
type: project
---

Empire Globe is a territory-control grand strategy + RTS hybrid built in Godot 4.6 (GDScript, Compatibility renderer). Primary target is Web browser (all tiers); iOS/Android deferred to Tier 3+. MVP is 5 territories, 2-player hot-seat. The project uses the Claude Code Game Studios framework with ~48 coordinated subagents.

**Why:** Web-first drives all renderer, export, and networking constraints (Compatibility renderer mandatory; ENet unusable in Web export; no compute shaders).

**How to apply:** Every recommendation must validate against the Compatibility renderer ceiling (200 draw calls mobile / 500 web). Flag any Forward+ assumptions immediately. Testing framework is GdUnit4.
