# Game Concept: Empire Globe

*Created: 2026-04-27*
*Status: Draft*

> **Creative Director Review (CD-PILLARS)**: CONCERNS (accepted, revised) 2026-04-27
> **Art Director Review (AD-CONCEPT-VISUAL)**: APPROVED 2026-04-27
> **Technical Director Review (TD-FEASIBILITY)**: HIGH RISK (acknowledged, timeline extended) 2026-04-27
> **Producer Review (PR-SCOPE)**: UNREALISTIC at Tier 2 MVP / 3-6 months (acknowledged, timeline extended) 2026-04-27
> **Real-Time Play Revision**: 2026-05-02 — Model changed from hot-seat turn-based to real-time simultaneous online. Networking moved from Tier 2 into Tier 1. Confirmation modal removed; claiming evaluation is now continuous/passive. Impacted GDDs: #1 Game Session Lifecycle (REWRITE), #3 Unit Type Data (update), #8 Territory State (update), #12 Unit Movement (SUSPENDED — redesign pending).

---

## Elevator Pitch

> A territory-control grand strategy game played on a real 3D globe, where players
> claim, defend, and grow real-world territories by moving army-scale units along
> geography-conforming grids — the first game where Earth's actual coastlines,
> mountain ranges, and chokepoints are the strategy layer.

---

## Core Identity

| Aspect | Detail |
| ---- | ---- |
| **Genre** | Grand strategy + RTS hybrid (territory control, empire expansion) |
| **Platform** | Web browser (primary); iOS + Android (Tier 3+) |
| **Target Audience** | Strategy enthusiasts, 20-40, mid-core to hardcore |
| **Player Count** | Solo campaign + online multiplayer (2-4 players) |
| **Session Length** | 60-180 minutes (multiplayer match); variable (campaign) |
| **Monetization** | TBD |
| **Estimated Scope** | Large (18-36 months, solo part-time) |
| **Comparable Titles** | Risk/Warzone, Civilization VI, Age of Empires II |

---

## Core Fantasy

You are the patient architect. You select your starting territory on a real globe,
read the geography — where the mountain ranges create natural walls, where the
island chains form natural chokepoints, where the river deltas make rich expansion
corridors — and build an empire so well-positioned that others can't stop it once
they notice.

Winning feels *earned*: a product of foresight and preparation, not luck or
reflexes. The game is not about who clicked fastest. It's about who read the board
more clearly and planned more patiently.

---

## Unique Hook

Like Risk, AND ALSO you're playing on Earth's actual geography — the Alps defend
northern Italy, the Bosphorus is a chokepoint, island chains in Southeast Asia are
natural fortresses. Real-world terrain is not flavor: it is the strategy layer.

---

## Visual Identity Anchor — *Carved Empire*

**One-line visual rule**: The globe is a physical artifact — tactile, textured, and
built by hands — not a simulation.

**Mood and atmosphere**: Warm and weighted. The player feels like they're holding a
beautifully crafted strategy object that happens to be Earth. The atmosphere blends
the legibility of Settlers of Catan with the strategic seriousness of a hand-illustrated
historical atlas.

**Shape language**: Organic terrain forms (rounded ridge tops, soft plateau edges)
underlie assertive contour-line territory borders. Grid lines conform to terrain without
fighting it — rivers become natural grid breaks, mountain ranges create visible cell
compression. Unit tokens are chunky and three-dimensional with visible weight. Claimed
land has a slightly raised, inked texture quality compared to the flat-paper feel of
neutral ground.

**Color philosophy**: Warm historical cartography palette for terrain — parchment
lowlands, stone blue-grey mountains, rich teal shallow water, deep navy open ocean.
Faction colors drawn from historical map cartography: vermilion, cobalt, viridian, ochre
gold, burgundy, slate. Each has a lighter tint for interior fill and a darker shade for
border lines.

**Territory saturation system**: Color is earned. A territory gets full faction color
saturation only when it is fully secured. Contested territories desaturate toward
grey-brown, creating immediate visual tension without UI labels.

**Secondary reference**: Typography and information-display elements borrow from the
*War Room* direction — geometric, precise, minimal UI chrome.

*(This section is the seed of the art bible. All visual production decisions start here.)*

---

## Player Experience Analysis (MDA Framework)

### Target Aesthetics (What the player FEELS)

| Aesthetic | Priority | How We Deliver It |
| ---- | ---- | ---- |
| **Sensation** (sensory pleasure) | 3 | The Carved Empire globe aesthetic; the visual payoff of a saturated empire |
| **Fantasy** (make-believe, role-playing) | 2 | Being the empire architect; named territories that feel owned |
| **Narrative** (drama, story arc) | N/A | Campaign has goals; multiplayer generates emergent stories |
| **Challenge** (obstacle course, mastery) | 1 | Reading the geographic board; counter-strategy arms race; dual win condition |
| **Fellowship** (social connection) | 4 | Multiplayer political dynamics; cooperation vs. conquest |
| **Discovery** (exploration, secrets) | 5 | Real-world geography revealing strategic truths players didn't know |
| **Expression** (self-expression, creativity) | N/A | Not a core aesthetic — player expression is through strategy, not cosmetics |
| **Submission** (relaxation, comfort zone) | N/A | Explicitly not this game |

### Key Dynamics (Emergent player behaviors)

- Players scout borders before committing expansion direction
- Players use pass-through movement to mask true destination — misdirection becomes a tool
- Players negotiate territory boundaries implicitly through unit positioning before any combat
- Players form defensive clusters in favorable geographic positions rather than thin spread
- Players analyze the globe for geographic chokepoints before selecting their starting territory
- Players who turtle successfully create pressure on aggressive neighbors to fight each other

### Core Mechanics (Systems we build)

1. **Globe view → territory entry view system**: Two rendering contexts — global 3D globe showing all territories and their ownership, and zoomed territory view showing one territory + all bordering territories with the geography-conforming grid overlaid.
2. **Geography-conforming grid**: A translucent grid overlaid on the territory view that follows real-world terrain contours (rivers, mountains, coastlines). Grid lines align fluidly at territory borders so units can pass across without a seam.
3. **Unit movement system**: Units (individual figures or groups) move along gridlines in real time — both players act simultaneously. Units cross territory borders freely; claiming evaluation triggers continuously when 2+ units are present in a neutral territory. Entering another player's territory initiates combat (rules TBD).
4. **Territory claiming system**: 2+ units in a neutral territory → player chooses "Claim Territory" or "Pass Through." Claimed territories require 1+ occupying unit at all times or revert to neutral.
5. **Dual win condition**: Capital conquest (capture another player's starting territory to eliminate them) OR territory control threshold (claim X% of the globe). Both are always valid strategies simultaneously.

---

## Player Motivation Profile

### Primary Psychological Needs Served

| Need | How This Game Satisfies It | Strength |
| ---- | ---- | ---- |
| **Autonomy** (freedom, meaningful choice) | Starting territory selection; strategy selection (empire-builder vs. aggressor); every route and claiming decision has alternatives | Core |
| **Competence** (mastery, skill growth) | Reading the geographic board; counter-strategy arms race; dual win condition rewards different skill sets | Core |
| **Relatedness** (connection, belonging) | Multiplayer political dynamics; implicit negotiation through positioning; the drama of being eliminated or eliminating | Supporting |

### Player Type Appeal (Bartle Taxonomy)

- [x] **Achievers** (goal completion, collection, progression) — How: Empire growth is visually tracked; territory count and % are measurable progress; win conditions are concrete
- [x] **Explorers** (discovery, understanding systems, finding secrets) — How: Real-world geography creates genuine discovery ("I didn't know the Carpathians form this defensive corridor"); emergent strategy from real terrain
- [ ] **Socializers** (relationships, cooperation, community) — How: Multiplayer political dynamics; cooperative play is explicitly supported
- [x] **Killers/Competitors** (domination, PvP, leaderboards) — How: Capital conquest win condition; elimination of opponents; PvP is a first-class play style

### Flow State Design

- **Onboarding curve**: Starting territory selection is the first meaningful choice — a natural tutorial moment ("pick your position on the globe"). Three units + Town Hall gives an immediately clear starting state. The confirmation modal for neutral territory entry teaches the claiming mechanic on first encounter.
- **Difficulty scaling**: More claimed territories = more borders to monitor; opponent presence changes pass-through calculations; late-game requires managing a geographically complex empire.
- **Feedback clarity**: Territory saturation system provides constant visual read of empire health. Ownership changes are visually immediate — no need to read numbers.
- **Recovery from failure**: Territory loss reverts to neutral (claimable again). Elimination only occurs through capital capture, not territory loss alone. Players who lose ground still have a path back.

---

## Core Loop

### Moment-to-Moment (30 seconds)

Select a unit or unit group → order it along a route across the geography grid → units
move in real time while both players act simultaneously → territorial presence is
evaluated continuously as units arrive. The satisfaction is in *choosing where to commit
forces* — the geography as a strategic puzzle. Does the path go through a bottleneck?
Will your opponent react before you arrive? Does deploying this group expose your flank?

Feel: Deliberate and positional. A slow-burn RTS — strategic positioning and timing beat
reflexes. Every deployment decision carries weight.

### Short-Term (5-15 minutes)

A complete claiming cycle: push units into neutral territory → presence threshold triggers
claiming evaluation → choose Claim or Pass Through → if claiming, ensure 1 unit stays →
reassess the now-stretched position. The core tension at this scale is **depth vs. breadth**: push further and risk
overextension, or pull back and consolidate? This is the Catan expansion-vs-city tradeoff
compressed into minutes.

### Session-Level (60-180 minutes)

A full match opens with starting territory selection — a strategic opening move (near
another player signals aggression; far away signals empire-building). Mid-game: a
geographic cluster grows; opponents become visible threats; the player commits to a
strategy (target a capital, or build toward % control). End-game: either the territory
threshold is crossed, a capital is taken, or the player falls to someone who executed
better.

Natural stopping point: match conclusion. Reason to return: the outcome creates a
rematch desire; the "what if I'd started here instead?" question.

### Long-Term Progression

**Within Tier 2 (multiplayer)**: Skill mastery — understanding which geographic starting
positions are strongest, which pass-through routes are most useful, how to read opponent
intent from unit positioning.

**Across tiers**: As real-world geography is added (Tier 3), strategic depth expands
dramatically — players learn the strategic value of real Earth terrain, making every
session feel like learning something true about the world.

**Campaign mode (solo)**: Scripted scenarios teach the strategy layer progressively —
specific starting position, specific objectives, opponent behavior tuned to introduce
one new mechanic at a time.

### Retention Hooks

- **Curiosity**: "What if I'd started in the Iberian Peninsula instead of Scandinavia?"
- **Investment**: The empire that grew for 90 minutes belongs to the player emotionally — losing it is a reason to rematch
- **Social**: Multiplayer sessions with known players create ongoing rivalries and alliances
- **Mastery**: The real-world geography layer creates an expanding skill ceiling — players who know Earth's terrain well have real advantages

---

## Game Pillars

### Pillar 1: Geography Is Strategy
The real-world shape of territories, coastlines, mountain ranges, and chokepoints is
not decoration — it *is* the game board. Every design choice should ask: "Does this
make geography matter more?"

*Design test*: If we're deciding between a flat open grid vs. one shaped by the actual
Nile Delta geography, this pillar says we choose the shaped grid, always. If a real-world
feature creates an inconvenient chokepoint (e.g., the Strait of Hormuz becomes a single-tile
bottleneck), this pillar says we keep the geography and rebalance around it — we do not
redraw the map.

### Pillar 2: Every Strategic Move Has Weight
No filler strategic actions. Moving units into a new territory, crossing a border,
claiming land — each is a committed decision with consequences. Routine maintenance and
consolidation may be lightweight or automated. The pillar protects strategic decisions
from being trivialized, not every click.

*Design test*: If we're considering auto-pathing that removes route decisions, reject
it — the path is the choice. If we're considering auto-managing a stable back-territory
that the player has already developed, allow it.

### Pillar 3: Patience Is Rewarded, Aggression Is Viable
Long-game planning is a legitimate and powerful strategy. Neither rushing nor turtling
should dominate. Both failure modes break the patient-architect fantasy.

*Design test*: If rushing is always better, rebalance until building is a real option.
If turtling is always better, rebalance until aggression has a path to victory. A
meta where only one strategy works is a balance failure regardless of which strategy it is.

### Pillar 4: Legible Complexity
The depth of the strategy should reveal itself gradually. Never hide information players
need; always reward players who understand it deeply.

*Design test*: A player who has never seen the game should identify from a screenshot:
(a) which territories are theirs, (b) which territory is contested, (c) which border is
most threatened. If they can't, the visual language has failed.

### Pillar 5: Ownership Feels Real
Claimed territories should feel *yours* — named, developed, defended. The emotional
reward of territory ownership is the core fantasy. Players should feel loss when a
territory is taken, pride when it's held.

*Design test*: If we're deciding how much feedback to give when a territory reverts to
neutral, make it hurt. If adding a mechanic reduces the emotional weight of ownership,
it fails this pillar.

### Anti-Pillars (What This Game Is NOT)

- **NOT a twitch game**: Fast reflexes are not a path to victory. Reaction speed doesn't beat preparation. Protects Pillars 2 and 3.
- **NOT a single-dominant-strategy game**: We will not balance toward one winning build order or one meta strategy. The strategic space must stay alive. Protects Pillar 3.
- **NOT narrative-first**: Story exists in campaign mode, but the *game* communicates through systems, not cutscenes. Protects Pillar 4.
- **NOT a grind**: No mechanic should feel like obligatory busywork. Every system serves strategic depth or is cut. Protects Pillar 2.
- **NOT infinite**: A match has a winner. Sessions end. The campaign has goals. Open-ended sandbox is explicitly out of scope.
- **NOT a historical simulation**: Real geography is the board; history is not the script. Starting positions are not determined by what happened — they're chosen strategically. Prevents "Romans must start in Italy" arguments.

---

## Inspiration and References

| Reference | What We Take From It | What We Do Differently | Why It Matters |
| ---- | ---- | ---- | ---- |
| **Risk / Warzone** | Territory control, long-game patience, simple rules with deep emergent play | Real Earth geography (not abstract), no dice — skill over randomness, army-scale units | Proves the territory-control fantasy works digitally; millions of players |
| **Civilization VI** | Empire building, fog of war, win conditions that support multiple strategies | Real-time unit movement (not turn-based), geography-first rather than civilization-first, shorter session target | Proves strategic empire games have a large audience |
| **StarCraft II** | Counter-strategy arms race, unit scale, faction-distinct armies, precise positioning | Expansion and territory as primary verb (not production and combat), real Earth map | Proves tactical precision is satisfying at army scale |
| **Settlers of Catan** | Resource-to-expansion tradeoffs, territorial positioning tradeoffs, the "where do I expand" tension | Digital, no dice, army-scale conflict, real world map | Proves expansion-first strategy works as a social game |
| **Age of Empires II** | Building + units coexisting, territory development, historical aesthetic as backdrop | Globe scale, real geography as strategy, not historical fidelity | Proves the historical-map aesthetic creates emotional investment |

**Non-game inspirations**:
- Historical atlases (National Geographic, Times World Atlas) — the visual language of the Carved Empire aesthetic
- Risk board game physical object — the tactile satisfaction of a game piece that represents something real
- EmpireCities (JDix90, GitHub) — the ed-globe 3D globe rendering style that inspired the world view

---

## Target Player Profile

| Attribute | Detail |
| ---- | ---- |
| **Age range** | 20-40 |
| **Gaming experience** | Mid-core to hardcore strategy players |
| **Time availability** | 1-3 hour sessions; strategy players commit to longer sessions |
| **Platform preference** | Web browser (accessible without install), eventually mobile |
| **Current games they play** | Risk/Warzone, Civilization VI, StarCraft II (or watched), Settlers of Catan |
| **What they're looking for** | Strategic depth that rewards patience; the missing game that plays Risk on Earth with real mechanics |
| **What would turn them away** | Randomness over strategy, grinding, purely reflex-based play, complex UIs without payoff |

---

## Technical Considerations

| Consideration | Assessment |
| ---- | ---- |
| **Engine** | Godot 4.6 — Compatibility renderer mandatory (required for Web + mobile export; Forward+ does NOT export to web) |
| **Key Technical Challenges** | Real-world geography data pipeline (HIGH RISK); geography-conforming grid generation (HIGH RISK); online multiplayer via WebSocket/WebRTC in Godot (HIGH RISK); 3D globe on mobile GPU budget (MEDIUM-HIGH) |
| **Art Style** | 3D stylized — Carved Empire (physical atlas aesthetic, tactile textures, historical cartography palette) |
| **Art Pipeline Complexity** | High — custom 3D terrain, shader-based territory saturation system, two-scale asset consistency (globe + territory zoom) |
| **Audio Needs** | Moderate — ambient world sound, unit movement feedback, territory claiming events |
| **Networking** | Client-Server (online 2-4 player); ENet does NOT work in Web export — must use WebSocket or WebRTC peers |
| **Content Volume** | ~200 real-world territories (Tier 3+); Tier 1/2 uses 5-20 simplified territories; campaign: TBD |
| **Procedural Systems** | Geography-conforming grid generation (the single highest-risk technical unknown) |

**Critical engine flag**: The Compatibility renderer has a more limited shader feature set than Forward+. Every shader, effect, and lighting decision must be validated against Compatibility from day one. Do not prototype visual effects in Forward+ and assume they'll port.

---

## Risks and Open Questions

### Design Risks
- Army-scale units (50+) on a grid may create unintended micro-management despite the "no twitch" pillar; group movement mechanics need careful design
- Dual win condition (capital conquest OR territory %) may create dominant strategy exploitation; both paths must be balanced to remain viable
- Real-world geography may create unfair starting positions (island nations are naturally defensive; landlocked territories may be harder to expand from) — embrace asymmetry rather than fighting it
- Pass-through mechanics may be abused as scout spam with throwaway units

### Technical Risks
- **Real-world geography data pipeline (HIGH)**: Acquiring, projecting, simplifying, and rendering GeoJSON/shapefile territory data onto a 3D sphere has no off-the-shelf Godot solution — estimated 6-12 weeks minimum for someone experienced
- **Geography-conforming grid (HIGH)**: Constrained grid generation that follows terrain contours and aligns at territory borders is a research-grade computational geometry problem; could consume the entire Tier 1 budget by itself if attempted too early
- **Online multiplayer on Web (HIGH)**: WebSocket/WebRTC multiplayer in Godot 4 on Web is fragile and underdocumented; first spike should validate two browser tabs synchronizing state before any multiplayer milestone is committed
- **Compatibility renderer limits**: The saturation shader, terrain textures, and grid overlay effects must all work in Godot's Compatibility renderer (no compute shaders, limited overdraw budget)
- **iOS platform prerequisites**: Requires macOS, Apple Developer account ($99/year), Xcode toolchain, code signing — treat as a separate 2-week milestone when iOS support is added

### Market Risks
- No existing game occupies this exact niche — validates the gap but means no proven comparable audience size
- Long session lengths (60-180 min) may limit mobile adoption; mobile players expect 15-20 min sessions
- Online multiplayer requires ongoing server/relay infrastructure cost post-launch

### Scope Risks
- The geography pipeline and the multiplayer system are both individually large enough to consume a full development budget; sequencing these carefully is critical
- "Months" timeline for Tier 2 (multiplayer prototype) was assessed as UNREALISTIC by both Technical Director and Producer; extended to honest 18-36 month total timeline
- Three platform targets (Web + iOS + Android) = three test matrices and three store/cert requirements; defer mobile until Tier 3 is confirmed viable on Web

### Open Questions
- Can a geography-conforming grid be generated in Godot 4.6 at acceptable runtime or bake-time cost? *(Prototype this first — it is the highest-risk unknown)*
- Does unit movement on a geography-conforming non-regular grid feel good to play? *(Validate via Tier 1 prototype with simplified grid before investing in real geo)*
- What is the online multiplayer hosting cost model? P2P relay (Godot's built-in), self-hosted relay, or third-party service (Nakama, PlayFab)?
- What happens when a claimed territory has no valid grid path to the player's other territories — is disconnected empire a valid state?
- How are army-scale units (50+) displayed in the globe view vs. territory view without visual clutter?
- In real-time simultaneous play, how does territory entry work without a confirmation modal — does a unit cross the border automatically and claiming evaluates passively, or is there a non-blocking UI prompt?
- What prevents both players from ordering units to the same neutral territory simultaneously and creating race conditions in claiming evaluation — does the system need a tie-breaking or priority rule?

---

## MVP Definition

**True MVP (Tier 1 — Loop Validation)**

**Core hypothesis**: *Players find real-time simultaneous movement of units along a geography-conforming grid and claiming territories to be strategically satisfying in a 30-90 minute online session.*

**Required for MVP**:
1. One playable map (5 territories, simplified non-real-geography grid)
2. Online real-time 2-player play via WebSocket (both players act simultaneously from separate browsers)
3. 3 units + 1 Town Hall per player starting state
4. Full claiming mechanic (passive territory entry, Claim vs. Pass Through, 1-unit occupation rule, revert to neutral)
5. Both win conditions (capital conquest + territory %)
6. Web browser export (Godot Compatibility renderer)

> **Tier 1 spike requirement (blocking)**: Before any gameplay implementation, run a 1–2 week WebSocket prototype validating that two browser tabs can synchronize game state in Godot 4.6 Web export. If this spike fails, the model must be reconsidered (shared-local or simultaneous-turn play).

**Explicitly NOT in MVP**:
- Real-world geography data or 3D globe
- 3–4 player online sessions (Tier 2 adds additional players and full lobby/session management)
- Army-scale units (start with 3 units, scale up after loop is proven)
- Mobile export
- Campaign mode
- Carved Empire art (placeholder visuals are sufficient to test the loop)

### Scope Tiers

| Tier | Content | Features | Honest Timeline |
| ---- | ---- | ---- | ---- |
| **Tier 1 — Loop Validation** | 5 simplified territories | Online real-time 2P (WebSocket), 3 units, claiming, Town Hall, dual win, web | 4–6 months (WebSocket spike required first) |
| **Tier 2 — Multiplayer MVP** | Simplified globe (stylized, not real geo) | Online 2–4P, full lobby + session management, web | +4–6 months |
| **Tier 3 — Real Geography** | Real-world territory data, geography-conforming grid | Globe rendering, terrain grid, territory entry view, mobile | +6-12 months |
| **Tier 4 — Full Vision** | All territories, both modes, army-scale, Carved Empire visuals | Campaign + multiplayer, iOS + Android + web, balance, polish | 18-36 months total (solo part-time) |

**Recommended sequence**: Ship Tier 1 publicly (itch.io, free) before beginning Tier 2 networking work. Real player feedback before building multiplayer prevents building the wrong multiplayer game.

**Critical pre-Tier-2 spike**: Before committing to Tier 2, run a 1-2 week WebSocket/WebRTC prototype in Godot 4.6 Web export. If two browser tabs cannot synchronize a single integer within that timeframe, the networking scope must be reconsidered.

---

## Next Steps

- [ ] Run `/setup-engine` to configure Godot 4.6 in technical-preferences.md and populate version-aware reference docs
- [ ] Run `/art-bible` to create the visual identity specification — ground the Carved Empire direction in production-ready asset standards before writing any GDDs
- [ ] Run `/design-review design/gdd/game-concept.md` to validate concept completeness
- [ ] Run `/map-systems` to decompose the concept into individual systems with dependencies
- [ ] Author per-system GDDs with `/design-system` — in dependency order from the systems index
- [ ] Run `/create-architecture` to produce the master architecture blueprint
- [ ] Run `/architecture-decision` × N — one per decision in the Required ADR list
- [ ] Run `/gate-check` to validate readiness before committing to production
- [ ] Run `/prototype territory-grid` — validate that the grid system and unit movement feel good *before* adding multiplayer or real geography
- [ ] Run `/playtest-report` after the Tier 1 prototype to validate the core hypothesis
- [ ] Run `/sprint-plan new` to plan the first sprint once the prototype validates
