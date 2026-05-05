---
name: Map Data System GDD
description: Foundation-layer read-only data store — territories, adjacency, invariants I-1 to I-9, typed query API
type: project
---

Map Data System is GDD system #4, Foundation priority. Located at `design/gdd/map-data.md`. Status: In Design as of 2026-04-28.

Key facts for QA:
- Story type: Logic (formulas, state machine, schema validation) — requires BLOCKING automated unit tests in `tests/unit/map-data/`
- Two states: NOT_LOADED → LOADED (one-way per match; resets on match end)
- 9 schema invariants (I-1 through I-9) must all pass at load or load halts with named error
- Query API: get_territory, get_all_territory_ids, get_neighbors, get_adjacency, get_all_adjacencies, is_loaded, get_territory_count
- NOT_LOADED queries return null/empty + error log — no crash
- Data immutable after load; write attempts silently rejected + error logged
- CCW winding: auto-corrected (non-fatal warning), not a halt
- Near-duplicate vertices (< 0.001 world units): non-fatal warning, continue load
- Collinear vertices (zero-area polygon): halt (E-3)
- Testing framework: GdUnit4 — `tests/unit/map-data/`
- MVP territory roster: iberia, gaul, scandinavia (capital), anatolia, egypt (capital)

**Why:** Acceptance criteria were authored in 2026-04-28 session. Section H of the GDD is [To be designed] — criteria need to be written.

**How to apply:** When evaluating map-data story readiness or sprint sign-off, require automated unit tests covering all 9 invariants and the query API. Visual/feel criteria are not applicable here — this is a pure Logic story.
