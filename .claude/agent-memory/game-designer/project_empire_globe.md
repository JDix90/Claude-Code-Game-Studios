---
name: Empire Globe Project State
description: Real-time territory-control grand strategy on a 3D globe; GDD authoring at #13 Territory Claiming as of 2026-05-02
type: project
---

Empire Globe is a real-time simultaneous online territory-control grand strategy game on a 3D globe (Godot 4.6, Compatibility renderer, Web-first). Players move army-scale units along a geography-conforming grid to claim, contest, and defend territories.

Current GDD authoring status: 11 of 32 systems complete. Currently designing #13 Territory Claiming (Section C design analysis phase — design-review skill called for pre-draft input on 6 open questions).

**Why:** The project shifted from hot-seat turn-based to real-time simultaneous online on 2026-05-02, which required revising GDDs #1, #3, #8, and #12. Territory Claiming (#13) is the next undesigned system, blocked on resolving 6 design questions before drafting Section C.

**How to apply:** When resuming #13, start from the agreed answers to these 6 questions and draft Detailed Rules section using the established 8-section GDD format. Cross-reference Territory State (#8) write API exactly as documented.

Key established facts relevant to #13:
- Territory State write API: `register_claim(territory_id, claiming_faction_id)` and `resolve_contest(territory_id, winner_faction_id)` — only #13 and #14 may call these
- Unit Movement signals: `unit_territory_entered(unit_id, unit_type_id, new_territory_id, previous_territory_id, faction_id)` — #13 subscribes to this
- Infantry has CLAIM capability; Neutral Garrison does not (COMBAT only)
- CLAIM threshold: "2+ units" — specific rule TBD per design analysis
- CONTESTED is now a persistent presence state in real-time (not a within-turn transient)
- Revert-to-neutral: gap in Territory State API — needs resolution (register_claim("neutral") rejected by E-ID-02; needs a dedicated `begin_revert()` or `abandon_claim()` entry point)
