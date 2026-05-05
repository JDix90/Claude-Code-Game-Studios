# Technical Preferences

<!-- Populated by /setup-engine. Updated as the user makes decisions throughout development. -->
<!-- All agents reference this file for project-specific standards and conventions. -->

## Engine & Language

- **Engine**: Godot 4.6
- **Language**: GDScript
- **Rendering**: Compatibility renderer (MANDATORY — required for Web + mobile export; Forward+ does NOT export to web)
- **Physics**: Jolt (Godot 4.6 default; likely unused for grid-logical gameplay — flag if rigid bodies are introduced)

## Input & Platform

<!-- Written by /setup-engine. Read by /ux-design, /ux-review, /test-setup, /team-ui, and /dev-story -->
<!-- to scope interaction specs, test helpers, and implementation to the correct input methods. -->

- **Target Platforms**: Web browser (primary, all tiers); iOS + Android (Tier 3+, deferred)
- **Input Methods**: Mouse + Keyboard (web), Touch (mobile)
- **Primary Input**: Mouse + Keyboard
- **Gamepad Support**: None
- **Touch Support**: Full (required when mobile tiers begin)
- **Platform Notes**:
  - **ENet does NOT work in Web export** — multiplayer must use WebSocket or WebRTC peers in Godot 4.
  - **iOS prerequisites**: macOS + Apple Developer account ($99/year) + Xcode toolchain + code signing. Treat iOS support as a separate 2-week milestone when Tier 3 is reached.
  - **Compatibility renderer constraints**: No compute shaders, limited overdraw budget, reduced shader feature set. Validate every shader and effect against Compatibility from day one — do NOT prototype in Forward+ and assume it will port.
  - **Cross-input UI**: Touch and mouse paths must coexist once mobile is in scope. No hover-only interactions, no fine-pixel-target UI elements.

## Naming Conventions

- **Classes**: PascalCase (e.g., `TerritoryController`)
- **Variables/Functions**: snake_case (e.g., `move_unit`, `claim_territory`)
- **Signals**: snake_case past tense (e.g., `territory_claimed`, `unit_moved`)
- **Files**: snake_case matching class (e.g., `territory_controller.gd`)
- **Scenes**: PascalCase matching root node (e.g., `TerritoryView.tscn`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_UNITS_PER_TERRITORY`, `MIN_UNITS_TO_CLAIM`)

## Performance Budgets

- **Target Framerate**: 60 fps (web/desktop); 30-60 fps acceptable (mobile)
- **Frame Budget**: 16.6 ms (60 fps); 33.3 ms (30 fps mobile fallback)
- **Draw Calls**: 200 (mobile) / 500 (web) / 1000 (desktop) — strict ceilings under Compatibility renderer
- **Memory Ceiling**: 2 GB (mobile target); desktop/web TBD when target hardware specs are locked
- **Notes**: These are budgets, not targets to fill. The geography-conforming grid and globe rendering are the primary draw-call risks — budget them generously and leave headroom for UI overlays and unit tokens.

## Testing

- **Framework**: GdUnit4 (modern Godot 4 testing framework with fluent assertions)
- **Minimum Coverage**: TBD when systems begin implementation (target: 80%+ on logic systems — formulas, claiming rules, win conditions; lower on visual/UI)
- **Required Tests**: Balance formulas, gameplay systems (claiming logic, occupation rule, win conditions), networking (when added in Tier 2)
- **CI Command**: `godot --headless --script addons/gdUnit4/bin/GdUnitCmdTool.gd` (verify exact command when GdUnit4 is installed)

## Forbidden Patterns

<!-- Add patterns that should never appear in this project's codebase -->
- [None configured yet — add as architectural decisions are made]

## Allowed Libraries / Addons

<!-- Add approved third-party dependencies here. -->
<!-- ONLY add libraries when active integration begins, not speculatively. -->
- [None active yet — GdUnit4 to be added when test setup begins]

## Architecture Decisions Log

<!-- Quick reference linking to full ADRs in docs/architecture/ -->
- [No ADRs yet — use /architecture-decision to create one]

## Engine Specialists

<!-- Written by /setup-engine when engine is configured. -->
<!-- Read by /code-review, /architecture-decision, /architecture-review, and team skills -->
<!-- to know which specialist to spawn for engine-specific validation. -->

- **Primary**: godot-specialist
- **Language/Code Specialist**: godot-gdscript-specialist (all .gd files)
- **Shader Specialist**: godot-shader-specialist (.gdshader files, VisualShader resources)
- **UI Specialist**: godot-specialist (no dedicated UI specialist — primary covers all UI)
- **Additional Specialists**: godot-gdextension-specialist (GDExtension / native C++ bindings only — not anticipated for this project)
- **Routing Notes**: Invoke primary for architecture decisions, ADR validation, and cross-cutting code review. Invoke GDScript specialist for code quality, signal architecture, static typing enforcement, and GDScript idioms. Invoke shader specialist for material design and shader code (especially the Carved Empire territory saturation shader, which must work in Compatibility renderer). Invoke GDExtension specialist only when native extensions are involved.

### File Extension Routing

<!-- Skills use this table to select the right specialist per file type. -->
<!-- If a row says [TO BE CONFIGURED], fall back to Primary for that file type. -->

| File Extension / Type | Specialist to Spawn |
|-----------------------|---------------------|
| Game code (.gd files) | godot-gdscript-specialist |
| Shader / material files (.gdshader, VisualShader) | godot-shader-specialist |
| UI / screen files (Control nodes, CanvasLayer) | godot-specialist |
| Scene / prefab / level files (.tscn, .tres) | godot-specialist |
| Native extension / plugin files (.gdextension, C++) | godot-gdextension-specialist |
| General architecture review | godot-specialist |
