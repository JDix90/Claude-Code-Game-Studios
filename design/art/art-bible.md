# Art Bible — Empire Globe

*Created: 2026-04-27*
*Status: Approved (revised)*

> **Art Director Review (AD-ART-BIBLE)**: REVISED 2026-04-27 — five concerns surfaced, all five fixes applied (colorblind pattern grammar exception, painted-lead edge-highlight clarification, pattern overlay atlas accounting, pigment-provenance column rename, Godot 4.6 WorldEnvironment lerp verification flag).

> **Game**: Empire Globe — territory-control grand strategy + RTS hybrid played on a real 3D globe
> **Visual Identity Anchor**: Carved Empire
> **Engine**: Godot 4.6 (Compatibility renderer, mandatory for Web/mobile export)
> **Platform**: Web browser (primary), iOS + Android (Tier 3+, deferred)

---

## 1. Visual Identity Statement

> "The globe is a physical artifact — tactile, textured, and built by hands — not a simulation."

### Supporting Principles

**1. Earned Color** — *Pillar 5: Ownership Feels Real*

The right to display full faction color is granted only by secured ownership — never assumed, never decorative. A territory shifts through three color states: secured (full faction saturation), contested (desaturated toward grey-brown), and neutral (unbleached linen). Faction pigment is not ambient background color — it is a signal state read against a muted world. The eye is trained to read a fully saturated vermilion province as a hard fact: that land is held. When contest drains the color, something is at risk.

- **Design test**: When it is ambiguous whether a territory state change warrants a color shift, this principle says choose the desaturated or linen state — color must be earned back, never gifted by default.
- **Production note**: This principle directly governs every territory shader pass and resolves disputes about whether transitional or preview states should flash faction color — they must not.

**2. Geography Has Grain** — *Pillar 1: Geography Is Strategy*

Every terrain type must be identifiable by its surface material and texture alone, with no dependency on icon overlays, labels, or UI callouts. Parchment-warm lowlands, cool stone-blue mountains, rich teal shallows, deep navy ocean — these are material distinctions, not paint jobs. A player who has never seen the legend panel should be able to read the board's terrain structure from ten seconds of looking at the globe. Grain means height, roughness, and material response to light must differ meaningfully between terrain categories.

- **Design test**: When it is ambiguous whether terrain differentiation is sufficient, this principle says choose more material grain over more color contrast — texture carries the meaning, hue reinforces it.
- **Production note**: Gates every terrain tileset and biome shader decision. If a terrain type reads correctly at globe zoom-out without its label, it passes; if it requires a label to be understood, it is not finished.

**3. Committed Weight** — *Pillar 2: Every Strategic Move Has Weight*

Every post-confirmation game element — unit tokens, territorial borders, occupation markers — must be rendered with full physical mass and material presence; no ghost states, no thin lines, no translucent suggestion. Weight is a commitment signal. When a player commits a unit or claims a border, the visual language must confirm that something real and irreversible has happened in the world. Chunky unit tokens sit on the globe surface with visible base mass. Borders are carved, not drawn. The vocabulary of "not yet decided" (UI preview, hover) must be clearly distinguished from "decided" (post-confirmation), expressed through weight and material solidity, not color alone.

- **Design test**: When it is ambiguous whether a game-state element should feel tentative or certain, this principle says choose full mass and solidity — hesitation reads as a UI state, not a game-state.
- **Production note**: First check on any unit or border asset review. Directly overrules any motion toward thin-bordered, low-opacity, or wire-frame presentation of confirmed game elements.

### What This Rule Resolves (Off-Limits)

The locked rule places every major aesthetic temptation on the wrong side of a clear line. The following directions are explicitly forbidden:

- **Photorealistic globe / Google Earth aesthetic** — Photorealism produces a simulation, not an artifact. Satellite-accurate terrain, atmospheric scattering, and geographic data fidelity read as a neutral technical product, not a board built by human hands. The game's tension and ownership language cannot be layered on a map that already feels complete without players.
- **Sci-fi or holographic minimalism** — Glowing neon overlays, data-visualization grids, and translucent interface planes are the visual language of surveillance and abstraction. They remove material weight entirely and push the globe toward a command-console aesthetic, which directly contradicts the tactile, handcrafted artifact identity.
- **Civ-style stylized cartoon historical** — The Civilization franchise's warm exaggeration (cartoonish unit figures, painterly but whimsical terrain, pop-color faction branding) achieves a different emotional register: approachable, encyclopedic, almost toy-like. Empire Globe's stakes require a grittier material vocabulary — the globe should feel like something you could pick up, not something in a museum diorama.
- **Flat low-poly abstraction** — Hard-faceted low-poly and flat-shaded territory blocks remove terrain grain entirely. Without grain, *Geography Has Grain* collapses — terrain types become arbitrary color fields, and the visual distinction between a mountain pass and a coastal plain disappears. Flat abstraction also strips the weight from unit tokens by making them indistinguishable from the surface.
- **Soft painterly watercolor / impressionist atlas** — A tempting adjacency given the historical atlas reference pool. Soft-edge painterly styles diffuse the material specificity the locked rule demands. An artifact is precise and deliberate in its construction; watercolor implies approximation. The atlas inspiration should inform color palette and typography, not rendering technique.
- **Procedural noise terrain with no hand-art intention** — Auto-generated heightmap terrain with raw noise shading reads as technical output. The "built by hands" half of the rule requires that every terrain surface shows evidence of a human shaping decision — even where procedural systems generate the underlying geography, the visual treatment must look authored.

### Principle Interaction Map (Pre-Decided Rulings)

When **Earned Color** and **Geography Has Grain** tension against each other — most commonly when a contested territory's desaturated grey-brown threatens to wash out terrain legibility — *Geography Has Grain* takes precedence at the material level, and *Earned Color* takes precedence at the overlay level. The ruling: terrain texture and roughness remain fully legible regardless of saturation state. The contest desaturation is applied to the faction color channel, not to the terrain material itself. A contested mountain still reads as stone; it simply carries no faction pigment. **Production implication**: asset pipeline must keep terrain grain embedded in geometry and surface normal data, not in albedo hue, so the saturation system operates independently without erasing terrain identity.

When **Committed Weight** tensions against **Earned Color** — most commonly when a fully secured territory needs a confirmation animation or a new capture event — *Committed Weight* wins the shape and mass decision while *Earned Color* wins the pigment decision. The ruling: a border or unit token never becomes thin, ghost-like, or translucent to signal a state change, even if that change involves color. State transitions are expressed by color shift or brief material surface change (a brief emboss pulse, a carved-in edge darkening), never by reducing physical form. **Production implication**: capture VFX and animation must add material energy to a solid form, never dissolve it into a suggestion and rebuild it.

---

## 2. Mood & Atmosphere

### Globe Overview

The player should feel like a general surveying a campaign map spread across a table — calm authority over a world of latent possibility.

- **Lighting character**: Warm-neutral, ~5500K. Soft directional light from upper-left at ~45° elevation, simulating indirect afternoon daylight through a high window. Low contrast overall; no harsh shadows. The globe reads as a three-dimensional object lit from a consistent, real-world source.
- **Atmospheric descriptors**: Surveyed, unhurried, weighty, legible.
- **Energy level**: Contemplative.
- **Carrier element**: The slow, user-controlled rotation of the globe — the tactile sense that the player is physically turning a relief model in their hands, revealing coastlines and mountain ridges as the surface sweeps through light.
- **Distinguishing rule**: Globe Overview must be the most tonally neutral state in the game; any increase in saturation, contrast, or sound-responsive pulse is a signal that a more urgent state has been entered.

### Territory Entry

The player should feel the transition from abstract command to tangible investment — the world gaining detail and consequence the closer they look.

- **Lighting character**: Warm-neutral, held consistent with Globe Overview to signal continuity, but contrast raised one step to medium. The active territory receives a subtle, raking directional fill from the same upper-left source that now catches surface grain and border relief more sharply.
- **Atmospheric descriptors**: Close, deliberate, textured, taut.
- **Energy level**: Measured.
- **Carrier element**: The surface grain of the active territory — parchment lowland fiber, stone-blue mountain facets, or teal shallowness — brought fully into resolution as the camera settles, confirming that geography has grain even at the individual territory level.
- **Distinguishing rule**: Territory Entry must show more surface texture detail and a tighter lighting cone than Globe Overview; bordering territories must remain legible but fall one step softer in contrast to establish a clear focal hierarchy between the active territory and its neighbors.

### Claiming a Neutral Territory

The player should feel the satisfying, irreversible click of a decision made — the world acknowledging that this ground now belongs to them.

- **Lighting character**: Warm, ~4000K on the claimed territory at the moment of confirmation. A brief directional light swell — not a flash or glow, but the quality of light shifting the way sunlight does when a cloud moves — passes over the territory as faction color floods from its borders inward. Returns to warm-neutral immediately after.
- **Atmospheric descriptors**: Decisive, resonant, grounded, earned.
- **Energy level**: Measured, with a single moment of triumph at the confirmation beat.
- **Carrier element**: The color-fill animation — faction color saturating inward from the territory's carved border edges as though ink is being pressed into relief. The fill must read as physical staining, not digital overlay.
- **Distinguishing rule**: The claiming moment must be the only state in which faction color appears to actively spread across a surface; all other states present color as an existing, stable material property. This motion is the visual signature of ownership being established.

### Defending Under Threat

The player should feel the pressure of an approaching force — awareness without panic, a commander reading the board as danger closes in.

- **Lighting character**: Cool-neutral, ~6500K. Contrast raised to high on the threatened territory and the border it shares with the encroaching force. The cool shift is subtle but directional — it reads as a change in atmospheric quality, not a tint. Uncontested territories of the same player retain warm-neutral temperature to preserve the contrast between safe and threatened ground.
- **Atmospheric descriptors**: Vigilant, pressured, stark, contested.
- **Energy level**: Tense.
- **Carrier element**: The contested border shared with the approaching force — rendered in desaturated grey-brown per *Earned Color* — functions as the primary tension signal. As threat intensifies, that border's carved relief remains fully committed in weight; desaturation is the danger signal, never ghosting or thinning.
- **Distinguishing rule**: The only non-victory state in which the player's own secured territories (warm, fully saturated) are held in direct visual contrast with actively desaturated contested borders within the same viewport. This warm-vs-cool, saturated-vs-grey tension is its identifying signature.

### Capital Conquest Imminent

The player should feel the world narrowing to a single point — either the dread of their own capital slipping away or the fierce focus of breaking an opponent's last stronghold.

- **Lighting character**: Cool, ~7000K, concentrated on the capital territory. Contrast at maximum. The directional source tightens its angle, making the capital's topographic relief — the carved marker denoting it as a seat of power — cast sharper, longer shadows. All other territories in the viewport dim by approximately one stop.
- **Atmospheric descriptors**: Inevitable, fierce, harrowing, singular.
- **Energy level**: Urgent.
- **Carrier element**: The capital territory marker — a physically heavier carved element than a standard territory center — held in the sharpest pool of light in the scene. Whether the player is losing or conquering, the eye is locked there. The lighting does not change based on which player's capital it is; the drama is purely spatial and tonal.
- **Distinguishing rule**: The only state in which non-active territories are actively darkened to diminish their visual priority; every other state treats all visible territories as informationally equal participants in the scene.

### Victory Screen

The player should feel the settled, expansive warmth of having shaped the world — not celebration for its own sake, but the quiet pride of completed conquest.

- **Lighting character**: Warm, ~3500K — the warmest state in the game. Soft, wide, omnidirectional fill with low contrast, as though the globe is illuminated by warm candlelight from all sides. The player's faction color, now covering the majority or entirety of the board, saturates fully under this warm fill, making *Earned Color* its most legible expression.
- **Atmospheric descriptors**: Expansive, warm, settled, sovereign.
- **Energy level**: Triumphant.
- **Carrier element**: The globe at rest — no longer rotating under player input, held at an angle that displays the greatest extent of the winning faction's territory in full saturation under the warm light. The stillness is intentional; the world has stopped turning because the campaign is over.
- **Distinguishing rule**: The only state in which the globe is held at a fixed angle without player-input rotation AND in which warm color temperature applies to the full scene rather than a single focal territory; this combination of stillness and warmth must be unrepeatable in any active game state.

### Main Menu / Title Screen

The player should feel the weight of the world before they touch it — a sense of scale and craft that makes them want to reach in and begin.

- **Lighting character**: Warm-neutral, ~5000K. Contrast at low-medium. A slow, automated rotation — imperceptibly slow, more drift than spin — moves the globe through a consistent directional source from upper-left. The light catches terrain relief on the day side; the terminator line (the boundary between lit and unlit globe surface) is soft, not sharp, reinforcing the artifact-not-simulation aesthetic.
- **Atmospheric descriptors**: Monumental, inviting, handcrafted, still.
- **Energy level**: Contemplative.
- **Carrier element**: The terminator line drifting across the globe surface — the slow reveal of terrain texture passing from shadow into warm light. It communicates that the globe is a three-dimensional physical object, that geography has depth and grain, and that time and patience are the game's native idiom.
- **Distinguishing rule**: The only state featuring the soft terminator line and automated drift rotation; once a player enters the game, all globe rotation is player-driven and the terminator is removed or held static, so that the transition from menu to game is legible as a shift from observation to agency.

---

## 3. Shape Language

### Unit Token Silhouettes

**Shape principle.** Every unit token is a squat, broad-shouldered figure — low center of gravity, wide stance, visible mass pressing into the globe surface. No element of the silhouette tapers to a delicate point; everything terminates in a flat base, a rounded cap, or a blunt facet. At thumbnail size (the zoom level at which a player scans the full globe to read a strategic situation) the token must resolve into a single readable shape-blob, not a collection of fine parts.

The distinguishing trait between unit types is **silhouette aspect ratio and dominant protrusion**. Infantry tokens are compact vertical columns, slightly wider than they are tall when counted from base to helmet dome. Cavalry tokens carry a single horizontal thrust — a charge-wedge shape that breaks the column profile entirely. Artillery tokens carry mass low and wide, with a single heavy horizontal barrel that anchors the read. Each faction does not change the silhouette grammar; it changes only the surface material and color state. A vermilion infantry token and a cobalt infantry token read as the same unit type at distance — faction identity is a texture-and-color layer on top of a universal shape.

- **Emotional read**: Squat, weighted figures communicate that units are *pieces* — game pieces with physical substance, not icons or markers. The player is moving something that has presence on the board, not pinning a flag to a map.
- **Design test**: If a proposed unit token silhouette reads as a vertical spike or thin-stemmed marker from globe-zoom thumbnail distance, it fails. Test by exporting a screenshot at full globe zoom and shrinking it to 25% — the token must still read as a unit, not disappear into terrain grain.
- **Pillar connection**: Pillar 1 (Geography Is Strategy) — units must not visually compete with terrain grain at globe zoom. Mass and shadow do the separation work; no glow or outline required.

### Territory and Border Geometry

**Shape principle.** Territory borders are **incised channels** — carved into the globe surface with consistent groove width and a V-profile cross-section. The incision line follows real-world geography: a border running through a mountain range steps and angles with the terrain contour; a coastal border traces the actual shoreline before terminating at the sea edge. The groove does not smooth these irregularities; it commits to them. No territory border is ever a smooth spline that ignores underlying geography. Where the grid bends around a peninsula, the border bends with it — never averaging the coast into a straight chord.

At the micro level: groove walls are **steep** (not sloped or softened); the groove **floor is flat and slightly darker** than surrounding surface material. Borders read as physically cut, not painted or projected.

- **Emotional read**: Steep groove walls communicate decisiveness. Borders carry conviction even when the political situation is contested — the visual language always commits.
- **Design test**: If a contested border is proposed with a softer or thinner groove than a secured border to communicate uncertainty, reject it. Committed Weight overrides. Uncertainty is communicated by interior color desaturation, never by border geometry weakening.
- **Pillar connection**: Pillar 5 (Ownership Feels Real) — claiming a territory carves a groove in the world. Pillar 3 (Patience Is Rewarded, Aggression Is Viable) — sharp geometry keeps the shape channel stable so color carries all state change cleanly.

### Terrain and Environment Geometry

**Shape principle.** The globe surface is organized around a **primary organic register with discrete angular interruptions**. The dominant vocabulary — ocean surfaces, lowland plains, rolling grassland, river deltas — is convex and continuous, built from gentle compound curves that read as a hand-formed surface. These areas carry grain through material and texture variation (rougher weave for steppe, smoother press for coastline, pocked surface for desert) but **not** through angular faceting.

The angular register is reserved for specific, semantically significant features: **mountain ridgelines** (hard faceted faces that catch directional light), **capital markers** (architecturally composed flat-topped rectilinear solids), and the **incised border channels** themselves.

The rule of thumb: **angular geometry signals human decision or geological force** — something that interrupted the organic flow. **Organic geometry signals the world that predated the players**. Players carve into the world; they do not generate it.

- **Emotional read**: An organic globe with sharp angular interruptions creates a hierarchy without icons — the eye finds the angular elements first because they are exceptional against the organic field.
- **Design test**: If a terrain feature is proposed as angular-faceted but does not represent a mountain, capital marker, or carved border, question whether the choice is motivated. Flat-poly rolling hills fail — they borrow the angular vocabulary from the wrong register. Use texture and normal maps to carry surface grain, not faceting (especially under the Compatibility renderer's polygon limits).
- **Pillar connection**: Pillar 4 (Legible Complexity) — organic terrain carries information through material variation, not shape variety, freeing the angular register to serve as a pure signal layer for strategic information.

### UI Shape Grammar

**Shape principle.** The UI is a **distinct administrative overlay** — it does not pretend to be carved into the globe surface, but it is built from the same material culture. Panels, borders, and containers use a single-pixel ruled line at their edges (not rounded, not shadowed, not beveled), drawn in dark ink on a warm linen ground. This is the War Room visual language: austere, columnar, designed for legibility under pressure, as if printed on a situation report. The UI does not float as a transparent HUD, nor does it dissolve into the globe geometry. It occupies its own visual plane — clearly in front of the world, clearly made of paper and ruled lines, not glass or light.

**Iconography** within the UI follows the same ruled discipline: icons are constructed from a small set of strokes — horizontal, vertical, and 45° diagonal only. No circular arcs in iconography. Circles are permitted only for unit count badges and territory health indicators, where the shape is semantically motivated as a container for a number. **Buttons** carry a flat face with a thin outer rule and no gradient; their pressed state is a slightly inset face on the same ruled border, not a color glow or scale change.

The shape grammar resolves the artifact-vs-overlay question: **the globe is the artifact world; the UI is the staff officer's desk that the player consults while looking at the globe**. Both are physical objects. They coexist without pretending to be the same object. A war room is a table with a globe on it AND a wall covered in ruled reports.

- **Emotional read**: Austere ruled-line UI communicates authority and seriousness without theatricality — the information is exact and consequential, not decorated.
- **Design test**: If a proposed UI panel uses rounded corners, drop shadows, or gradient fills, it fails. If accessibility requires larger touch targets, achieve it through hit-area padding, not corner radius. If a UI element's shape begins to echo the organic globe surface (a curved tooltip, a beveled panel edge), it blurs the plane separation and must be redrawn with ruled geometry.
- **Pillar connection**: Pillar 2 (Every Strategic Move Has Weight) — the ruled-line UI communicates that every piece of information it displays was produced by a deliberate system. The UI reports reality; the globe shows it.

### Hero Shapes vs. Supporting Shapes

**Hero shapes** are the shapes that demand a decision:

1. **Capital markers** — squat rectilinear solids with a flat-topped profile and the full angular vocabulary of the interrupted-geography register. The only architecturally composed structure on the globe surface. Primary heroes.
2. **Contested borders** — when rendered in desaturated groove-contrast against a linen neutral neighbor, the carved channel itself becomes a fault line the player scans. Linear heroes.
3. **Unit tokens** at any zoom level where they resolve above terrain grain — chunky, shadow-casting, faction-tinted when secured, grey-brown when not yet committed. Tertiary heroes.

**Supporting shapes** are everything the globe is made of before players arrive — organic terrain surface, neutral linen territories, uncontested borders between two secured same-faction territories, and ambient ocean texture. They must carry enough richness to communicate the globe is a real physical object, but never draw the eye from the hero layer. **At globe zoom, supporting shapes resolve into material grain, not distinct readable silhouettes** — a mountain range is a texture-and-lighting event, not individual spiky peaks. Individual mountain facet geometry becomes legible only at territory-entry zoom.

**Visual priority order** when elements compete for the same screen area:
1. Capital markers
2. Contested borders
3. Unit tokens
4. Secured border grooves
5. Terrain grain

Any composition or asset that reverses this order — terrain grain outcompeting a unit token, ambient ocean outcompeting a contested border — must be revised until the hierarchy is restored.

---

## 4. Color System

### Faction Palette

Faction colors derive from historical cartography, military ordnance surveys, and diplomatic heraldry — pigments that mapmakers and chancery scribes had access to and that readers of illuminated atlases would recognize as authoritative. Each color exists in three states: **secured** (full pigment weight), **contested** (desaturated grey-brown), and **neutral linen** (unclaimed, no faction color).

| # | Faction | Secured Hex | Contested Hex | Pigment Provenance (palette origin only) | Adjacency Warnings |
|---|---|---|---|---|---|
| 1 | Vermilion | `#C0392B` | `#7A6A65` | Vermilion cinnabar — imperial Chinese maps and British Ordnance Survey overprints; signals sovereign authority | DO NOT start adjacent to **Viridian** (deuteranopia fail) or **Ochre Gold** (low luminance contrast) |
| 2 | Cobalt | `#2C5F8A` | `#6B7278` | Prussian blue / smalt — French cartographic schools and Admiralty sea charts; reliable navigational authority | Highest contrast against Ochre Gold — pair as visual anchor in starting layouts |
| 3 | Viridian | `#2D6E5E` | `#6A7470` | Verdigris / chrome oxide green — Habsburg military maps and Ottoman territorial claims | DO NOT start adjacent to **Vermilion** (deutan/protan fail); monitor Cobalt under tritanopia |
| 4 | Ochre Gold | `#C48B2F` | `#7D7060` | Raw sienna / yellow ochre — illuminated cartouches, Portuguese portolan charts, Austro-Hungarian administration | DO NOT start adjacent to **Vermilion** |
| 5 | Burgundy | `#7B2D42` | `#6E5F62` | Madder lake / crimson lake — Venetian diplomatic seals and Savoyard cartographic tradition | DO NOT start adjacent to **Cobalt** under tritanopia (hue separation collapses) |
| 6 | Slate | `#4A5C6B` | `#636A6E` | Payne's grey / graphite — pencil-survey underlays, Dutch sea-chart soundings; the most neutral faction by design | Monitor against Cobalt — both cool-blue; distinguish via value (Slate darker and greener) |

**Contested-state convergence is intentional.** All six contested hexes drift toward a shared warm middle grey-brown (`#6B6560`). Contested territories lose faction identity and read as disputed, ungoverned ground. The drift point is warm so it never reads as a UI element or terrain feature.

> **Pigment Provenance scope note**: The historical references in the table above describe pigment history (which mapmaking traditions used these hues, why they read as authoritative). They are NOT cultural content to be depicted in-game. Per the "Not a historical simulation" anti-pillar, do not infer Habsburg architecture from Viridian, Venetian heraldry from Burgundy, etc. Pigment provenance is art-director-facing rationale only — it does not travel into asset briefs unchanged.

### Terrain Palette

Terrain establishes the physical substrate of the globe before any faction color is applied. Materials must read as parchment, stone, mineral water — not as data visualization. All terrain colors are slightly desaturated relative to their real-world referent; the globe has aged like a physical object.

| Terrain Type | Color Name | Hex | Material Reference |
|---|---|---|---|
| Lowland / Plains | Parchment Warm | `#D4C49A` | Stretched vellum, the base tone of an uncolored map sheet; warm, slightly foxed |
| Mountain / Highland | Cool Stone Blue | `#8FA3AC` | Quarried limestone and slate in overcast light; engraved hachure shading on topographic surveys |
| Shallow Water / Coast | Rich Teal | `#4A8C8C` | Verdigris wash over coastal areas on Portuguese portolans; clearly navigable |
| Deep Ocean | Deep Navy | `#1E3A52` | Prussian blue of Admiralty depth charts; heavy, mineral, cold |
| Neutral Territory | Unbleached Linen | `#E8DFC8` | Unclaimed parchment, lighter than lowland to signal absence of ownership |
| Contested Territory | Desaturated Grey-Brown | `#6B6560` | Erased ink and re-worked vellum; visually closer to neutral than to any faction |
| Desert / Arid | Burnt Sienna Sand | `#C4956A` | Iron-oxide desert on Ottoman and Spanish colonial maps |

**Inviolable contrast rules:**
- Parchment (`#D4C49A`) and Linen (`#E8DFC8`) must remain distinct at small scales. Linen is always lighter and cooler.
- Shallow Teal (`#4A8C8C`) ↔ Deep Navy (`#1E3A52`) — coastline boundary contrast; do not darken teal or lighten navy in any lighting state.
- Desert ↔ Ochre Gold faction — when Ochre Gold controls desert terrain, the territory shader must shift the terrain base to prevent blending. Flagged as a shader edge case for the technical-artist.

### UI Palette

The War Room overlay operates in a separate visual register from the globe: flat, ruled, archival. It never competes with the globe for saturation or warmth. All UI colors derive from ink-on-linen administration.

| Role | Color Name | Hex | Usage |
|---|---|---|---|
| Ground | Linen Ground | `#F2EBD9` | Panel backgrounds, tooltips, modals — the table surface |
| Primary Text | Dark Ink | `#1C1610` | Labels, territory names, numeric values, headers — warm-undertone near-black, not cold digital black |
| Secondary Text | Faded Ink | `#6B5C48` | Supporting labels, timestamps, disabled states |
| Rule Lines | Ruled Sepia | `#B8A890` | Single-pixel dividers, panel borders, table rules |
| Critical Alert | Vermilion Ink | `#B03020` | Danger: territory lost, capital threatened — Vermilion-faction hue family but darker (ink weight) |
| Confirmation | Deep Viridian | `#1D5C4A` | Positive outcomes: territory secured, victory — Viridian-faction hue family but darker |

**Constraints:**
- Critical Alert and Confirmation share hue families with Vermilion/Viridian factions, but are used at *ink weight* so they read as administrative notation, not faction color bleeding into the UI plane.
- No gradients, glows, or drop shadows. All UI elements exist on the flat linen plane.
- When faction color appears within UI (e.g., a territory card showing ownership), use the secured hex as a small chip or rule accent — never as a background fill.

### Semantic Color Usage

| Color / State | Semantic Meaning | Production Question Resolved |
|---|---|---|
| Full-saturation faction color | Territory is held; control complete and uncontested | "How do I show ownership?" — full pigment, no ambiguity |
| Desaturated grey-brown (`#6B6560`) | Active contest; ownership in dispute | "How do I show fighting without showing whose color?" — grey-brown strips faction identity |
| Unbleached linen (`#E8DFC8`) | Neutral, unclaimed | "How do I show unclaimed land distinct from terrain?" — linen is lighter and more neutral than any terrain |
| Cool light shift (~6500–7000K) | Threat, pressure, danger | "How does the player feel under attack?" — cool temperature signals vulnerability |
| Warm light shift (~3500–4000K) | Secured, triumphant, stable | "How does the player feel in control?" — warm temperature signals authority |
| Vermilion Ink in UI (`#B03020`) | Critical alert — action required | "How does the player know this is an emergency?" — red-family ink weight, not faction color |
| Deep Viridian in UI (`#1D5C4A`) | Confirmation — action succeeded | "How does the player know this worked?" — green-family ink weight, not faction color |
| Cool Stone Blue terrain | Impassable / high-cost terrain; chokepoint | "How does the player read terrain difficulty?" — cool stone reads as hard, resistant material |
| Terrain color beneath contested wash | Geography is permanent; terrain identity survives dispute | "Does the player forget what terrain a contested territory is?" — terrain remains subtly readable beneath wash |

### Color Temperature Rules per Game State

UI ground (`#F2EBD9`) is fixed; globe lighting alone carries the temperature shift. Transitions between states must animate at a minimum of 2 seconds (global environment light lerp, never per-material override).

> **Implementation flag (Godot 4.6 knowledge gap)**: Verify `WorldEnvironment` ambient/sky light lerp behavior in Godot 4.6 Compatibility mode against current docs before building the state-transition system. This sits in the same knowledge-gap class as the Section 8 glow rework flag — both are post-LLM-cutoff and must be empirically verified.

| Game State (per Section 2) | Lighting Temp | Rule | Visual Effect |
|---|---|---|---|
| Globe Overview | ~5500K warm-neutral | Faction colors at full saturation; parchment warm | The table under good candlelight |
| Territory Entry | ~5500K warm-neutral, contrast +1 | Active territory gains raking fill; bordering territories soften | Active deliberation |
| Claiming a Neutral Territory | ~4000K (claim moment) | Brief warm sweep as faction color floods inward; returns to neutral | Decisive resonance |
| Defending Under Threat | ~6500K cool-neutral | Threatened territories cool-shift; safe territories retain warm-neutral | Pressure visible in the light |
| Capital Conquest Imminent | ~7000K cool, max contrast | Non-active territories darken one stop; capital marker spotlit | Battlefield photograph cold |
| Victory Screen | ~3500K warmest | Omnidirectional warm fill; full faction saturation | Sovereign warmth |
| Main Menu | ~5000K warm-neutral | Soft drifting terminator | Monumental stillness |

### Colorblind Safety

A 6-faction territory-control game is one of the highest-risk genres for colorblind players. Deuteranopia ~5% of male players; protanopia ~1%; tritanopia rare but addressed because of the blue-heavy palette.

**Problematic Faction Pairs**

*Deuteranopia (red-green, most common):*

| Pair | Problem | Severity |
|---|---|---|
| Vermilion ↔ Viridian | Both collapse to similar dark brownish hue | **CRITICAL** |
| Vermilion ↔ Ochre Gold | Both warm-dark at reduced saturation; luminance similar | HIGH |
| Burgundy ↔ Viridian | Both shift to dark grey-brown; especially dangerous in contested state | MEDIUM |

*Protanopia (red-blind):*

| Pair | Problem | Severity |
|---|---|---|
| Vermilion ↔ Viridian | Vermilion's red lost, both become grey-green | **CRITICAL** |
| Vermilion ↔ Cobalt | Vermilion shifts to near-grey; identity loss not confusion | MEDIUM |
| Burgundy ↔ Slate | Burgundy's red lost; both read as mid-dark cool grey | MEDIUM |

*Tritanopia (blue-yellow, rare):*

| Pair | Problem | Severity |
|---|---|---|
| Cobalt ↔ Viridian | Blue-green distinction collapses | HIGH |
| Cobalt ↔ Slate | Already close in hue; tritanopia removes the blue distinction | HIGH |
| Ochre Gold ↔ Parchment terrain | Yellow channel affected; gold faction blends into lowland terrain | MEDIUM (faction/terrain bleed) |

**Contested-state colorblind risk**: The shared grey-brown (`#6B6560`) may be indistinguishable from **Slate's contested state** (`#636A6E`) and from Viridian/Burgundy contested territories. For colorblind players, contested could read as "Slate owns this" instead of "nobody owns this." High-priority edge case.

**Required backup cues — present in ALL rendering modes, not only colorblind toggle:**

1. **Faction sigils/icons** stamped on controlled territories. Distinct geometric symbols (compass rose variants, cross types, seal shapes) derived from cartographic notation. Differ in *shape*, not just color.
2. **Territory pattern overlays** — distinct low-opacity line patterns (horizontal rule, diagonal hatch, cross-hatch, dot grid, chevron, stipple) per faction, applied over faction color. Must obey Section 3's single-weight-line constraint.
3. **Numerical faction labels** at zoom levels where territories are too small for icon legibility — single-digit or two-letter identifier in Dark Ink over the faction color.
4. **Contested indicator** — a small superimposed sword-cross or contested-zone hatch beyond color, so contested ≠ Slate secured for colorblind eyes.

**Colorblind Mode Toggle**

When enabled:
- Each faction's territory is filled with its **pattern overlay at full opacity over a neutral mid-grey ground** (`#8A8580`), replacing the faction color fill.
- Faction hex colors remain only in UI chips, legend swatches, and small accent elements — never as territory fills.
- Contested territories use a distinct cross-hatched pattern over neutral mid-grey (the shared grey-brown is invisible against this ground).
- Neutral linen territories remain as linen — no pattern.

**Visual identity preservation in colorblind mode**: Patterns derived from historical map conventions (ordnance hachure, Beaux-Arts stipple, diplomatic hatching) so colorblind mode looks like a valid alternate style of the same physical artifact — not an accessibility fallback grafted onto a different visual system. The game must look intentional in both modes.

> **Stroke grammar exception for texture patterns**: Section 3's icon stroke grammar (horizontal, vertical, 45° diagonals only — no curves except numeric containers) applies to **drawn icons** only. **Pattern overlays are texture assets, not icon constructions** — pattern geometry may include circular marks where the pattern type demands it (e.g., dot grid, stipple). Straight-line variants are preferred for consistency, but the dot/stipple patterns in this colorblind set are exempt from the icon grammar by virtue of being texture-class assets.

**Implementation note** (for technical-artist): Pattern overlays implemented as a per-territory shader parameter (pattern index 0–5 for factions, 6 for contested) toggled via a global shader uniform. No texture swap — single-frame state change.

---

## 5. Character Design Direction

### Unit Token Design Language

**Material treatment: painted lead.** Unit tokens are rendered as painted lead miniatures — cast in a foundry, tumbled in a drum, hand-painted by someone who cared about the craft. Not carved wood (too soft), not glazed ceramic (too precious), not hammered metal (too industrial). Painted lead is the canonical wargame piece: dense, authoritative, slightly imperfect at the edges where the basecoat shows through. Every player who has ever pushed a lead figure across a hex map understands immediately what this object is — a token of command, not a person.

**Material grammar:**
- Primary faction color = dominant coat
- Darker shade of the same hue defines shadow recesses (undercut beneath cavalry wedge nose, gap between infantry torso and base)
- Neutral off-white primer bleed at thinnest cast edges
- No metallic sheen on the body
- Base = flat disc of baked earth (ochre-adjacent across all factions)
- **Edge highlight is a painted texture feature, baked into the token diffuse map** — not a real-time rim light pass. Artists author the highlight at the angle corresponding to Section 2's upper-left directional light source; it does not vary with globe rotation. (This avoids real-time rim-light draw-call cost under the Compatibility renderer and keeps the painted-lead reading consistent regardless of camera angle.)

**Surface detail by zoom:**

| Zoom | What is rendered | What is suppressed |
|---|---|---|
| Globe | Silhouette + primary color + base disc + ambient base shadow | All texture, brushwork, sigil stamps, primer bleed |
| Territory entry | Full material treatment: brushwork, recessed shadow, primer bleed, sigil stamps on bases | Sub-pixel detail that doesn't aid readability; specular highlights (forbidden) |
| Combat / claiming | Maximum fidelity: primer bleed, worn paint on high-contact surfaces, sharp sigil relief | Background terrain detail (blurred — the action is the only read) |

**Faction differentiation beyond color.** Silhouettes never change between factions. The differentiation stack:

1. **Primary coat**: faction color
2. **Brushstroke directionality** (a light surface pattern at territory zoom, not a painted-on motif — the grain of the application itself):
   - Vermilion: horizontal stroke layering (urgency)
   - Cobalt: vertical strokes (formality)
   - Viridian: diagonal cross-hatch
   - Ochre Gold: stipple
   - Burgundy: tight circular swirl at the token crown
   - Slate: matte flat coat, no visible direction (airbrushed/enameled, not hand-painted)
3. **Sigil stamp**: incised into the flat top face of the base disc (not on the figure body), ink-wash filled in a near-black common to all factions. Globe zoom: not legible. Territory zoom: readable. Combat zoom: clearest element on the token.

**Pose philosophy.** Tokens are static. Every infantry token across all factions holds the same upright at-attention pose. Every cavalry token holds the same forward-lean charge. Every artillery token sits level, barrel horizontal. **No pose variants per faction. No "aggressive" vs. "defensive" posture switches.** This is a deliberate constraint, not a production shortcut: a lead miniature on a hex map does not shift its weight when threatened. Pose constancy reinforces artifact-not-simulation. Animation is reserved for state transitions, not internal-condition expression.

### Building & Structure Design

**Architectural vocabulary: cut-stone block** — not rough fieldstone, not smooth ashlar, but block squared with tools that still shows the chisel marks. Corners are clean. Faces are not. Same material world as the globe terrain: worked by hands, marked by process.

**Town Hall** — a single squat tower with a flat top: rectilinear solid roughly 2× the height of a unit token's base disc, with a shallow pitched roof implied by a single stepped course at the crown. No decorative elements at globe zoom. At territory zoom, cut-stone faces show chisel-mark texture and a narrow slit window mid-height per face. Reads as administrative, not defensive.

**Capital marker** — outweighs Town Hall through additive mass, not decorative elaboration. Capital = Town Hall form + flanking pair of half-height wing blocks (T-shaped from above, wider-shouldered from ground) + doubled crown course (two stepped courses instead of one). At globe zoom the mass difference is perceptible *before* color or sigil reads. The Capital additionally carries the **faction sigil incised on its primary face** — the one structure where a sigil reads at globe zoom.

**Faction-specific building variants.** All factions share the same building forms. Differentiation is material coat only: the primary faction color as a wash over the cut-stone base, allowing stone texture to read through. **No faction-specific architectural styles in MVP.** This is both a production decision and a design statement: geography and strategy matter more than cultural flavor. Factions are distinguished by color, sigil, and position — not by whether they favor arches over lintels.

**Scale relative to unit tokens:** Town Hall = 2 stacked infantry tokens. Capital = ~3 tokens wide at base. Neither is ever taller than an infantry token's crown — height is reserved for unit silhouettes so army presence reads above building presence. Buildings root the territory; tokens populate it.

### Sigil & Heraldry System

**Design philosophy.** Sigils draw from two traditions simultaneously: cartographic notation (maps have always used symbols to compress information into small spaces) and heraldic device (the artifact-age's information design system).

**Construction rules.** Each sigil is a single closed shape, bilaterally or rotationally symmetrical (never asymmetric), constructed from straight lines and circular arcs only — no freehand curves, no organic silhouettes. Reads at 16px (token base stamp) and 48px (UI legend). Single-color legibility (rendered as near-black ink wash over any faction coat). No text, letterforms, or numerals inside any sigil.

**Per-faction sigil direction:**

| Faction | Sigil | Reading |
|---|---|---|
| Vermilion | 4-pointed star with elongated vertical axis (top/bottom points ~2× lateral) | Compass blade pointing north/south; cartographic compass + heraldic lance |
| Cobalt | 45°-rotated square with each corner notched inward by ⅓ — 8 points but 4 dominate | Heraldic mascle / survey benchmark marker |
| Viridian | Three nested upward-pointing chevrons, progressively smaller toward top, outermost arms extending past inscribed circle | Stratified terrain contour / rank insignia |
| Ochre Gold | Circle with 4 radial ticks at cardinal points, gap of ~⅕ radius between tick and circle (not touching) | Sun chart / surveyed point with bearings |
| Burgundy | Two interlocking equilateral triangles forming a hexagram, inner hexagon filled solid | Triangulation point / weighted charged star |
| Slate | Horizontal bar bisected by vertical bar, square dot in each of the 4 resulting corners | Grid reference / fortress plan from above / quartered heraldic cross |
| **Neutral Garrison** | Heraldic shield outline (rounded-top, tapered V-bottom) divided into 4 quarters by an inscribed cross. Distinct from Slate by the enclosing shield silhouette | Generic local defense; "this place is held by no faction but is not undefended." Used on neutral garrison unit tokens and on neutral-defended settlement clusters where a defending force is present. Not assignable to any player faction |

**Sigil deployment** (4 contexts):
1. Stamped into the top face of unit token bases (incised + ink wash). Visible at territory and combat zoom only.
2. Incised on the primary face of Capital markers. Visible at globe zoom — the only on-board sigil read at maximum distance.
3. Primary identification glyph in the UI territory legend and faction HUD panel.
4. Watermark pattern on faction-controlled territory surface at territory zoom — a very low-opacity sigil tile across claimed land, like a security watermark on paper currency. Subtlest deployment: present but not competing with terrain or token reads.

### Character Portrait & Leader Direction

**Out of MVP scope. Explicitly deferred.**

Reasoning: Empire Globe's MVP is a pure strategy system — the player IS the faction. There is no diplomatic layer requiring a face across the table; no campaign narrative requiring a protagonist. Introducing portraits before the core loop is validated risks creating visual tone commitments that are difficult to walk back.

**Revisit trigger:** When a campaign mode is formally scoped, OR when multiplayer matchmaking requires a pre-game lobby screen needing visual identity beyond color and sigil.

**Future style direction (when triggered):** Woodcut etching — high-contrast, line-dominant, printable-feeling. Consistent with artifact-not-simulation rule and linen-and-ink UI language. Cultural differentiation between faction leaders expressed through costuming and architectural background detail, never through illustrative realism or fantasy caricature.

**Until trigger reached:** Faction selection identifies factions by color field, sigil, faction name in the established serif typeface, and a short descriptor line. No face. No figure.

### LOD Philosophy

**Globe Zoom — Strategic Command Layer**

| Present | Absent | Non-negotiable |
|---|---|---|
| Token silhouette and primary color, base disc in baked earth, Capital marker mass distinction (visible *before* color reads), territory faction coat (flat, no watermark), border V-channels as dark incised lines, terrain height contours via color-value shift | Brushwork on tokens, sigil stamps on token bases, Town Hall chisel detail, territory sigil watermark, smaller-than-territory text | Silhouette fidelity for unit type ID; **exact specified hex** faction color (no compression); **Capital marker face-incised sigil legibility** |

**Territory Entry Zoom — Primary Decision Layer**

| Present | Absent | Non-negotiable |
|---|---|---|
| Full token material (brushwork, recessed shadow, primer bleed), sigil stamps on bases, low-opacity territory sigil watermark, building chisel-mark texture, faction coat wash over stone, terrain grain at full resolution, full carved-depth border rendering | Sub-pixel detail not aiding readability, specular highlights (forbidden under Compatibility renderer + artifact aesthetic), any holographic / emissive effect | Sigil legibility on token bases; material differentiation between unit types; building vs. token scale distinction |

**Combat / Claiming Zoom — Cinematic Punctuation**

| Present | Absent | Non-negotiable |
|---|---|---|
| Maximum material fidelity on involved tokens, primer bleed edge detail, worn-paint high-contact surfaces, full Capital sigil relief, fullest faction color saturation with the earned-color shift at its most vivid | All background territory beyond a blurred suggestion of surrounding globe | **Committed Weight** — tokens read as solid objects throughout. No transparency. No dissolve. No ghost. A token being removed is *lifted* (animation) or *replaced* (state swap), never faded |

### Animation & Pose Targets

**Token movement style.** Tokens **step** across the globe surface — short arc lift along the surface normal at the token's position (not world-space vertical, so the token appears picked up by an invisible hand) → travel arc above terrain → placement settle. Arc height is proportional to distance: adjacent territory move = shallow hop; long-distance move = higher arc communicating effort and distance.

**Forbidden movement modes:**
- Sliding (reads frictionless; lead figures don't slide)
- Teleport-and-pop (no arc = no commitment)

**Idle behavior.** Tokens at rest are **completely still**. No breathing, no micro-sway, no idle cycles. A lead miniature on a table does not move when no one is touching it. At globe zoom, motion draws the eye — idle motion would pull attention to random tokens rather than the ones the player is considering.

*One exception*: the active player's tokens may receive a subtle base-disc brightness pulse — 100% → 110% → back, single cycle on a 3-second loop. This is a *material state indicator*, equivalent to a light changing — not body motion.

**Engagement / combat communication.** Opposing tokens in a contest do **not** physically collide or animate toward each other. Engagement is communicated via simultaneous material state shift across a 0.3-second smooth transition:
- Both tokens' faction colors desaturate to 60%
- Base discs shift to warm near-white
- Territory surface beneath intensifies to carved-earth base color
- V-channel borders brighten slightly

This creates a "tension frame" without confusing motion. Resolution: winning faction's tokens return to full saturation; losing tokens exit (arc-lifted off board); territory coat transitions to the winner's color via the earned-color material progression from Section 2.

**Hard rule (restated)**: State changes are expressed by color, material coat, and lightness shifts — *never* by transparency, dissolve, ghost-state, or flicker. A token in any state is at 100% opacity. Sole permitted exception: a brief 95% → 100% scale ease-in on placement settle, suggesting the physical weight of a piece being set down. Scale animation, not opacity. Committed Weight preserved.

---

## 6. Environment Design Language

### Globe as Object

The globe is a freestanding physical object. It does not float in an undefined void, nor does it sit in a photorealistic space environment. It occupies a defined, contained setting that reinforces the artifact rule: the globe exists as something that was made, placed, and can be studied.

**The surround is a deep neutral field — neither pure black nor atmospheric space.** Background tone: very dark warm gray-brown, approximately `#1A1614`. No stars, no star fields, no sci-fi depth. The globe is the subject; the background is the absence of distraction.

**No table surface is rendered.** The globe is suspended, but reads as if held by a stand just below frame, cropped out. This avoids introducing a secondary material language (wood grain, metal stand) that would compete with the globe's texture hierarchy.

**Rim treatment: a single thin atmospheric halo.** Painted-style edge glow — a soft, narrow band of warm desaturated ivory-white (`#EDE5D0` at low opacity, max 20-30%) that traces the globe's silhouette. 2-4% of globe radius in visual width. **Not** physically-based atmospheric scattering. Does not shift color. Does not pulse. Purpose: legibility — separates the globe from the dark surround, reinforces three-dimensionality.

**No clouds. No real-time weather.** Cloud layers would contradict the artifact rule. If visual softness over oceans is needed, achieved through painted haze in the ocean diffuse — never as a layered atmospheric effect.

**Camera framing**: at world zoom, globe fills approximately 70-75% of vertical screen height. At territory zoom, camera moves to close-top-down — globe surface fills the full viewport, surround disappears, terrain grain takes over as the dominant visual element.

### Texture Philosophy

**Empire Globe uses hand-painted textures with a stylized material language.** This is the explicit, committed choice. Not PBR. Not raw procedural noise. Not cell-shaded.

**Justification (dual, non-negotiable):**
1. **Artifact rule demands it.** PBR reads as simulation. Hand-painted reads as something made by a craftsperson — consistent with the globe being a physical object that someone built. Every texture should carry the evidence of decisions made by a painter.
2. **Compatibility renderer enforces it.** No compute shaders, reduced overdraw budget, limited shader feature set. Full PBR with metallic-roughness-normal stacks per territory type is not viable at the draw call budgets required for web/mobile. Hand-painted maps give full visual control without per-pixel shader cost.

**Authoring method: painted diffuse maps with controlled normal usage.**

- **Diffuse**: All terrain color and grain encoded in the diffuse/albedo map. No procedural noise composited at runtime. All grain, variation, and biome character is painted in.
- **Normal maps**: Used selectively, only where surface orientation meaningfully changes the read — mountain ridges, coastal cliffs, grid incision. NOT used for plains, ocean, or desert (flat painted treatment is correct).
- **No metallic channel.** No roughness channel beyond a global matte pass that desaturates any specular highlight. The globe should never look shiny. *Sole exception*: a small, very soft specular highlight on the ocean surface only — painted as a texture feature, not a real-time light calculation.
- **No tileable + decal approach.** The globe is a unique object; its surface is unique painted geography, not a repeated tile with detail decals on top. Artistically correct AND avoids decal-stacking complexity on a sphere under Compatibility renderer constraints.
- **No triplanar projection.** Equirectangular projection only. Triplanar adds shader cost and edge seams that don't merit the tradeoff when the base is hand-painted.

**Texture resolution targets:**
- Main globe diffuse: 4096 × 2048 (equirectangular)
- Normal map: 2048 × 1024 (mountain/coast/grid channels only)
- Territory-zoom detail diffuse overlay: 512 × 512 per territory tile, loaded on demand, unloaded at world zoom

### Biome Vocabulary

Each biome exists as a visually distinct material region. World-zoom goal: instant recognition without text. Territory-zoom goal: communicating strategic character through surface grain and color alone.

**Coastal Lowland**

- Surface grain: smooth, slightly worn — polished vellum or paper handled many times. Flat with soft variation, no rough texture.
- Color: holds Section 4 base parchment `#D4C49A`. Very slight warm yellow-green tint at the water margin (~+3% hue shift toward yellow), suggesting vegetation and accessibility.
- Strategic implication: open, accessible, traversable. No obstacles implied. Reads as buildable, claimable, economically productive ground.
- Globe-zoom legibility: the warm parchment tone is the most common surface and serves as the ground state. Identified primarily by adjacency to teal/navy ocean edge and uninterrupted texture continuity.

**Mountain Highland**

- Surface grain: rough, broken — irregular facets suggesting stone. Visible even at world zoom as a darker, more complex texture cluster.
- Color: holds Section 4 base stone-blue `#8FA3AC`, with slight desaturation toward neutral gray-white at peak elevations. Ridge lines painted with very fine dark strokes.
- Strategic implication: resistant. Broken faceted texture implies passage is constrained. At territory zoom, **narrow valley corridors painted lighter than surrounding ridges** communicate chokepoints — "the path through is here."
- Globe-zoom legibility: cooler, darker, more complex value cluster against warm lowland. The second-most visually distinct feature after ocean.

**Plains and Steppe**

- Surface grain: fine, matte, even — like raw linen cloth under close inspection. Very low variation, no directional texture. The evenness *is* the signal.
- Color: desaturated warm ochre, slightly cooler/dryer than lowland — `#C8BA8A`, a step toward desert without committing to it.
- Strategic implication: fast, exposed, contested. Visual monotony suggests uninhibited movement — there is nothing to hide behind. Players instinctively treat as high-movement corridors.
- Globe-zoom legibility: neutral mid-warm tone distinguishes plains from parchment lowland (warmer, more refined) and from desert (clearly warmer, more saturated).

**Forest**

- Surface grain: dense, uneven — cluster texture implying mass rather than surface. Irregular grain direction, unlike lowland's smooth directional polish.
- Color: muted, unsaturated dark green-brown, `#5C6B4A`. Deliberately restrained to avoid the **forbidden Civ-cartoon green**. Must read as aged, earthy, organic — never vibrant.
- Strategic implication: concealing. Dense, opaque texture cluster implies what's inside is not fully visible. Subtle interior shadows reinforce this.
- Globe-zoom legibility: the only significant dark warm tone on the globe surface.

**Desert**

- Surface grain: smooth with fine directional striations — weathered sandstone or compressed sand. Wind-implied grain lines distinguish it from lowland smoothness.
- Color: holds Section 4 base desert `#C4956A`. At territory zoom, slight warm-light highlights along grain direction add dimension without breaking the flat artifact rule.
- Strategic implication: costly and isolating. Warm saturation and grain lines imply distance and traversal difficulty. Absence of settlement or vegetation indicators reinforces strategic cost.
- Globe-zoom legibility: warmest, most saturated non-faction color on the globe. No biome is easier to identify at world zoom.

**Tundra and Polar**

- Surface grain: flat and very slightly cold — matte with almost no variation, approaching a uniform white-gray. Equatorial latitudes have maximum texture complexity; polar regions have minimum. Intentional and meaning-bearing.
- Color: cold desaturated blue-white `#D0D8DC`, veering toward Section 4 linen but with the warmth stripped. Ice sheets approach near-white `#E8ECEA`.
- Strategic implication: marginal and harsh. Near-featureless surface and cold temperature imply difficult-to-develop, difficult-to-hold territory.
- Globe-zoom legibility: coldest, most desaturated areas. Frame the globe top and bottom as natural visual boundaries — reinforce the sense of the globe as a complete, bounded object.

### The Grid as Environment

The geography-conforming grid is the single most unusual visual element in Empire Globe. Must read as part of the globe — not a UI overlay pasted on top — while remaining functionally legible as a strategic partition system.

**Line material: incised, not painted-on.**

Grid lines are fine incised channels in the globe surface — as if cut by a craftsperson with a tool. Achieved through normal-map narrow depression along grid line paths combined with slightly darker painted diffuse. **Result: grid lines catch ambient shadow rather than reflecting light.** They recede into the surface rather than floating above it.

**Non-negotiable for artifact rule compliance.** A bright, luminous, or overlaid grid line reads as a holographic / UI-space element. An incised line reads as physically part of the globe.

**Line weight and color:**

- World zoom: 1-2 painted texels (≈1-2 screen pixels at typical world zoom). Fine enough to read as precise, not bold.
- Territory zoom: same texel width = 2-4 screen pixels at closer view.
- **Line color: a single value darker than local terrain — not a fixed color, but a darkening pass.** On parchment lowland, grid reads as warm dark umber (`#6B5A3A` approx). On stone-blue mountain, cooler dark gray-blue (`#4A5A62` approx). The line takes its darkening from local surface — remaining in material family with its context.
- **No glow, no rim light, no emissive treatment.**

**Visibility states:**

| State | Behavior |
|-------|----------|
| Full | Standard play. Grid at full painted opacity. Territory borders fully legible. |
| Faded | During cinematic camera transitions, globe spin animations, or open UI panel states. Reduces to ~40% opacity. Subordinate but still present. |
| Invisible | **Not used.** Grid is never fully hidden. Hiding it would break Pillar 4 (Legible Complexity). |

Grid opacity is a painted texture feature at territory zoom (incision is always present). At world zoom, opacity is a shader parameter on the additional darkening pass. Simple state change within Compatibility renderer constraints.

**Behavior at territory borders:**

Territory borders are a subset of grid lines that carry additional visual weight. Where an interior grid line divides hexes within a single territory, a territory border divides territories owned by different factions (or unowned).

- Territory borders: ~30% darker than interior grid lines + marginally heavier painted weight. Subtle distinction at world zoom; clearly dominant in the territory-zoom hierarchy.
- **Faction-vs-faction border**: a narrow 1-2 texel painted blend baked into the territory-level diffuse, representing both faction colors along the border channel. **Authored texture state, not a dynamic gradient** — swapped in when ownership is established.

**Grid behavior across mountains and coastlines:**

The grid conforms to globe geometry — draped over the sphere, follows the surface. **Does not deform around terrain features.** It is a logical partition of the sphere's surface, not a meshing operation.

- **Over mountain terrain**: lines receive 15% lower contrast. Mountain normal-map grain provides its own visual interest; heavy grid on top would create noise.
- **At coastlines**: land grid lines terminate cleanly at the ocean edge. No continuation of the land grid into ocean hexes. Ocean grid lines (sea territories) are a distinct treatment — see Prop Density below.

### Prop Density and Authorial Detail

There are no props in the conventional game-art sense. There are no trees placed as objects, no building meshes, no roads modeled in 3D. All environmental detail is painted into the territory diffuse texture at territory zoom — a detail-map layer, not a scene graph.

**Settlements are first-class strategic assets, not just development indicators.** Settlements exist in some neutral territories from the start of a match. They are not constructed by the player; they are *captured*. Captured settlements transfer their existing structures to the player's empire without re-construction. Defended by neutral garrison units that resist capture.

> **Note for systems design**: The mechanical rules — garrison strength, capture cost, gold savings vs. building from scratch, what happens to a captured settlement under contest, whether captured settlements yield additional bonuses — are out of scope for the art bible. They belong in a settlements/territory system GDD when systems are mapped (`/map-systems` → `/design-system`). This section captures **only the visual states** the art must support.

**Settlement visual states (5 total):**

| State | Visual Treatment |
|-------|------------------|
| **Neutral, undefended** | Settlement cluster painted in neutral linen tones (adjacent to `#E8DFC8`), slightly faded. The architecture is present but feels uninhabited or quiet. No garrison token visible. Reads as "claimable by simply walking in." |
| **Neutral, defended** | Settlement cluster in neutral linen tones, **plus** a small neutral garrison unit token stationed at the cluster. Garrison tokens use the universal infantry silhouette (per Section 5) but in a desaturated grey-brown coat (`#7A7570` approx) — clearly unaligned to any of the 6 player factions. Garrison sigil on the base disc is the **shield-quartered** mark from the Section 5 sigil set, reading as "unaligned local defense." |
| **Under capture (combat)** | Both player and neutral garrison tokens enter the engagement state from Section 5 (mutual desaturation to 60%, base discs warm near-white, V-channel borders brighten). The settlement cluster itself does not visually change during the contest — the conflict is a unit-level event, not a settlement-level one. |
| **Captured (transition moment)** | Brief cinematic beat at combat zoom: the neutral garrison is arc-lifted off-board (per Section 5 token removal), and the settlement cluster's painted tone shifts from neutral linen to the captor's faction wash. Uses the same Earned Color ink-staining motion specified in Section 2 for territory claiming — color floods inward from the cluster's edges. |
| **Faction-controlled** | Settlement cluster painted with the controlling faction's color wash over the cut-stone base. Same architectural form as in the neutral state — only the coat changes. The settlement is now part of that player's empire, identical in visual treatment to a Town Hall–adjacent developed cluster. |

**Density rules:**

- A neutral territory may contain **at most one settlement**. Multiple settlements per neutral territory create combinatorial gameplay complexity that art is not equipped to disambiguate at small zoom.
- A captured settlement persists at the same authored cluster size — capture does not "scale up" the settlement. Development progression past capture (if any) is still expressed via the three authored variants (undeveloped / developed / fully developed) from the original spec.
- Some neutral territories have *no* settlement (uninhabited wilderness). Per-territory authored decision; communicated visually by whether a settlement cluster is painted into that territory's diffuse tile.

**Garrison token rules:**

- Visible at territory zoom only. At globe zoom, a neutral defended settlement reads only by its painted cluster — the garrison token does not render at world distance. **Strategic implication**: information "this settlement is defended" requires the player to enter territory view to verify. (Whether the UI provides a globe-zoom indicator is a UX/UI decision for Section 7 / a system GDD, not the art bible.)
- Garrison sigil: shield-quartered (added to Section 5's sigil set as the 7th, neutral-garrison sigil — distinct from all 6 faction sigils).
- Garrison coat: matte desaturated grey-brown, painted-lead material (per Section 5) but with worn/aged paint as the visual signal of "long-stationed local force."

**Other detail layers:**

- **Rivers and water features** — Thin painted blue-grey channels in terrain diffuse. Cool-toned, do not animate. Authored at territory-zoom resolution as part of the geography-conforming terrain painting. At world zoom, only major river channels (Amazon, Nile, large continental rivers) are visible, painted directly into the world-zoom diffuse map as thin pale-blue strokes. Rivers do not deform grid lines — a river may cross a grid line and the line continues over it. River is terrain; grid is logical overlay.
- **Trade routes** — Not rendered in MVP. When introduced: painted as faint warm ochre lines following the grid structure between connected territories. Visible at territory zoom, invisible at world zoom. Implemented as a separate texture pass over the territory diffuse.
- **Battle aftermath / contested-territory tint** — Carried by a territory tint shift, not texture replacement. Contested or recently-seized territories receive slight desaturation + cooler temperature shift in the diffuse, applied as a shader parameter on the territory tile. Subtle at territory zoom, imperceptible at world zoom. Returns to full saturation over a defined number of turns. **Does not linger permanently.**
- **Ocean grid lines** — Very faint cool-grey lines on the ocean surface, lighter than land grid lines, barely visible against the deep navy base. Sea territories exist and are claimable, but **ocean territory is visually subordinate to land territory by design**. Naval strategic elements present but not visually dominant.

**Hard density rule** (not a guideline):

| Zoom | What may render |
|------|-----------------|
| **Territory** | Settlement clusters, garrison tokens, rivers, incised grid, all terrain detail |
| **World** | Painted geography only + major river channels + Capital marker face-incised sigils |

No detail-layer element ever renders at world zoom except those three.

### Environmental Storytelling without History

Per the anti-pillar **"Not a historical simulation"**, real-world history is not invoked to flavor real-world geography. Italy does not have Roman columns. Egypt does not have pyramids. The Rhine does not have medieval fortifications.

**This is a clarifying constraint, not a loss.** The game's visual storytelling communicates strategic character through purely geographic and material signals — the same signals a general reading a terrain map uses before a campaign. What matters is the land, not who happened to live on it.

**The 6 rules for non-historical environmental storytelling:**

1. **Geography communicates, culture does not.** A territory can visually communicate "I am a major river delta with rich lowland access to two ocean hexes" through painted terrain features. It cannot communicate "I am the Nile delta with Egyptian heritage." Vocabulary is biome type, elevation, water adjacency, terrain grain complexity — not cultural reference.

2. **Development indicators are generic.** Settlement clusters use rectangular forms reading as "settlement" without specifying construction tradition. No distinct roof types, cultural silhouettes, or stylistically distinct structures. The settlement reads as human occupation of land, nothing more specific.

3. **Strategic value is communicated through terrain legibility, not labeling.** A mountain pass communicates its chokepoint value through painted narrow corridors between ridges. A coastal territory communicates naval access through border complexity. **The terrain is the argument.** No icons, no strategic-value labels.

4. **The grid carries strategic meaning without cultural overlay.** Territory size, shape, and internal complexity are determined by the geography-conforming grid. A peninsula territory reads differently than a landlocked plateau — hex shape communicates strategic geometry. Geography-as-strategy without cultural content.

5. **Exceptional terrain is *exceptional geographic*, not exceptional historical.** Some regions on Earth are strategically significant for purely geographic reasons unrelated to civilization: straits, mountain ranges, river confluences, island chains. Author with heightened terrain painting (slightly more contrast, more grain complexity) to signal "this territory is strategically distinct." The signal is always geographic, never historical.

6. **When in doubt, flatten.** If an authorial decision requires invoking cultural reference to justify a visual choice — naming a civilization, a dynasty, a specific historical event — the decision is wrong. Return to pure geography. **The globe does not know what happened on it. It only knows what it is made of.**

### Atmosphere and Sky

The globe sits in contained darkness, not in space. **This is the explicit choice.** A space environment — stars, distant galaxies, planetary horizon — invokes satellite imagery, real-time Earth rendering, geopolitical data visualization. All forbidden per Section 1.

**The globe is not a planet seen from orbit. It is an artifact in a room.**

**The surround:** deep warm-neutral field, approximately `#1A1614`. Dark enough to read as absence; warm enough not to read as cold space. No stars. No nebulae. No background planet/moon. No particle effects.

**The halo treatment is the only atmospheric element.** A thin edge glow traces the globe silhouette in **warm ivory-white**, *not* blue-white. Blue-white reads as physically-based atmospheric scattering — correct for simulation, wrong for artifact. Warm ivory reads as the soft rim light a physical object receives from its environment: ambient, directionless, material.

- Visual specification: 2-4% globe radius width, warm ivory `#EDE5D0`, soft falloff from silhouette edge inward, no sharp boundary, max opacity ~20-30%.
- Implementation (delegated to technical-artist within Compatibility renderer constraints): post-process screen-space effect or billboarded rim quad.
- It is background, not foreground.

**No atmospheric scattering simulation.** No horizon curvature with color gradient. No limb darkening. These are physically-based planetary rendering features that would undermine the artifact rule. The globe's surface is lit by a simple warm directional light with soft ambient fill — enough to give painted terrain dimension, not enough to simulate a sun.

**Light direction is fixed.** The globe rotates; the light does not. Source is conceptually "above and to the left" — cartographic convention where north is up and the implied light comes from the upper left. As the globe rotates, terrain shading shifts naturally, but the light source itself is **not a gameplay element** and is not communicated to the player as having a position.

**No sky.** No skybox. No horizon plane. The camera exists only in relation to the globe surface. At territory zoom, the background becomes a darkened version of the globe surface at distance — surround tone continues, globe surface fills the view. There is no sky to look up at. **The world is the globe. The globe is everything.**

---

## 7. UI/HUD Visual Direction

The UI is the staff officer's desk that the player consults while looking at the globe. Both are physical objects; they coexist without pretending to be the same object. This section translates the locked UI shape grammar (Section 3) and UI palette (Section 4) into typography, iconography, animation, hierarchy, and accessibility rules.

### Diegetic vs. Screen-Space Decision (Locked)

The UI is **explicitly and entirely screen-space**. No UI element is rendered in globe-space, projected onto the globe surface, or positioned relative to a territory's 3D coordinates.

**Implementation constraint** (Godot 4.6 Compatibility renderer): all UI is implemented as `CanvasLayer` nodes. Nothing UI-related is parented to a `Spatial` or `Node3D` in the globe scene tree. Mixing 3D-projected UI with Compatibility renderer adds draw call overhead and UV-projection complexity not warranted for this game's visual goals.

**Borderline cases — resolved in favor of screen-space:**

- **Tooltips on territory hover/tap**: Screen-space element positioned at fixed offset from cursor/touch (12px up, 8px right at 1x). Reposition to opposing corner if it would clip. **No connector line** to the territory. The territory's hover state (single-pixel rule on its boundary) is the indicator; the tooltip is the annotation. Related by simultaneity, not visual connector.
- **Territory inspector anchoring**: Slides in from screen-right edge — never animates from the territory's globe position. The clicked territory receives a brighter single-pixel boundary rule (the selection indicator) that persists while the inspector is open. Relationship is communicated through *persistence and color harmony*, not connecting lines.
- **Notification spatial references**: Notifications referencing a territory may include its name in semibold. They do not animate toward/away from the territory's globe position. Tap/click dismisses the notification AND opens the territory inspector for that territory — navigational shortcut, not a spatial link.

**No UI element ever anchors to a globe-space coordinate.** Future feature requests implying this default to "no" until art-director and technical-artist agree otherwise.

### Typography Direction

**Typeface character.** A typeface with the bones of late 19th to early 20th century cartographic and administrative tradition — atlas legends, survey maps, military staff correspondence. Slightly bracketed serifs, modest stroke contrast, numerals that read with authority when set small. Between a formal gazette and a working document.

**Named candidates** (either acceptable; defer pick to implementation):
- **Libre Baskerville** (Google Fonts, OFL) — well-hinted at body sizes, strong tabular numerals. Recommended primary candidate.
- **Source Serif 4** (Google Fonts, OFL) — variable-font axis (lighter draw-call cost than multi-file weight loading), strong tabular figures.

If both deferred, character requirement: **bracketed serif, old-style or transitional model, with tabular figure support, regular weight that reads on Linen Ground at 11px minimum without hinting artifacts.**

**Weight hierarchy** — three weights only:

| Weight | Use |
|---|---|
| Regular (400) | Body, panel labels, HUD readouts, tooltips |
| Semibold (600) | Headings, territory names, numeric callouts requiring emphasis |
| Bold (700) | Reserved exclusively for Critical Alert text (Vermilion Ink contexts) and the current-turn player indicator |

Light/thin weights are forbidden — they fail on linen at small sizes and read as uncertain.

**Size hierarchy** (CSS-equivalent px at 1x; Godot: define as `theme_override_font_size` constants):

| Name | Size | Use |
|---|---|---|
| Hero | 28px | Territory name in inspector header; current-player turn callout |
| Heading | 20px | Panel titles ("Diplomacy", "Territory Inspector"), modal titles |
| Body | 14px | Panel descriptive text, tooltip content, notification text |
| Caption | 11px | Secondary labels below icons, map legend entries, footnotes |
| Label | 10px | Icon labels when text accompanies an icon; input hints |
| Numeric | 16px, tabular figures, semibold | HUD troop counts, income totals, turn counter |

**Numeric and tabular treatment.** Territory counts, troop counts, income figures, and turn numbers are set in **tabular (monospaced) figures at all times** — non-negotiable. Proportional figures cause column shift during the precise moment a player is scanning for strategic information.

In panel tabular layouts: Body size (14px) with tabular figures and a fixed-width column gutter ≥24px.

**Strategic-threshold transition**: when a numeric value crosses a meaningful threshold (territory count near win condition, income below critical), the number transitions to **Bold weight + Vermilion Ink**. The number itself signals the alert; no additional icon required.

**Italic and emphasis rules.** Italic permitted in exactly two contexts:
1. **Flavor / atmospheric description text** in the territory inspector below mechanical data — register shift from administrative fact to narrative texture.
2. **Diplomatic message body text** (if direct-message diplomacy is present) — distinguishes personal communication from system-generated panel text.

Italic forbidden in: HUD elements, panel headers, button labels, notification text, tooltips, numeric contexts. Body emphasis (e.g., tutorial rules) uses semibold, never italic.

### Iconography Style

**Stroke vs. fill.** Icons are **line-only** (stroke, no fill). Filled icons claim equal status with territory markers — wrong. Line icons are administrative notations.

*Sole exception*: **filled silhouette** for the faction sigil at small-format identifiers (HUD turn indicator at ≤16×16px), where stroke detail collapses and a solid shape reads better.

**Stroke weight.** Consistent **1.5px at 1x** (round to 2px for 2x display contexts) across all icons. **Do not vary stroke weight by importance** — that would violate the unified staff-notation reading. Hierarchy is expressed through size, color, and position, not inconsistent stroke width.

**Stylistic register.** Icons are **cartographic-administrative, not heraldic** — partition from Section 5's heraldic sigil philosophy. Sigils are emblems; icons are verbs/nouns the way a map legend is. Action icons use schematic directional forms (arrows, brackets, geometric shorthand). Category icons use simplified outline shapes. No illustrative detail, no heraldic flourish.

All strokes follow Section 3's locked grammar: horizontal, vertical, and 45° diagonals only. **No curves anywhere in the icon set.** Where a circular form would be conventional (e.g., refresh/cycle), replace with a bracketed or cornered equivalent using 45° vocabulary.

**Standard icon size.** Drawn on a **20×20px artboard at 1x**. Single canonical size. Scale by integer multiples only (20px, 40px) — non-integer scaling introduces sub-pixel aliasing under Compatibility renderer.

**Color usage.** Icons are **Dark Ink (`#1C1610`) by default, always**. They do not carry faction color (would create ambiguity: my faction's context, or an enemy's?). The two accent colors are permitted in exactly one icon context each:
- **Vermilion Ink icon** in critical-alert notifications (e.g., capital-threat indicator)
- **Deep Viridian icon** confirming a completed action (e.g., fortification complete in territory inspector)

In both cases, the icon color change accompanies a corresponding text color change — never independently.

### Animation & Feedback

**Premise.** The staff officer's desk does not flicker. Papers are placed and lifted; they do not fly. Animation reinforces tactile physical-artifact register without mimicking literal paper physics. **Animations are functional, not expressive.**

**Easing curves** — only two are permitted:
- **Ease-out (decelerate)** — panels opening, modals appearing, tooltips appearing, notifications arriving. Reads as deliberate placement.
- **Ease-in (accelerate)** — panels closing, modals dismissing, notifications fading out. Reads as removal rather than disappearance.

*Linear exception*: pure color transitions only (border-color hover state, etc.) — the eye perceives color as intensity change, not acceleration. Linear is correct here.

**Forbidden**: spring, bounce, cubic-spring, parallax, holographic flicker, scanlines, particle emission from UI, screen-shake from UI events.

**Standard durations** (snappier values per UX-designer to avoid feeling sluggish):

| Event | Duration |
|---|---|
| Panel open | 150ms ease-out |
| Panel close | 140ms ease-in |
| Modal in | 120ms ease-out |
| Modal out | 160ms ease-in |
| Tooltip appear | 120ms ease-out |
| Tooltip dismiss | 80ms ease-in |
| Button pressed (mouse) | 40ms ease-in (near-instant inset) |
| Button released | 80ms ease-out |
| Hover state (border color) | 60ms linear |
| Notification arrive | 200ms ease-out |
| Notification auto-dismiss | 300ms ease-in, 5s after arrival |

No UI animation exceeds 300ms appearing or 200ms leaving. No UI element scales during transition (scale implies digital/technological origin).

**Transition vocabulary — slide-and-fade, asymmetric.**
- *On open*: panel translates 8px vertically (from above resting position toward resting) while fading 0%→100%. Suggests the document being placed on the desk surface.
- *On close*: fade 100%→0% with **no translation**. Translation on close would imply a destination; the close is a dismissal, not a transfer.
- *Tooltip*: 4px vertical translate on open; fade-only on close (matches modal pattern at smaller scale).

**Button feedback — platform-specific:**

| Platform | Press Feedback |
|---|---|
| Mouse (web/desktop) | Inset face transition (~40ms ease-in) — ruled border stays put, inner face shifts inward by 1-2px |
| Touch (mobile) | Inset face **+** brief 80–100ms opacity dip to 70% then back. Compensates for absence of proprioceptive click feedback. |
| All platforms | Audio cue fires synchronously with press (mandatory — see Audio Feedback below) |

**Hover state (mouse only)**: border color shifts Ruled Sepia (`#B8A890`) → Dark Ink (`#1C1610`) over 60ms linear. **Border weight stays at 1px.** Color carries the affordance; line weight remains constant for visual stability.

**Audio feedback is mandatory, not optional.** Every interactive state change requires a dry, period-appropriate sound (ink-tap, wax-seal). Without audio, the restrained visual animation will feel "broken" to modern players. The Sound Designer and audio-director must spec these alongside interaction design — this cannot be post-production polish.

### Information Hierarchy

**Always-visible HUD** — present at all times during active gameplay, anchored to screen edges, never to globe-space:

| Element | Position | Content |
|---|---|---|
| Turn indicator | Top-center | Current faction sigil (20×20 filled silhouette) + faction name (Hero, semibold) + "Turn N" (Numeric size) |
| Player territory count | Top-left | Player's faction sigil (16px) + territory count (Numeric) + Caption label "territories" |
| Player income | Top-left, below territory count | Numeric income figure + Caption "income/turn" |
| End-turn button | Bottom-right | Primary button per Section 3. Label "END TURN" (semibold Label size). Always visible, never hidden behind panels |
| Notification rail | Top-right | Vertical stack, newest at top |

The HUD does NOT display enemy faction statistics. Enemy info requires deliberate consultation (globe inspection or territory inspector panel) — reinforces Pillar 3 (Patience Is Rewarded) and Pillar 4 (Legible Complexity).

**On-demand panels:**

| Panel | Invocation | Dismissal | Anchoring |
|---|---|---|---|
| Territory Inspector | Click territory on globe | Close button (upper-right rule cross), or click elsewhere on globe | Screen-right column, full height |
| Faction Overview | Click player sigil in HUD | Close button or sigil click again | Screen-left column, full height |
| Diplomacy View | Dedicated HUD button | Close button | Full-width overlay, lower two-thirds |
| Settings | Dedicated HUD button or Escape | Close button or Escape | Modal, centered, blocks input |

Only one column panel (Territory Inspector OR Faction Overview) open at a time. Switching closes the existing panel first (140ms ease-in) before opening the new one (150ms ease-out) — sequential, not simultaneous, for legibility. Diplomacy View may coexist with the globe (lower screen area; globe remains consultable above).

**Modal hierarchy — two tiers, no third:**
- **Blocking modal**: Captures all input. Globe interaction suspended. Used for Settings, game-end summary, confirmation dialogs. Centered, fixed 480px width at 1x. Globe dimmed to 50% opacity behind a solid linen-tinted scrim — **no blur** (Compatibility renderer prohibits the cost).
- **Advisory modal**: On screen but does not block globe input. Used for tutorial hints, multi-step diplomacy that benefits from cross-referencing the globe. Anchored to a screen-edge corner, never centered.

A panel that "sometimes blocks and sometimes doesn't" trains the player poorly — never permitted.

**Notifications.** Stack vertically in top-right rail, newest top, max 4 visible. A 5th causes the oldest to immediately dismiss (80ms ease-in) before the new arrives.

Visual: linen-ground rectangle, full notification rail width (200px at 1x), single-pixel Ruled Sepia rule on all four edges. No drop shadow. 20×20 left-aligned icon identifies event category. Body-size text follows.

For critical alerts (capital threatened, elimination imminent): left edge rule replaced with **2px Vermilion Ink** rule; event text in **Bold Vermilion Ink**. The doubled rule weight + ink color combine as redundant non-color cues.

Auto-dismiss after 5 seconds (ease-in fade). Tap/click dismisses immediately. Position (top-right) is outside primary gaze path (centered on globe + top-center turn indicator) but within peripheral awareness.

### Three-Level Ink-Weight Hierarchy (Formal Rule)

Equivalent in authority to the color palette rules. Prevents density drift over time as new data fields are added to panels.

| Level | Color | Use |
|---|---|---|
| Primary | Dark Ink `#1C1610` | All primary values, headings, key data the player must scan during play |
| Secondary | Faded Ink `#6B5C48` | Labels accompanying primary values, supporting metadata, disabled states |
| Structural | Ruled Sepia `#B8A890` | Panel borders, dividers, grid lines in tables, separators |

**Density discipline rules:**
- Multiple status indicators must not compete at the same ink weight — primary value is at Primary weight; its label is at Secondary; the row separator is Structural.
- Numeric values are larger than their labels (rely on type scale, not on color).
- Negative space is a design element — panels carry mandatory internal padding; information must not touch the ruled border.
- Faction sigils (small straight-stroke icons) require sufficient spatial separation from adjacent numeric data — at minimum, 8px gap.

### Interaction Patterns

Major interactions Empire Globe must support (input model: web primary | touch Tier 3+):

**Globe navigation**
- Rotate: click-drag | one-finger drag
- Zoom: scroll wheel | pinch
- Zoom to territory: double-click | double-tap
- Reset view: keyboard shortcut or button

**Unit selection and movement**
- Select single: left-click | tap
- Multi-select: lasso drag or shift-click | tap-and-hold then tap others
- Route planning: click sequence | tap sequence on valid territory chain
- Target territory: left-click | tap destination after unit selected
- Deselect: right-click empty | tap empty

**Confirmation modals**
- Trigger: automatic on consequential actions (move into neutral, claim/pass-through, capture settlement, declare aggression)
- Two buttons: confirm + cancel (per layout convention below)
- Dismiss: Escape | tap cancel
- No drag/hold required; modal must close before returning to globe

**Territory inspector** — open: click/tap territory; close: click/tap elsewhere or close affordance. Read-only content (units present, defending garrison, claim status, neighbors, strategic resources).

**Faction overview / dashboard** — open: dedicated HUD button or keyboard shortcut. Tab-switching between sub-sections (click/tap tabs); scroll within panels for overflow.

**Settings, save/load, main menu** — open: pause via Escape or HUD button. Click/tap list items, sliders for audio/accessibility. Confirmation dialogs for destructive actions.

### Accessibility Requirements

**Text scaling.** All UI text must support **80%–150% scaling without layout breakage**. Required for adult strategy audience. Panels reflow or scroll when content height grows — never clip or overlap. Min base sizes: 14px body, 12px secondary. The ruled-line aesthetic must not drive text below 12px.

**Reduced-motion mode.** Day-one feature in Settings. Disables all UI transitions (fades, eases, inset) and substitutes immediate state changes. Serves players with vestibular disorders. Low implementation cost given the already-restrained animation vocabulary.

**Keyboard navigation.**
- Tab order follows logical reading order (left-to-right, top-to-bottom within panels).
- **Focus indicator**: 2px Vermilion Ink outline on focused element. Distinct from normal single-pixel border without conflicting with the ruled-line aesthetic.
- All modals trap focus within the modal while open — Tab does not reach behind.
- **Escape always dismisses the frontmost modal/panel** — never ambiguous.
- Frequent actions (open faction dashboard, open settings, deselect units) must be remappable.

**Screen reader (deferred but must not be prevented).** All interactive Control nodes use Godot's `AccessKit` integration (Godot 4.5+, included in 4.6) with correct accessible names set. Low cost when authored correctly from the start.

**UI colorblind safety** (separate from globe-level Section 4 plan):

The two functional accent colors form a **red/green pair**:
- Vermilion Ink `#B03020` (critical alert)
- Deep Viridian `#1D5C4A` (confirmation)

~8% of male players (deuteranopia/protanopia) cannot distinguish these reliably. **Never rely on these colors as the sole differentiator between confirm and destructive actions.**

Required mitigations:

1. **Always-present text labels** — modal buttons must be labeled "CONFIRM" / "CANCEL" / "DECLINE" in Dark Ink. Never rely on button color alone.
2. **Spatial layout convention** — confirm = always right or bottom. Cancel/dismiss = always left or top. Enforced as a layout standard, not a per-designer choice.
3. **Icon differentiation** — confirm action uses a straight checkmark-analogue stroke; cancel/destructive uses an X-stroke. Distinct regardless of color.
4. **Doubled border weight on critical-state panels** — 2px Vermilion rule for critical state, single-pixel Ruled Sepia otherwise. Combined with ink color = redundant non-color cues.

WCAG AA contrast ratios verified:
- Vermilion Ink `#B03020` on Linen Ground `#F2EBD9` ≈ 5.8:1 ✓
- Deep Viridian `#1D5C4A` on Linen Ground `#F2EBD9` ≈ 6.2:1 ✓
- Both meet ≥4.5:1 (body text) and ≥3:1 (UI components). Re-verify during implementation.

**Mobile touch padding rules** (deferred to Tier 3 but documented now as hard constraints, not guidelines):

- **Minimum hit area**: 44×44pt on all interactive elements regardless of visual size — achieved through invisible hit-area padding extending beyond the visible face. Visible button face stays austere (e.g., 28×28px ink face) while interactive zone covers 44×44pt minimum.
- **Minimum spacing between adjacent interactive elements**: 8pt non-interactive space (prevents mis-taps).
- **Screen-edge safety margin**: no interactive element within 20pt of screen edge (thumb-reach safety).
- All interactive elements in HUD must be audited at 375pt width (iPhone SE viewport) before any mobile milestone is considered complete.
- Implementation note for ui-programmer: enforce via Godot `Control` minimum-size and margin settings, not per-element visual inspection.

---

## 8. Asset Standards

This section is jointly authored by the art-director (visual / authoring side) and the technical-artist (engine / performance side). It establishes the contract every asset must satisfy before commit. Where ambiguity exists, the more restrictive rule wins.

### Technical Conflicts Resolved (Decision Record)

Four conflicts surfaced during cross-review; resolutions below are binding for all future asset and shader work.

1. **Territory overlay tile streaming.** A naive "all 150-200 tiles GPU-resident" approach exceeds reasonable memory targets on mobile. **Decision**: max 40 GPU-resident tiles + 60-tile CPU streaming cache + on-demand load. Implementation requires a custom `TileStreamingManager` node — flagged as a **gameplay-programmer / engine-programmer dependency** before territory overlay tiles can integrate.

2. **UI icon size: 20×20 = display size at 1x; source is SVG.** Vector authoring (Inkscape SVG); rasterized to atlases at 20px (1x web), 40px (2x high-DPI), 64+px (mobile). The 20×20 artboard refers to display/render size, not source resolution.

3. **Territory saturation shader.** A "ShaderMaterial per territory" approach = 200 draw calls — exceeds the mobile ceiling on the globe layer alone. **Decision**: single master globe shader + per-territory state lookup texture (`Texture2D` LUT updated CPU-side). One draw call regardless of territory count. Adds a **CPU-side state-writer dependency** on the gameplay-programmer.

4. **Capital Conquest spotlight (Section 2 mood).** Implemented via **directional light tightening + per-territory brightness boost via the saturation LUT** — not screen-space glow. Avoids the Godot 4.6 glow knowledge gap (4.6's reworked glow Compatibility behavior is post-LLM-cutoff and unverified). Glow effects deferred until 4.6 Compatibility is verified empirically.

### File Format Preferences

**Source authoring formats** (in `assets/source/` — never imported by Godot):

- **Textures**: Krita `.kra` (preferred — version-control friendly) or Photoshop `.psd` saved with maximum compatibility.
- **Sigils, UI icons, faction patterns**: Inkscape `.svg`. SVG is canonical; raster exports are delivery artifacts. Never lose the SVG.
- **3D meshes**: Blender `.blend` files. Sources only — never imported into Godot directly. Delivery is `.glb` (GLTF 2.0 binary) with embedded normals/UVs and **no embedded textures** (textures travel as separate files per naming convention).
- **Audio**: deferred to audio bible. Not governed by this section.

**Delivery formats** (in `assets/`):

| Use case | Format | Rationale |
|---|---|---|
| Globe diffuse, normal map | PNG lossless | Continental-scale color banding visible under lossy; normal vectors corrupt under lossy compression |
| Per-territory detail overlays | PNG lossless | Lossless preserves hand-painted edge quality |
| Unit token textures | PNG lossless | Faction color fidelity is critical for readability |
| UI icon atlas, sigil atlas, pattern overlays | PNG lossless | Crisp edges; lossy introduces fringing on transparent backgrounds |
| 3D meshes | `.glb` (GLTF 2.0 binary) | Standard Godot import; embeds geometry without textures |

**Forbidden formats**: JPG (block artifacts conflict with hand-painted aesthetic), WebP (unnecessary pipeline complexity at our texture sizes), KTX2 source (Godot's importer handles GPU compression at build time — author PNG only).

### Naming Conventions

All asset filenames use **`snake_case`**, consistent with the project's coding standards. No camelCase, no PascalCase, no spaces.

**Master pattern:**

```
[category]_[subject]_[descriptor]_[variant].[ext]
```

**Category prefix registry:**

| Prefix | Scope | Example |
|---|---|---|
| `tex` | Textures (all map types) | `tex_globe_diffuse.png` |
| `mesh` | 3D mesh delivery files | `mesh_unit_infantry_lod0.glb` |
| `ui` | UI elements, atlases, icons | `ui_icon_attack_20.png` |
| `sig` | Faction sigils | `sig_faction_vermilion_64.png` |
| `pat` | Colorblind pattern overlays | `pat_faction_vermilion_hachure.png` |
| `vfx` | Visual effect textures | `vfx_capture_flash_loop.png` |

**Element-type naming table:**

| Element | Pattern | Example |
|---|---|---|
| Globe diffuse / normal | `tex_globe_[map].png` | `tex_globe_diffuse.png`, `tex_globe_normal.png` |
| Per-territory detail | `tex_territory_[territory_id]_detail.png` | `tex_territory_iberian_detail.png` |
| Unit token texture | `tex_token_[base_mesh]_[faction_id].png` | `tex_token_infantry_vermilion.png` |
| Building meshes | `mesh_building_[type]_lod[n].glb` | `mesh_building_townhall_lod0.glb` |
| Unit token mesh | `mesh_unit_[type]_lod[n].glb` | `mesh_unit_cavalry_lod0.glb` |
| UI icon | `ui_icon_[action]_[size].png` | `ui_icon_reinforce_20.png` |
| Sigil | `sig_faction_[faction_id]_[size].png` | `sig_faction_cobalt_64.png` |
| Pattern overlay | `pat_faction_[faction_id]_[pattern].png` | `pat_faction_viridian_stipple.png` |

**Variant suffixes:**
- Faction IDs: short lowercase identifiers (`vermilion`, `cobalt`, `viridian`, `ochre_gold`, `burgundy`, `slate`, `neutral`).
- Territory state: `_secured`, `_contested`, `_neutral` — appended only if per-state variants are authored (optional per territory).
- LOD: `_lod0`, `_lod1`, `_lod2`. LOD0 is always highest fidelity.
- Size tiers (rendered vector assets): bare integer suffix `_20`, `_32`, `_64`, `_128`.
- Display density: `_2x` for high-DPI variants. `_mobile` for mobile-reduced atlases.

**Anti-patterns** (never): camelCase / PascalCase asset names, version strings in filenames (use git), non-descriptive enumeration (`tex_1.png`), spaces.

### Texture Resolution Tiers

All resolutions are **power-of-two** in both axes — hard constraint (ETC2 compression requires it; non-PoT will fail compression or be padded).

| Asset | 1x Resolution | Mobile-reduced | Lossless? | Notes |
|---|---|---|---|---|
| Globe diffuse | 4096×2048 | 2048×1024 | Yes | Equirectangular |
| Globe normal | 2048×1024 | 1024×512 | Yes | Mountains, coasts, grid only |
| Per-territory overlay | 512×512 | 256×256 | Yes | ~150-200 instances |
| Unit token texture | 256×256 | 128×128 | Yes | One per faction state per mesh |
| Building textures | 512×512 | 256×256 | Yes | Town hall + capital, color-coated |
| UI icon atlas (1x) | 512×512 | — | Yes | All 30-40 icons at 20px display |
| UI icon atlas (2x) | 1024×1024 | — | Yes | High-DPI variant for 40px display |
| Sigil atlas (64px) | 512×512 | — | Yes | All 7 sigils |
| Sigil atlas (128px) | 1024×1024 | — | Yes | Large display contexts |
| Sigil atlas (32px) | 256×256 | — | Yes | Small contexts (token overlay, minimap) |
| Pattern overlay | 256×256 (tileable) | 128×128 | Yes | Geometric, must tile seamlessly |

**No 2x upscale tier for world textures** — UI assets have `_2x` variants for high-DPI rendering only. World textures do not scale beyond their authored size.

### Texture Memory Budgets

Compressed sizes target the 2 GB mobile ceiling. ETC2 is the universal compression format (Web + Android via WebGL2; iOS via ASTC override at export).

| Texture | Dimensions | Format | Compressed | Notes |
|---|---|---|---|---|
| Globe diffuse | 4096×2048 | ETC2 RGB | ~8 MB | No alpha; saves 33% vs RGBA |
| Globe normal | 2048×1024 | ETC2 RGB | ~2 MB | RGB normal, no alpha |
| Territory overlay (per tile) | 512×512 | ETC2 RGBA | ~128 KB | Alpha for territory edge blending |
| UI icon atlas | 1024×512 | ETC2 RGBA | ~256 KB | All icons packed |
| Sigil atlas | 1024×512 | ETC2 RGBA | ~256 KB | 7 sigils |
| Pattern overlay atlas | 1024×256 | ETC2 RGBA | ~64 KB | 6 faction patterns + 1 contested cross-hatch (not faction-assigned) |
| Unit token face atlas | 512×512 | ETC2 RGBA | ~128 KB | Covers all 4 base token types |

**Total GPU-resident texture VRAM: ~19 MB** (fits comfortably in mobile budget).

**Territory overlay tile streaming** (eviction strategy — required):
- **GPU-resident maximum**: 40 tiles (~5 MB)
- **CPU streaming cache**: 60 tiles (~7.5 MB)
- Tiles loaded based on camera frustum + one-ring border (territories adjacent to viewport)
- Tiles evicted when territory exits two-ring border zone
- On-demand disk load latency target: ≤ 1 frame at 60fps (16.6ms)
- **Implementation dependency**: custom `TileStreamingManager` node — gameplay-programmer / engine-programmer responsibility

### LOD Authoring Expectations

LOD applies only to 3D meshes. Terrain is texture-driven (no terrain mesh).

| Asset class | LOD required? | Method |
|---|---|---|
| Globe sphere mesh | No | Single low-poly singleton |
| Unit token meshes (4 types) | Yes — 3 levels | Hand-authored in Blender |
| Town Hall, Capital marker | Yes — 3 levels | Hand-authored |
| UI assets, sigils, patterns | No | 2D / vector / texture-based |

**LOD level specs** (hand-authored — Godot's auto-LOD corrupts silhouette-defining geometry like the cavalry wedge profile):

| Level | Polygon target | Viewing context |
|---|---|---|
| LOD0 | 100% (authoring target) | Camera close (territory zoom) |
| LOD1 | ~40% of LOD0 | Mid zoom (regional view) |
| LOD2 | ~15% of LOD0 | Distant (world zoom; near-billboard) |

### Polygon Count Budgets per Asset

Hard caps. Validated against the 200 mobile draw-call budget.

| Asset | LOD0 (tris) | LOD1 (tris) | LOD2 (tris) |
|---|---|---|---|
| Infantry token | ≤ 300 | ≤ 100 | ≤ 40 |
| Cavalry token | ≤ 400 | ≤ 160 | ≤ 60 |
| Artillery token | ≤ 400 | ≤ 160 | ≤ 60 |
| Neutral garrison | ≤ 300 | ≤ 100 | ≤ 40 |
| Town Hall | ≤ 600 | ≤ 200 | ≤ 60 |
| Capital marker | ≤ 800 | ≤ 250 | ≤ 80 |

**Globe sphere**: 64 latitude × 128 longitude segments = ~16,384 triangles. Single draw call. Normal map carries terrain detail; no geometric subdivision needed for terrain features.

Tokens are kept low deliberately: at world-zoom distances tokens are read by silhouette and color — geometric detail is wasted budget. Visual interest lives in painted texture, not mesh.

### Export Settings & Importer Constraints

**Color space**: sRGB for all diffuse/UI/pattern textures; **Linear for normal maps** (sRGB curve corrupts normal direction vectors).

**Mipmaps**:
- Globe textures, territory overlays, unit token textures, building textures: **Yes**
- UI icons, sigil atlases, pattern overlays: **No** (pixel-exact rendering; mipmaps blur edges)

**Texture filtering**:
- World-space textures (globe, territories, tokens, buildings): **Linear**
- UI icons, sigil atlases (in UI context), pattern overlays: **Nearest-neighbor**
- Sigil atlases (rendered in 3D space onto tokens): **Linear** (non-integer scaling)
- **Anisotropic filtering**: 4× on globe diffuse + normal map only (sufficient given painted softness; 8×/16× not required)

**Alpha handling**: **Straight alpha everywhere** (Godot 4 CanvasItem and StandardMaterial3D under Compatibility expect this). Premultiplied alpha is not used.

**Compression** (ETC2 universal — set via Godot `.import` sidecars committed to git):

- World-space textures: ETC2
- Globe diffuse: ETC2 RGB (no alpha)
- Globe normal: ETC2 RGB
- iOS export: ASTC override per Godot's per-platform export presets

**Web export** does NOT support BPTC/BC7 reliably; ETC2 is the safe Compatibility-renderer cross-platform format.

**Globe equirectangular seam**: handle via mesh UV split (duplicate edge vertices at longitude 0/360 with UV 0.0 and 1.0 respectively). **NOT** via shader wrap mode (`Repeat` causes seam artifacts). This is a mesh-authoring requirement.

> **Godot 4.6 verification flag**: 4.4 changed `FileAccess` return types; 4.5/4.6 may have refined texture import options. Verify ETC2 compression mode selector in the 4.6 editor against older docs before bulk import.

### Material & Shader Architecture

**Compatibility renderer hard restrictions** (must not be designed for):
- No compute shaders, no compute particle systems (use `CPUParticles3D`)
- No SDFGI, no SSIL, no volumetric fog
- No Forward+ cluster lighting
- SSAO only at "very low" quality, avoid at performance-critical zoom
- No screen-space glow effects until Godot 4.6 Compatibility behavior is verified

**Material strategy** (binding architectural pattern):

| Asset | Material slots | Strategy |
|---|---|---|
| Globe sphere | **1 master shader** | Per-territory state encoded in `Texture2D` LUT shader uniform; 1 draw call regardless of territory count |
| Unit tokens | 1 per `MultiMesh` batch | `MultiMeshInstance3D` with `INSTANCE_CUSTOM` for per-instance faction color, contested flag, pattern index |
| Town Hall, Capital | 1 each | Per-instance faction color via `INSTANCE_CUSTOM` |
| UI elements | 1 per atlas | Stock Godot `CanvasItem` shader; no custom shaders for standard UI |

**Realistic peak draw calls** (with this architecture):
- Globe layer: 1
- Unit tokens: 15-25 (most faction-state-mesh combinations have zero instances at any moment)
- Settlement markers: 6 max (2 types × 3 LODs)
- UI: 20-30 (atlas-based)
- **Total: well under 200 mobile ceiling** with substantial headroom

**Territory saturation shader** (reads from LUT): single fragment-pass operation. Reads territory state → blends between secured / contested / neutral → composites pattern overlay (when colorblind mode toggled via global shader uniform). No compute required. **CPU-side dependency**: state writer that updates the LUT each frame when ownership changes (gameplay-programmer responsibility).

**Capital Conquest spotlight** (Section 2 mood implementation): directional light cone tightening + per-territory brightness boost via the saturation LUT. **No screen-space glow** until 4.6 Compatibility verified.

### Performance Budget Allocation

Frame budget at 60fps target = 16.6 ms. Reserve ~4-6 ms for game logic and AI; ~10-12 ms for rendering.

**Draw-call allocation** (mobile-first):

| Category | Mobile | Web | Notes |
|---|---|---|---|
| Globe sphere | 1 | 1 | Single master shader |
| Territory overlay tiles (max simultaneous) | 30-40 | 80-100 | Eviction-managed |
| Unit tokens | 20-30 | 60-80 | Batched via MultiMesh |
| Settlement markers (Town Hall + Capital) | 10-15 | 30-40 | Batched by type |
| UI (CanvasLayer — HUD, icons, panels) | 20-30 | 50-60 | Atlas-based |
| Decorative globe elements | 10-20 | 30-40 | Reserved budget |
| Post-process / screen-space | 5 | 10 | Limited under Compatibility |
| **Headroom (must preserve)** | **40+** | **100+** | Never plan to fill the ceiling |

**Memory ceiling**: 2 GB mobile.

| Category | Estimated VRAM |
|---|---|
| All textures (compressed) | ~19 MB |
| Engine runtime, scene tree, audio, GDScript heap | ~100-200 MB |
| OS / browser overhead (Web target) | ~300-500 MB |
| **Practical available for game content** | **~1.2-1.4 GB** |

The game is texture-light relative to the ceiling. OS/browser overhead is the floor that must be preserved.

### Web Export & Download Strategy

The entire game downloads to a browser before play. Total download budget must be designed explicitly.

| Bundle | Estimated download (gzip-compressed transfer) | Notes |
|---|---|---|
| Globe textures (diffuse + normal) | ~6-7 MB | Already ETC2-compressed |
| Territory overlay tiles (all 200) | ~18-20 MB | **Lazy-load after initial screen** as separate `.pck` ResourcePack |
| UI atlases (icons, sigils, patterns) | ~0.5 MB | Tiny |
| Unit token + settlement textures | ~0.5 MB | Tiny |
| Game code + scenes | ~2-5 MB | GDScript compiles at runtime |
| Audio (placeholder reservation) | ~10 MB | TBD |
| **Estimated total** | **~30-35 MB** | Target: under 50 MB for acceptable initial load |
| **Initial download (with lazy-load split)** | **~12-15 MB** | Recommended pattern |

**Implementation dependency**: territory tile bundle as a separate Godot `ResourcePack`, loaded via `ResourceLoader` after the initial game screen appears. **engine-programmer integration task.**

### Asset Pipeline Rules

**Directory structure:**

```
/assets/
  source/          # Editable sources (.kra, .psd, .svg, .blend) — committed, NOT imported by Godot
    textures/
    meshes/
    sigils/
    icons/
  art/             # Engine-ready assets — imported by Godot
    textures/
    meshes/
    ui/
  vfx/             # Particle effect resources
  shaders/         # .gdshader files
```

The `_source/` directory is committed to git but NEVER in a Godot resource path. Godot's import system watches `assets/art/` only.

**Source file version control**: For solo-dev / current project stage:
- Commit source files (`.kra`, `.psd`, `.svg`, `.blend`) to git **without LFS** initially
- Add a `.gitattributes` file pre-tagging large binaries for future LFS migration
- Migrate to Git LFS when total source repo size approaches **200 MB**
- Revisit at Tier 2 milestone

**Delivery file rules:**
- All `.png`, `.glb`, and their `.import` sidecars are committed to git
- `.import` sidecars are **mandatory** in version control — they encode compression and import settings; consistency across machines requires them
- Never commit `.godot/imported/` cache directory (machine-local, gitignored by default)

**Pipeline tools:**
- Godot built-in atlas packer (via `SpriteFrames` or `AtlasTexture`) for sprite assembly
- Custom Godot import preset files (`.tres`) — committed, one preset per asset category, enforces consistent compression and filtering
- No external atlas packer required at this asset volume

**Validation checklist before commit** (artist responsibility):

1. Texture dimensions are power-of-two in both axes
2. Import settings match the category preset (open Import dock, confirm compression = ETC2, filter, mipmap)
3. Compressed file size in Import dock ≤ category budget (Texture Memory Budgets table)
4. Mesh triangle count at LOD0 ≤ Polygon Count Budgets cap (Godot mesh import statistics or Blender face count)
5. Asset name follows snake_case + correct category prefix
6. No non-PoT dimensions, no embedded alpha where unneeded, no PBR channels (metallic/roughness) on hand-painted assets
7. Project runs in **Compatibility renderer** (not Forward+) and asset renders correctly before commit

**Future task** (recommended at Tier 2): pre-commit hook script that automates dimension and naming-convention validation. Flag to technical-director for consideration before any team artist is added.

---

## 9. Reference Direction

References are additive — no two point in exactly the same direction. The set collectively covers globe-scale aesthetic, terrain grain, faction cartography, UI/typography, settlement and capital architecture, sigil/heraldry, and animation feel. For each reference: what to **take**, what to **avoid**, which pillar it serves, and where it appears in the bible.

### Reference 1 — EmpireCities / "ed-globe" 3D Globe Style

*Source: [JDix90/EmpireCities](https://github.com/JDix90/EmpireCities) — primary visual reference for the globe layer.*

**Take from it**: The approach of rendering geography as a constructed physical object — terrain tiles that read as distinct material zones (stone, earth, forest canopy) rather than elevation-tinted heightmap washes. Specifically: discrete, geometry-lifted terrain cells that cast real shadows on their neighbors, producing a tactile sense of surface relief without photorealistic shading. This is the primary model for how Empire Globe's terrain grain should feel at the strategic zoom level.

**Avoid / diverge from**: Any tendency toward low-poly facet-flash — the clean, angular silhouette that reads as "indie 3D board game" rather than "physical artifact." Empire Globe terrain cells must carry texture detail and material imperfection (variation in parchment tone, hand-inked edge lines) so they read as hand-crafted objects, not procedurally extruded polygons.

**Pillar served**: Pillar 1 — Geography Is Strategy. The terrain cell geometry IS the strategy layer; legibility of terrain type from surface material is load-bearing.

**Where it shows up**: Section 6 (Globe as Object, Biome Vocabulary, Terrain & Environment Geometry from Section 3), and the *Geography Has Grain* principle in Section 1.

### Reference 2 — National Geographic / Times World Atlas Physical Maps

*Source: 1950s–1980s print editions — physical-map cartography tradition.*

**Take from it**: The precise cartographic convention of warm parchment lowlands shading to cool stone-blue at elevation, with a hard inked contour line defining the transition — *not* a smooth gradient. Specifically, relief communicated through hatching direction rather than photographic shadow: lines run down-slope, cluster at ridges, thin on plateaus. This hatching logic translates directly to Empire Globe's terrain texture normals and edge-darkening rules for mountain and highland zones.

**Secondary take**: ocean coloring convention — deep navy at open sea transitioning through cobalt to pale aquamarine at continental shelves. Provides the exact palette anchor for Empire Globe's ocean material.

**Avoid / diverge from**: The full cartographic data density of these atlases — political borders, longitude/latitude grids, city labels, bathymetric soundings, all layered simultaneously. Empire Globe's globe must be read in motion at variable zoom under faction color overlays. Strip the reference to material language only. **No lat/long grids on the globe surface, no text embedded in terrain.**

**Pillar served**: Pillar 4 — Legible Complexity. The atlas tradition solves the exact problem Empire Globe faces: communicating geography type, elevation, and political ownership simultaneously without visual collision.

**Where it shows up**: Section 4 (Color System palette anchors), Section 6 (Biome Vocabulary, Mountain Highland hatching, Coastal Lowland tone), ocean navy / parchment lowland colors.

### Reference 3 — Settlers of Catan (Physical Board Game)

*Source: First and second edition physical components.*

**Take from it**: The principle that game objects earn their tactility through surface variety at close range — each hex tile type (grain, ore, forest, pasture) has a distinct material texture and color temperature that reads at a glance, even without the number token. Specific technique: a slightly raised tile border with a shadow cast onto the adjacent tile, creating physical separation that reinforces territory boundary legibility. For Empire Globe, this translates to a visible, slightly beveled territory border seam that casts a micro-shadow — not a flat 2D overlay, but a carved-edge boundary between territories.

**Avoid / diverge from**: The bright, saturated, sun-bleached primary palette of Catan's base game tiles. Catan's colors read as cheerful tabletop family game; Empire Globe's palette is historical cartography — desaturated terrain base tones with faction saturation earned through control. **The warmth and tactility are the lesson; the specific hues are not.**

**Pillar served**: Pillar 5 — Ownership Feels Real. The beveled territory seam is the primary visual signal that boundaries are physical facts, not UI overlays.

**Where it shows up**: Section 3 (Territory & Border Geometry — incised V-channels), Section 6 (Settlement clusters), and *Earned Color* applied to claiming states.

### Reference 4 — Painted Lead Miniatures Tradition

*Source: Perry Miniatures, Osprey Publishing military figure plates, Warhammer Historical (NOT current GW tournament style).*

**Take from it**: The specific lighting model of a primed, base-coated, washed, and highlighted miniature — ambient occlusion pooling in recesses, a single directional highlight on the topmost surface plane, a thin edge-highlight line on hard corners. This three-pass lighting language (shadow wash / base coat / edge highlight) is the direct model for how Empire Globe's unit tokens, building models, and capital silhouettes are shaded. It is a *rendering convention*, not photographic lighting — it reads as "hand-painted object" at any zoom level.

**Specific concrete rule**: recessed areas (undercuts on shield rims, gaps between tower battlements, the seam between a dome and its drum) must carry an occlusion shadow at least **two stops darker** than the base coat.

**Avoid / diverge from**: Extreme gore-detail and hyper-saturated base paint schemes of competitive tabletop miniature painting (GW tournament style). Empire Globe unit tokens are strategic counters, not display pieces — legible as silhouette and faction color first, painted-weight detail second. No gratuitous surface ornament that competes with the faction color read.

**Pillar served**: Pillar 2 — Every Strategic Move Has Weight. Tokens rendered as physical miniatures communicate that placing a unit is a committed, weighted act, not dragging a UI icon.

**Where it shows up**: Section 5 (Unit Token Design Language — painted lead material treatment, brushstroke directionality, sigil-stamped bases), the *Committed Weight* principle.

### Reference 5 — Portolan Chart Tradition

*Source: 15th–17th century Mediterranean navigational charts; Catalan and Genoese schools specifically.*

**Take from it**: The heraldic wind rose and rhumb-line network as compositional grammar — not for literal use on the globe, but as the source language for faction sigil design. Portolan charts place bold heraldic shields at coastal cities with no apology for their graphic flatness against the detailed coastline. The shields are not rendered in perspective or given material depth; they are **flat declarations of sovereignty on a detailed surface**. This two-register coexistence (flat heraldic symbol on detailed cartographic ground) is the exact language for how faction sigils and Capital marker face-incised sigils sit on Empire Globe's globe surface — flat, bold, heraldically constructed, never 3D-rendered.

**Specific construction rule from the Catalan school**: faction sigils use no more than three charges (elements within the shield), divided fields use straight party lines (not curves), and the color convention follows heraldic tincture rules (metal on color, color on metal — never color on color). Directly applicable to the six Empire Globe faction colors when generating crests.

**Avoid / diverge from**: The decorative marginalia of portolan charts — sea monsters, allegorical wind cherubs, elaborate compass roses with calligraphic flourishes. These read as ornamental cartographic nostalgia. Empire Globe's sigil language must be strict and heraldically functional, **not decorative-historical pastiche**.

**Pillar served**: Pillar 5 — Ownership Feels Real. A sigil built from heraldic grammar reads as a declaration of sovereignty with historical weight, not a game logo.

**Where it shows up**: Section 5 (Sigil & Heraldry System — closed shapes, bilateral/rotational symmetry, straight lines + arcs only), Section 4 (Faction Palette historical references), the *Earned Color* principle.

### Reference 6 — JDix90/OfTheGalaxy (Conditional / Future Use)

*Source: [JDix90/OfTheGalaxy](https://github.com/JDix90/OfTheGalaxy) — applies ONLY if RPG or dungeon-style gameplay is later introduced (post-MVP).*

**Status**: This reference is **out of scope for MVP** and conditional on future content scoping. Empire Globe's MVP is a pure territory-control strategy system. If and when post-MVP content introduces RPG-style territory exploration, dungeon encounters, or character-level interaction within a territory (e.g., as part of a campaign mode or expansion), OfTheGalaxy becomes the primary visual reference for that content layer.

**Take from it (when activated)**: The visual language for character-scale exploration content within a strategic territory — how figures, environments, and loot are rendered when the camera moves below the strategic zoom into a tactical or narrative encounter.

**Avoid / diverge from (when activated)**: Any aesthetic that conflicts with the locked artifact rule from Section 1. RPG/dungeon content must continue to read as part of the same physical-artifact world — not as a stylistic break into a different game's aesthetic. The painted-lead, cut-stone-block, ink-on-linen vocabulary must persist into any encounter content.

**Revisit trigger**: When campaign mode is formally scoped, OR when post-MVP content explicitly introduces below-strategic-zoom gameplay. At that point: pull this reference into active use, validate against the locked Sections 1-5 rules, and update this section.

**Pillar served**: TBD — depends on which Empire Globe pillars the future content prioritizes. Likely Pillar 5 (Ownership Feels Real) extended into a more granular ownership scope.

**Where it shows up**: Currently, nowhere. Activated only on future content trigger.

### Reference Boundary — What Is NOT a Reference

These are commonly-cited references for the genre that are **explicitly excluded** from Empire Globe's visual vocabulary. Naming them here gives the team specific language for production reviews ("that's trending Civ" is faster and less personal than "this doesn't fit the style").

- **Civilization VI** — The most explicitly forbidden direction. Civ VI's exaggerated proportions, saturated building silhouettes, and illustrative flat-shading communicate *approachable strategy game*. Empire Globe communicates weight and consequence. Any asset that reads as Civ VI–adjacent must be revised.

- **Hearts of Iron IV / Europa Universalis IV** — Data density over visual legibility. Paradox's grand strategy aesthetic treats the map as an information dashboard and sacrifices material presence. Empire Globe's globe must be tactile first, informational second. The Paradox map aesthetic (flat color fills, thin vector borders, icon-heavy overlays) is the **opposite** of the physical-artifact rule.

- **Risk / Warzone Digital** — The pure color-block territory abstraction is too stripped of material language. Risk's *legibility* is the correct target for territory color read; Risk's actual aesthetic (flat plastic board with no terrain texture) is not. Empire Globe must have terrain grain *beneath* the faction color.

- **Google Earth / Satellite-Imagery Map Games** (e.g., Conflict of Nations, early War Thunder map layers) — Photorealistic globe rendering is explicitly forbidden per Section 1. Satellite imagery carries zero hand-craft intention and reads as simulation — the opposite of the physical-artifact rule.

- **Total War Campaign Map** — Solves a similar problem (strategic map with tactile terrain) but at the wrong register. Total War's aesthetic anchors to "epic diorama viewed from above" — soft atmospheric haze, hero-unit animations, cinematic color grade. Empire Globe's globe is *an object held in the hand*, not a battlefield panorama. Total War's camera drama and hero-unit pageantry must not enter the globe layer. Strategic decisions in Empire Globe are quiet and consequential, not theatrical.

---
