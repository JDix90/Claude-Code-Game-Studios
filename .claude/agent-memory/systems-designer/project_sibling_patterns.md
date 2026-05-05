---
name: Sibling GDD Patterns
description: Established GDD structural patterns from Map Data (#4) and Faction Data (#2) that all Foundation-layer systems must follow
type: project
---

All Foundation-layer data systems in Empire Globe follow these patterns (established in Map Data #4 and Faction Data #2):

**2-state machine:** NOT_LOADED → LOADED (immutable). No intermediate states. Failed load stays NOT_LOADED. Match end → NOT_LOADED.

**Halt-on-failure invariants:** Validated at load time. Any failure halts match load entirely. Error message names invariant ID + offending entry ID + exact invalid value. Map Data has 9 invariants; Faction Data has 11; Unit Type Data designed with 17.

**Defensive query API:** All query methods called in NOT_LOADED state return null/[] and emit one error log entry. Never crash. is_loaded() works in both states.

**Schema immutability:** Write attempts in LOADED state are silently rejected with one error logged. Stale object references: all entities get _is_valid flag on NOT_LOADED transition.

**Never serialize into save games:** Foundation data is always reloaded from source. Save games store IDs (strings), not objects.

**Loading sequence:** (1) load raw data → (2) run invariants in order → (3) build Dictionary lookup → (4) cache derived sub-lists → (5) mark immutable.

**Query API surface pattern:**
- get_[entity](id) → entity or null
- get_all_[entity]_ids() → Array[String]
- Optional filtered sub-lists cached at load time
- is_loaded() → bool (both states)

**Storage format:** TBD in shared ADR covering Map Data, Faction Data, and Unit Type Data. All three share the same format decision.

**Forward-compatibility:** id strings are stable anchors across all schema upgrades. Systems store id strings, not object references.
