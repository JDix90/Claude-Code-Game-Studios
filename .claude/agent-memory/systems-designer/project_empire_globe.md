---
name: Empire Globe Project Context
description: Core facts about the Empire Globe RTS/strategy game for which systems design work is being done
type: project
---

Empire Globe is a territory-control grand strategy + RTS hybrid on a 3D globe, built in Godot 4.6 / GDScript / Compatibility renderer (mandatory for Web export).

**Why:** Solo indie project; Web browser is primary target (Compatibility renderer non-negotiable). Hot-seat 2-player MVP, then online multiplayer at Tier 2.

**How to apply:** Always design for Compatibility renderer constraints. Assume Web as primary platform. Assume solo developer velocity.

Core loop: read geographic board → plan route on grid → confirm border crossing → claim / capture / pass through → win by capital conquest OR territory % threshold.

MVP scope (Tier 1): 5 hand-authored real-world territories (Iberia, Gaul, Scandinavia, Anatolia, Egypt), hot-seat 2P, 3 Infantry per player starting, minimal single-resource (Gold) economy for Infantry recruitment.

32 systems across 5 layers (Foundation / Core / Feature / Presentation / Polish). Design order: Foundation first, dependency-sorted within each layer.

Key docs:
- Systems index: design/gdd/systems-index.md
- Entity registry: design/registry/entities.yaml (empty as of 2026-04-29)
- Faction Data GDD: design/gdd/faction-data.md (complete, approved)
- Map Data GDD: design/gdd/map-data.md (complete, approved)
- Unit Type Data GDD: design/gdd/unit-type-data.md (Section C designed 2026-04-29, not yet written to file)
