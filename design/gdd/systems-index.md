# Systems Index: Empire Globe

> **Status**: Draft
> **Created**: 2026-04-28
> **Last Updated**: 2026-05-02
> **Source Concept**: design/gdd/game-concept.md
> **Source Art Bible**: design/art/art-bible.md

> **Technical Director Review (TD-SYSTEM-BOUNDARY)**: CONCERNS (accepted, all 6 fixes applied) 2026-04-28
> **Producer Review (PR-SCOPE)**: REALISTIC (re-run after revision; 3 minor refinements incorporated) 2026-04-28
> **Creative Director Review (CD-SYSTEMS)**: CONCERNS (accepted, all 5 fixes applied — territory % win + capturable settlements promoted to MVP, fixed-roster documented, real region naming added, income HUD stripped) 2026-04-28
> **Real-Time Play Revision**: 2026-05-02 — Model changed from hot-seat turn-based to real-time simultaneous online. #26 Multiplayer Networking promoted from Vertical Slice to MVP. #1 Game Session Lifecycle (REWRITE COMPLETE), #3 Unit Type Data (REVISED: movement_speed float), #8 Territory State System (REVISED: CONTESTED persistent presence), #12 Unit Movement (REDESIGNED: real-time simultaneous model) — all revisions complete 2026-05-02. Kill criterion updated; "hot-seat" removed throughout.

---

## MVP Hypothesis Statement

**MVP validates**: territory claiming mechanics, occupation/revert rule, capital-conquest combat loop, dual win condition (capital + territory %), three-way decision space (claim empty / capture settlement / fight player), and partial Pillar 1 (geography is strategy) via 5 hand-authored real-world named regions.

**MVP does NOT validate**:
- **Pillar 1 at full strength** — real geography pipeline (#29) and conforming grid (#30) ship at Alpha (Tier 3). MVP uses simplified non-streaming hand-authored shapes for 5 regions. A successful MVP playtest is *partial* Pillar 1 confirmation; commercial commitment requires Tier 3 validation.
- **Full online multiplayer (3–4P with lobby/session management)** — Tier 1 includes 2P WebSocket for real-time simultaneous play (promoted from Tier 2; see 2026-05-02 revision note). Tier 2 adds 3–4P, full lobby, and reconnect handling. The WebSocket spike must pass before any Tier 1 gameplay implementation begins.
- **Full economy depth** — MVP includes Infantry recruitment via a minimal resource layer (Gold only). Infantry recruitment is the *only* economy mechanic in MVP; Economy System (#9) (income, resource sinks, multi-currency) ships at Tier 2. Core loop remains claiming/capture-focused; economy serves unit replenishment and roster growth only in MVP. *(Scope revised 2026-04-29 from original "no economy" position — Infantry production is a core design pillar; fixed-roster felt like a tutorial, not a game.)*
- **Full mood/lighting** — Mood/Lighting State Machine (#22) ships at Tier 2. MVP uses static lighting for the Carved Empire base.

**Project-level kill criterion (Tier 1 → Tier 1.5 transition gate)**: If hot-seat MVP playtests with **3+ external testers all rate <6/10 on "would you play again"**, revisit the core loop before committing to Tier 1.5. Protects against sunk-cost continuation if the core hypothesis fails.

---

## Overview

Empire Globe is a territory-control grand strategy + RTS hybrid played on a real 3D globe. The mechanical scope is decomposed into **34 systems across 5 layers** (Foundation / Core / Feature / Presentation / Polish) plus 7 systems deferred to later tiers (multiplayer, AI, campaign, real geography, mobile). *(+1 system: Victory Screen #33 added 2026-05-03 per CD-GDD-ALIGN OQ-WCT-4 recommendation. +1 system: Globe Overview Minimap #34 added 2026-05-03 per CD-GDD-ALIGN on Camera Control — Pillar 1 requires persistent board visibility during TERRITORY_ENTRY.)*

The core loop the systems must deliver: read the geographic board → order units along the grid in real time (both players simultaneously) → claiming evaluation triggers on presence → claim, capture, or pass through → consolidate or push further → win by capital conquest OR territory % threshold.

The systems are tiered to a 5-tier delivery plan: **MVP (Tier 1) → Polished MVP+ (Tier 1.5) → Vertical Slice (Tier 2) → Alpha (Tier 3) → Full Vision (Tier 4)**. The Tier 1.5 intermediary is unique to this project — it splits "validation" (does the loop work?) from "polish" (does it feel good?), giving a playable answer to the core hypothesis at month 6-8 instead of month 9-11.

**Extensible roster MVP** (revised 2026-04-29): MVP starts each player with 3 Infantry. Infantry can be recruited by spending Gold resources — the only economy mechanic in MVP. The unit type schema is intentionally extensible: new types (Cavalry, Artillery, Scout, Settler) are pre-defined in the data file gated behind `unlock_requirement` (buildings + tech tiers) and `tier_availability` flags, and will surface in Tier 1.5 and beyond without schema version bumps. Neutral Garrison units defend capturable settlements and are non-recruitable (recruitment_cost = −1 sentinel). The Army List is an autobigraphy of the empire's decisions — which buildings were built, which tech tiers were reached — making the roster a visible record of strategic choices.

---

## Systems Enumeration

| # | System Name | Category | Priority | Status | Design Doc | Depends On |
|---|-------------|----------|----------|--------|------------|------------|
| 1 | Game Session Lifecycle | Core | MVP | **Designed** | `design/gdd/game-session-lifecycle.md` | (none) |
| 2 | Faction Data System | Core | MVP | **Designed** | `design/gdd/faction-data.md` | (none) |
| 3 | Unit Type Data | Gameplay | MVP | **Designed** | `design/gdd/unit-type-data.md` | (none) |
| 4 | Map Data System | Core | MVP | **Designed** | `design/gdd/map-data.md` | (none) |
| 5 | Save/Load Serialization | Persistence | MVP | **Designed** | `design/gdd/save-load-serialization.md` | (none) |
| 6 | Input System | Core | MVP | **Designed** | `design/gdd/input-system.md` | (none) |
| 7 | Resource Data | Economy | Vertical Slice | Not Started | — | Faction Data (#2) |
| 8 | Territory State System | Gameplay | MVP | **Designed** | `design/gdd/territory-state-system.md` | Map Data (#4), Faction Data (#2) |
| 9 | Economy System | Economy | Vertical Slice | Not Started | — | Resource Data (#7), Territory State (#8) |
| 10 | Grid System | Gameplay | MVP | **Designed** | `design/gdd/grid-system.md` | Map Data (#4) |
| 11 | Pathfinding | Gameplay | MVP | **Designed** | `design/gdd/pathfinding.md` | Grid System (#10), Map Data (#4) |
| 12 | Unit Movement System | Gameplay | MVP | **Designed** | `design/gdd/unit-movement.md` | Grid (#10), Pathfinding (#11), Unit Type (#3) |
| 13 | Territory Claiming | Gameplay | MVP | **Designed** | `design/gdd/territory-claiming.md` | Unit Movement (#12), Territory State (#8), Unit Type (#3), Game Session Lifecycle (#1) |
| 14 | Combat System | Gameplay | MVP | **Designed** | `design/gdd/combat-system.md` | Unit Movement (#12), Unit Type (#3), Territory Claiming (#13), Territory State (#8) |
| 15 | Settlement System | Gameplay | MVP (3 variants — Town Hall + Capital + Capturable) | **Designed** | `design/gdd/settlement-system.md` | Territory State (#8), Unit Movement (#12), Combat (#14) |
| 16 | Win Condition Tracker | Gameplay | MVP (capital conquest + territory %) | **Designed** | `design/gdd/win-condition-tracker.md` | Territory State (#8), Settlement (#15), Map Data (#4) |
| 17 | Diplomacy / Treaty System (inferred) | Gameplay | Vertical Slice | Not Started | — | Faction Data (#2), Territory State (#8), Multiplayer (#26) |
| 18 | Globe View Rendering | UI | MVP | **Designed** | `design/gdd/globe-view-rendering.md` | Map Data (#4), Faction Data (#2), Territory State (#8), Settlement (#15) |
| 19 | Territory Entry View | UI | MVP | **Designed** | `design/gdd/territory-entry-view.md` | Map Data (#4), Grid (#10), Unit Movement (#12), Territory State (#8) |
| 20 | Camera Control | UI | MVP | **Designed** | `design/gdd/camera-control.md` | Globe View (#18), Territory Entry (#19) |
| 21 | UI Shell (HUD/Panel/Notification/Modal) | UI | MVP (HUD+Modal) / Tier 1.5 (+Notification+Panel) | **Designed** | `design/gdd/ui-shell.md` | Game Session (#1), Faction Data (#2), Territory State (#8), Win Condition (#16) |
| 22 | Mood / Lighting State Machine (inferred) | UI | Vertical Slice | Not Started | — | Globe View (#18), Territory State (#8), Win Condition (#16) |
| 23 | Audio Feedback | Audio | Tier 1.5 | Not Started | — | Game Session (#1), most other systems (observer pattern) |
| 24 | Settings System (inferred) | Meta | Alpha | Not Started | — | Save/Load (#5) |
| 25 | Accessibility System | Meta | Vertical Slice | Not Started | — | UI Shell (#21), Globe View (#18), Audio (#23) |
| 26 | Multiplayer Networking | Core | **MVP** (promoted — real-time simultaneous requires WebSocket at Tier 1; WebSocket spike blocks all gameplay) | **Designed** | `design/gdd/multiplayer-networking.md` | Game Session (#1), Territory State (#8), all gameplay systems |
| 27 | AI Opponents (inferred) | Gameplay | Alpha | Not Started | — | All MVP gameplay systems |
| 28 | Campaign System | Narrative | Full Vision | Not Started | — | All gameplay + AI Opponents (#27) |
| 29 | Real Geography Pipeline | Core | Alpha | Not Started | — | Map Data (#4) |
| 30 | Geography-Conforming Grid Generation | Gameplay | Alpha | Not Started | — | Real Geography Pipeline (#29), Grid System (#10) |
| 31 | Tile Streaming Manager | UI | Alpha | Not Started | — | Globe View (#18), Real Geography Pipeline (#29) |
| 32 | Mobile Platform Integration (inferred) | Meta | Full Vision | Not Started | — | Input System (#6), all rendering systems |
| 33 | Victory Screen | Presentation | **MVP** — most dramatic moment in the game; matches cannot end gracefully without it | **Designed** | `design/gdd/victory-screen.md` | Win Condition Tracker (#16), UI Shell (#21), Audio Feedback (#23) |
| 34 | Globe Overview Minimap | Presentation | **MVP** — Pillar 1 must hold during TERRITORY_ENTRY; without a persistent globe thumbnail, the player is fully blind to the board state at the moment of tactical commitment. Elevated from Tier 2 per CD-GDD-ALIGN on Camera Control GDD 2026-05-03. | **Designed** | `design/gdd/globe-overview-minimap.md` | Camera Control (#20), Globe View Rendering (#18), Territory Entry View (#19), Map Data (#4) |

---

## Categories

| Category | Description | Empire Globe Systems |
|----------|-------------|----------------------|
| **Core** | Foundation systems everything depends on | Game Session Lifecycle, Faction Data, Map Data, Input, Multiplayer, Real Geography Pipeline |
| **Gameplay** | The systems that make the game fun | Unit Type, Territory State, Grid, Pathfinding, Unit Movement, Claiming, Combat, Settlement, Win Condition, Diplomacy, AI Opponents, Geography-Conforming Grid |
| **Economy** | Resource creation and consumption | Resource Data, Economy System |
| **Persistence** | Save state and continuity | Save/Load Serialization |
| **UI** | Player-facing information displays | Globe View, Territory Entry, Camera Control, UI Shell, Mood/Lighting State Machine, Tile Streaming Manager |
| **Audio** | Sound and music systems | Audio Feedback |
| **Narrative** | Story and dialogue delivery | Campaign System |
| **Meta** | Systems outside the core game loop | Settings, Accessibility, Mobile Platform Integration |

(Categories not used: *Progression* — Empire Globe has no character XP/skill trees; mastery is player skill, not character growth.)

---

## Priority Tiers

| Tier | Definition | Target Milestone | Honest Solo Timeline | Cumulative |
|------|------------|------------------|----------------------|-----------|
| **MVP** (Tier 1) | Required for "is the loop fun?" core hypothesis. Includes capturable settlements + dual win + 5 hand-authored real regions + online real-time 2P (WebSocket). Blocking: WebSocket spike must pass first. | Online real-time 2P playable prototype | 6–9 mo | 6–9 mo |
| **Tier 1.5 — Polished MVP+** | Adds audio + full UI Shell (Notification Queue + Panel Manager) to validated MVP. *(Territory % win + capturable settlements moved to MVP per CD-SYSTEMS.)* | Itch.io free release | +1-2 mo | 7-10 mo |
| **Vertical Slice** (Tier 2) | 3–4P lobby + session management + economy + visual identity polish (2P WebSocket already shipped in Tier 1) | Online 2–4P polished demo | +6–9 mo | 12–18 mo |
| **Alpha** (Tier 3) | Real geography + mobile + full mechanical scope | Real-Earth playable build | +9-15 mo | 22-34 mo |
| **Full Vision** (Tier 4) | Campaign mode + all platforms + balance + polish | Commercial release | +6-9 mo | 28-43 mo |

---

## Dependency Map

### Foundation Layer (no game-system dependencies)

1. **#1 Game Session Lifecycle** — match start/end, turn structure, lifecycle owner; consumes `victory_achieved` from Win Condition (#16).
2. **#2 Faction Data System** — pure data: 6 factions + neutral; colors, sigils, patterns, brushstroke direction. Read-only by 9+ consumers.
3. **#3 Unit Type Data** — pure data: extensible roster with `TierAvailability` and `unlock_requirement` gating. MVP active: Infantry (COMBAT/CLAIM/GATHER/BUILD/SCOUT; strength=3; movement_range=3; recruitment_cost=10 Gold) + Neutral Garrison (COMBAT only; strength=5; movement_range=0; non-recruitable). Pre-defined future types: Cavalry, Artillery, Scout, Settler — gated behind buildings and tech tiers. Schema is additive without version bumps. See `design/gdd/unit-type-data.md`.
4. **#4 Map Data System** — pure data: territory definitions, adjacency graph, capital flags, terrain biome per territory. Bottleneck: 15+ dependents.
5. **#5 Save/Load Serialization** — infrastructure framework; other systems serialize *into* it, no inverse.
6. **#6 Input System** — mouse/keyboard primary; touch (Tier 3+).
7. **#7 Resource Data** — pure data: currency types, faction starting amounts, cost tables. *(Vertical Slice tier — not in MVP.)*

### Core Layer (depend only on Foundation)

8. **#8 Territory State System** — depends on: #4 Map Data, #2 Faction Data. Bottleneck: 9 dependents. Owns ownership state machine + transition events.
9. **#9 Economy System** — depends on: #7 Resource Data, #8 Territory State. *(Vertical Slice — subscribes to Territory State events for income generation.)*
10. **#10 Grid System** — depends on: #4 Map Data. Strategy pattern: same interface, two implementations (simplified Tier 1; geography-conforming Tier 3). **Interface authored against Tier 3 contract first** (per TD-SYSTEM-BOUNDARY constraint).
11. **#11 Pathfinding** — depends on: #10 Grid, #4 Map Data.
12. **#12 Unit Movement System** — depends on: #10 Grid, #11 Pathfinding, #3 Unit Type. Step-along-grid + arc-lift animation.

### Feature Layer (depend on Core)

13. **#13 Territory Claiming** — depends on: #12 Unit Movement, #8 Territory State.
14. **#14 Combat System** — depends on: #12 Unit Movement, #3 Unit Type. **Service contract** (per TD constraint): input = (attacker group, defender group, terrain, objective tag); output = (survivors, casualties, deterministic result). Has NO knowledge of settlements, territories, ownership, or factions beyond unit group identity. Testable in isolation in <50 lines of setup.
15. **#15 Settlement System** — depends on: #8 Territory State, #12 Unit Movement, #14 Combat (callable service, no cycle). **All three closed-set variants in MVP** (per CD-SYSTEMS pillar-validation requirement): Town Hall (`capturable=false`, starting structure); Capital Marker (`is_capital=true`, consumed by Win Condition); Capturable Settlement (with neutral garrison defenders). MVP scope includes basic capture mechanic — neutral garrison combat resolves via #14 Combat service; captured settlement transitions ownership to attacker.
16. **#16 Win Condition Tracker** — depends on: #8 Territory State, #15 Settlement, #4 Map Data. **Pure observer** (per TD constraint): emits `victory_achieved` signal consumed by #1 Game Session Lifecycle. Does NOT call `end_match()` directly. **MVP scope: BOTH capital conquest AND territory % threshold detection** (promoted from Tier 1.5 per CD-SYSTEMS — Pillar 3 requires dual win for "Patience Is Rewarded, Aggression Is Viable" to be testable).
17. **#17 Diplomacy / Treaty System** — depends on: #2 Faction Data, #8 Territory State, #26 Multiplayer Networking. *(Vertical Slice — only meaningful with multiple human players.)*

### Presentation Layer (depend on Feature/Core)

18. **#18 Globe View Rendering** — depends on: #4 Map Data, #2 Faction Data, #8 Territory State, #15 Settlement. Single master shader + per-territory state LUT (per art bible §8). **MVP: simplified flat 5-region view with HAND-AUTHORED REAL-WORLD NAMED REGIONS** (e.g., Iberia / Anatolia / Scandinavia / Egypt / Persia — final 5 TBD). No streaming, no OSM pipeline. Players experience "I claimed Iberia" rather than "I claimed Cell 3" — partial Pillar 1 validation per CD-SYSTEMS.
19. **#19 Territory Entry View** — depends on: #4 Map Data, #10 Grid, #12 Unit Movement, #8 Territory State.
20. **#20 Camera Control** — depends on: #18 Globe View, #19 Territory Entry View.
21. **#21 UI Shell** — depends on: #1 Game Session, #2 Faction Data, #8 Territory State, #16 Win Condition (observer pattern; no inverted dependency). **GDD must enumerate four named subsystems** (per TD constraint): HUD / Panel Manager / Notification Queue / Modal Controller, with explicit input precedence: **Modal > Panel > HUD**. *MVP scope: HUD + Modal subsystems only. Tier 1.5 scope expansion: add Notification Queue + Panel Manager.* **MVP HUD content (per CD-SYSTEMS): turn indicator, faction sigil, territory count, end-turn button. NO 'income/turn' display — economy ships at Tier 2 (#9), so income HUD is stripped from MVP for honesty.**
22. **#22 Mood / Lighting State Machine** — depends on: #18 Globe View, #8 Territory State, #16 Win Condition. *(Vertical Slice — drives 7-state temperature transitions per art bible §2.)*

### Polish Layer (cross-cutting)

23. **#23 Audio Feedback** — observes most other systems via signals (no inverted dependency). *(Tier 1.5 — initial introduction. Scope: 12-15 SFX cues + 1 music track.)*
24. **#24 Settings System** — depends on: #5 Save/Load. *(Alpha — full settings suite.)*
25. **#25 Accessibility System** — cross-cutting: affects #21 UI Shell, #18 Globe View (colorblind mode), #23 Audio. *(Vertical Slice — full colorblind mode + remappable controls.)*

### Tier 2+ (Deferred)

26. **#26 Multiplayer Networking** — depends on: #1 Game Session, #8 Territory State, all MVP gameplay systems. **HIGH RISK.** *(Promoted to MVP — real-time simultaneous requires WebSocket at Tier 1. 2P WebSocket is an MVP deliverable; 3-4P lobby/session management ships at Tier 2. Design #26 LAST in Tier 1 order after all gameplay GDDs are complete.)*
27. **#27 AI Opponents** — depends on: all MVP gameplay systems. *(Alpha.)*

### Tier 3+ (Deferred)

28. **#28 Campaign System** — depends on: all gameplay systems, #27 AI Opponents. *(Full Vision.)*
29. **#29 Real Geography Pipeline** — depends on: #4 Map Data. **HIGH RISK.** *(Alpha.)*
30. **#30 Geography-Conforming Grid Generation** — depends on: #29 Real Geography Pipeline, #10 Grid System (alternate implementation). **HIGHEST RISK.** *(Alpha.)*
31. **#31 Tile Streaming Manager** — depends on: #18 Globe View, #29 Real Geography Pipeline. *(Alpha — 40 GPU + 60 CPU cache per art bible §8.)*
32. **#32 Mobile Platform Integration** — depends on: #6 Input System, all rendering systems. *(Full Vision.)*

---

## Recommended Design Order

Combines dependency sort + priority tier. Design these in order; independent systems within the same layer can be designed in parallel.

### MVP (Tier 1) Design Order — start here

| Order | System | Layer | Agent(s) | Est. Effort |
|-------|--------|-------|----------|-------------|
| 1 | #4 Map Data System | Foundation | game-designer | M |
| 2 | #2 Faction Data System | Foundation | game-designer | S |
| 3 | #3 Unit Type Data | Foundation | game-designer | S |
| 4 | #6 Input System | Foundation | game-designer + ui-programmer | S |
| 5 | #1 Game Session Lifecycle | Foundation | game-designer | M |
| 6 | #5 Save/Load Serialization (settings only) | Foundation | game-designer + gameplay-programmer | S |
| 7 | #8 Territory State System | Core | game-designer + systems-designer | L |
| 8 | #10 Grid System (Tier 3 interface, Tier 1 simplified impl) | Core | game-designer + systems-designer | L |
| 9 | #11 Pathfinding | Core | ai-programmer | M |
| 10 | #12 Unit Movement System | Core | game-designer + gameplay-programmer | M |
| 11 | #13 Territory Claiming | Feature | game-designer | M |
| 12 | #14 Combat System (basic, deterministic, service contract) | Feature | systems-designer | M |
| 13 | #15 Settlement System (all 3 variants — Town Hall + Capital + Capturable + neutral garrisons) | Feature | game-designer | L |
| 14 | #16 Win Condition Tracker (capital conquest + territory %) | Feature | systems-designer | M |
| 15 | #18 Globe View Rendering (simplified flat 5-region view, hand-authored real-world named regions) | Presentation | godot-shader-specialist + ui-programmer + art-director (region authoring) | L |
| 16 | #19 Territory Entry View | Presentation | ui-programmer | M |
| 17 | #20 Camera Control | Presentation | gameplay-programmer | S |
| 18 | #21 UI Shell (HUD + Modal subsystems only) | Presentation | ui-programmer + ux-designer | L |
| 19 | #33 Victory Screen (capital_conquest + territory_threshold branched presentation) | Presentation | ui-programmer + art-director | M |
| 20 | #26 Multiplayer Networking (2P WebSocket — real-time state sync, Godot Web export) | Core (promoted to MVP) | network-programmer + godot-specialist | L **(HIGH RISK — spike first)** |

### Tier 1.5 — Polished MVP+ Design Order

| Order | System | Notes | Est. Effort |
|-------|--------|-------|-------------|
| 19 | #21 expansion → add Notification Queue + Panel Manager subsystems | Augment existing GDD | M |
| 20 | #23 Audio Feedback (12-15 SFX + 1 music track) | New GDD | M |

*(Note: #16 expansion (territory % win) was promoted to MVP per CD-SYSTEMS; it ships with the original Tier 1 GDD. Tier 1.5 is now leaner — audio + UI Shell expansion only.)*

### Vertical Slice (Tier 2) Design Order

**Design-order rule**: visual-identity systems FIRST, multiplayer LAST. Lock identity before highest-risk system.

| Order | System | Notes | Est. Effort |
|-------|--------|-------|-------------|
| 22 | #22 Mood / Lighting State Machine (full 7-state) | Visual identity lock | M |
| 23 | #25 Accessibility System (full colorblind + remappable) | Visual + UX polish | M |
| 24 | #7 Resource Data | Foundation for economy | S |
| 25 | #9 Economy System | Subscribes to Territory State events | M |
| 26 | #17 Diplomacy / Treaty System (basic) | Requires multiplayer architecture decisions | M |
| 27 | #26 Multiplayer Networking expansion (3–4P lobby, session management, reconnect) | Extends the 2P WebSocket from Tier 1 | M (core 2P sync already shipped) |

### Alpha (Tier 3) Design Order

| Order | System | Notes | Est. Effort |
|-------|--------|-------|-------------|
| 28 | #24 Settings System (full) | Settings UI breadth | M |
| 29 | #29 Real Geography Pipeline | HIGH RISK | L |
| 30 | #30 Geography-Conforming Grid Generation | HIGHEST RISK | L+ |
| 31 | #31 Tile Streaming Manager | Per art bible §8 | M |
| 32 | #27 AI Opponents | After all gameplay systems exist | L |

### Full Vision (Tier 4) Design Order

| Order | System | Notes | Est. Effort |
|-------|--------|-------|-------------|
| 33 | #28 Campaign System | After AI Opponents | L |
| 34 | #32 Mobile Platform Integration | iOS + Android export, touch input | L |

*(Effort: S = 1 session, M = 2-3 sessions, L = 4+ sessions. Geography-Conforming Grid Generation may exceed L+.)*

---

## Circular Dependencies

| Cycle | Resolution |
|-------|-----------|
| Settlement (#15) ↔ Combat (#14) | Combat is a callable service. Settlement → Combat (one direction). Combat has no knowledge of Settlement (per TD service contract). No actual cycle. |
| UI Shell (#21) observes many systems | Observer pattern via signals/events. UI Shell subscribes; no inverse coupling. |
| Audio Feedback (#23) observes many systems | Observer pattern via signals/events. |

---

## High-Risk Systems

| System | Risk Type | Risk Description | Mitigation / Fallback |
|--------|-----------|------------------|----------------------|
| #10 Grid System | Architectural | If the Tier 1 simplified grid interface doesn't anticipate the Tier 3 geography-conforming implementation, Tier 3 becomes a rewrite instead of a swap. | **Author the interface against Tier 3 contract first; Tier 1 is a constrained subset. Document as an ADR before implementation begins.** |
| #26 Multiplayer Networking | Technical (HIGH) | WebSocket/WebRTC in Godot 4 Web export is fragile and underdocumented. ENet does not work on Web. State sync correctness on real-world latency is unproven. **Promoted to Tier 1 — this risk is now a Tier 1 blocker.** | **1–2 week spike BEFORE any Tier 1 gameplay implementation.** Failure trigger (measurable): cannot achieve two browser tabs synchronized at <200ms perceived latency on localhost with reconnection-on-disconnect working. **Fallback if spike fails**: revert to shared-local or simultaneous-turn play for Tier 1 (restore hot-seat model); networking returns to Tier 2. |
| #29 Real Geography Pipeline | Technical (HIGH) | GeoJSON/shapefile → 3D globe data has no off-the-shelf Godot solution. 6-12 weeks for an experienced dev; 6+ months for first-time. | **6-week spike** at start of Alpha tier. Failure trigger (measurable): cannot produce a clickable globe rendering at 60fps in Compatibility renderer with <500 draw calls and territory-pick latency <50ms. **Fallback**: ship "stylized continent shapes traced manually" — keeps visual identity, drops real-Earth fidelity. |
| #30 Geography-Conforming Grid Generation | Technical (HIGHEST) | Constrained Delaunay triangulation on terrain with border-aligning constraints is research-grade computational geometry. No fallback within this system if approach fails. | **4-week spike**. Failure trigger (measurable): grid generation exceeds 30 seconds per continent, produces malformed cells, or cannot be authored deterministically from a seed (determinism required for save/load and multiplayer replay). **Fallback**: ship "regular hex grid draped on globe with per-territory hand-authored variations" — sacrifices the geography-as-strategy pillar partially but ships. |
| #21 UI Shell | Scope | Merging HUD + Panel + Notification + Modal into one system risks a God Object / 40-page GDD. | **GDD must enumerate 4 named subsystems with input precedence: Modal > Panel > HUD.** MVP scope further reduced to HUD + Modal only. |
| #15 Settlement System | Design | Folding Town Hall + Capital Marker + Capturable Settlement into one system hides invariant differences. | **GDD must enumerate 3 closed-set variants** with their invariants. Combat service must check `capturable` before applying capture outcome. |
| #14 Combat System | Design | First caller (Settlement) shapes the API around capture semantics, locking out future PvP. | **Service contract specified in GDD**: knows nothing of settlements, territories, ownership, factions beyond unit group identity. Testable in isolation in <50 lines. |

---

## Project-Level Kill Criterion

**Tier 1 → Tier 1.5 transition gate**: If the online real-time 2P MVP playtests with **3+ external testers all rate <6/10 on "would you play again"**, revisit the core loop before committing to Tier 1.5. This protects against sunk-cost continuation if the core hypothesis ("planning routes on a geography grid + claiming is fun") proves false.

---

## Progress Tracker

| Metric | Count |
|--------|-------|
| Total systems identified | 32 |
| Design docs started | 3 |
| Design docs reviewed | 3 |
| Design docs approved | 3 |
| MVP systems designed | 13 / 19 (#1 Game Session Lifecycle, #2 Faction Data, #3 Unit Type Data, #4 Map Data, #5 Save/Load Serialization, #6 Input System, #8 Territory State System, #10 Grid System, #11 Pathfinding, #12 Unit Movement, #13 Territory Claiming, #14 Combat System, #15 Settlement System) — all revised for real-time simultaneous model (2026-05-02); #26 Multiplayer Networking promoted to MVP (not yet designed) |
| Tier 1.5 systems designed | 0 / 1 (plus 2 expansions) |
| Vertical Slice systems designed | 0 / 6 |
| Alpha systems designed | 0 / 5 |
| Full Vision systems designed | 0 / 2 |

---

## Next Steps

- [ ] Review and approve this systems index
- [ ] Run CD-SYSTEMS gate (creative-director sign-off — pending in Phase 5)
- [ ] Author #4 Map Data System GDD first (highest bottleneck — `/design-system map-data`)
- [ ] Author MVP-tier systems in design order via `/design-system [system-name]` or `/map-systems next`
- [ ] After each GDD, run `/design-review design/gdd/[system].md` in a fresh session
- [ ] After all MVP GDDs are authored, run `/review-all-gdds` for cross-system consistency
- [ ] Run `/gate-check pre-production` before committing to implementation
- [ ] Prototype the Tier 1 simplified grid early (`/prototype territory-grid`) before architectural decisions are locked
