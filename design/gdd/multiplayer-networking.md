# Multiplayer Networking

> **Status**: Complete — CD-GDD-ALIGN REVISED 2026-05-04
> **Author**: User + Agents
> **Last Updated**: 2026-05-04
> **Implements Pillar**: 4 (Decisive Inputs, primary infrastructure); supports 2 (Placement is the Puzzle), 3 (Ownership Feels Real)

## Overview

The Multiplayer Networking system is the transport and state-synchronization layer that lets two players inhabit the same Empire Globe match from separate browsers in real time. It does three things and only three things: it establishes and maintains the network connection between the two clients, it propagates gameplay state changes between them, and it arbitrates the timing-sensitive races that arise when both players act simultaneously. It does not evaluate gameplay rules, store gameplay state, or make any design decisions — it is the wire across which other systems' decisions travel.

The system is built on Godot 4.6's `WebSocketMultiplayerPeer` (ENet is forbidden on Web export per the project's technical preferences; browser tabs cannot bind WebSocket server sockets, so neither player's browser can act as a host directly). The MVP topology is **relay-and-clients**: a dedicated relay process — a headless Godot export running on a small VPS with a TLS certificate — acts as the authoritative server. Both players connect to the relay over `wss://` as pure rendering clients. The relay runs Territory State, Game Session Lifecycle, Win Condition Tracker, and all gameplay logic; clients send intent RPCs and render the authoritative state stream they receive in return. WebRTC peer-to-peer is a Tier 2 candidate for lower latency once the relay-based MVP is shipped and operational data justifies migration.

The system owns the connection lifecycle that Game Session Lifecycle (#1) already specifies: the relay raises `peer_connected` / `peer_disconnected` signals that drive Session's `CONNECTING → PLAYING` transition; it enforces the connection timeout (TK-2) and reconnect grace period (TK-3); it emits the `match_cancelled` reasons (`"timeout"`, `"both_disconnected"`) that Session and UI Shell observe. State synchronization is server-authoritative: the relay receives state-change events (`ownership_changed`, `gold_changed`, `territory_contested`, etc.) from the gameplay systems running on it and broadcasts them to both clients via `@rpc("authority", ...)`. Player intent flows in the opposite direction — each client's clicks are sent as RPCs (`request_claim`, `request_unit_move`, `request_concede`) which the relay validates and either applies or rejects with a per-peer `_send_*_rejected` response.

The race arbitration that Territory Claiming (#13) defers here (OQ-CL-RACE) is resolved by the server-authority model itself: there are no races *between clients* because there is only one source of truth — the relay. Two simultaneous claim attempts arrive at the relay as two RPCs — whichever the relay processes first wins; the second is reflected back as a `CONTESTED` state per Territory State's existing rules. This is the network architecture's load-bearing simplification: by routing all gameplay through a single authoritative process, the GDD avoids the entire complexity surface of timestamp comparison, deterministic tiebreakers, and lockstep simulation. The trade-off accepted is the operational responsibility of running the relay (small but ongoing) and a single point of failure (the relay process). Tier 2 may revisit via WebRTC P2P once the relay-based architecture has shipped and proven its assumptions.

Multiplayer Networking is invisible when it works and catastrophic when it fails. The success criterion for this GDD is not that players feel anything when it operates correctly — it is that the gameplay GDDs above it (Combat, Unit Movement, Territory Claiming) can be authored as if state is shared and timing is consistent, and Multiplayer Networking quietly makes that assumption true.

## Player Fantasy

> **Load-bearing creative principle: Trust in the Board.** This system has no positive fantasy of its own. What it has is a *responsibility* — to keep the board the player and their opponent see in agreement, action by action, second by second, for the entire match. Every other GDD's fantasy depends on this one principle holding. Future revisions of this GDD must defend it; new mechanisms (latency indicators, network status chrome, performance overlays) that erode "the player never thinks about networking" should be rejected as Pillar-4-incompatible.

This system has no positive player fantasy of its own — when networking works, players never think about it; they think about the empire they're building and the opponent they're outmaneuvering. The fantasy this system *protects* is one of **trust in the board**: every claim resolves cleanly, every order registers when issued, every territory's owner is the same on both screens, and a session begun is a session that can be finished.

The player should never feel:
- Input lag between clicking a territory and seeing the claim begin
- "Ghost" actions where their command appeared to register but did nothing
- Ownership desync where they believe they hold a territory their opponent has already taken
- Mid-match disconnects that erase a 20-minute campaign with no recovery
- The slow creeping doubt that the game state on their screen disagrees with reality

Other systems' fantasies depend entirely on this layer holding. Pillar 4's "Decisive Inputs" promise is undeliverable if commands take seconds to confirm. UI Shell's "Commander's Certainty" — particularly the near-concede save anchor — collapses if the territory counts behind the modal disagree with the opponent's display. Territory Claiming's CONTESTED-as-presence-state tension collapses if both players can momentarily believe they own the same territory. The head-to-head fantasy requires both players to be looking at the same board; networking is what makes that true.

*Pillars served (by enabling other systems to serve them): 4 (Decisive Inputs, primary infrastructure), 2 (Placement is the Puzzle), 3 (Ownership Feels Real)*

## Detailed Design

### Core Rules

#### Transport & Topology

**MN-1 — Relay process setup.** The MVP relay is a Godot 4.6 headless export running on a public VPS:

```gdscript
# Relay startup (headless Godot)
var peer := WebSocketMultiplayerPeer.new()
var err := peer.create_server(PORT, "*")  # PORT = TK-MN-1, default 9080
if err != OK:
    OS.alert("Relay startup failed: " + error_string(err))
    return
multiplayer.multiplayer_peer = peer
```

The relay binds on `0.0.0.0` (`"*"`), accepts connections from both player clients, and runs Territory State, Game Session Lifecycle, Win Condition Tracker, Combat, Territory Claiming, and Win Condition logic. TLS termination uses `wss://` via a reverse proxy (nginx/Caddy + Let's Encrypt) — the relay process itself speaks `ws://`; the proxy handles certificates. **SPIKE-MN-1**: validate Godot headless `create_server()` reliability under sustained 2-client connection.

**MN-2 — Player client setup.** Both player browsers connect identically:

```gdscript
var peer := WebSocketMultiplayerPeer.new()
var err := peer.create_client("wss://relay.empireglobe.example:443")
multiplayer.multiplayer_peer = peer
```

Both clients are pure rendering/input clients. Neither has authoritative gameplay state; both receive state via RPCs and send intent RPCs in return.

**MN-3 — Authority model.** The relay is the sole authority for ALL gameplay state and logic. Both clients are symmetric — neither has latency advantage; both pay 1 RTT for action confirmation.

| Component | Runs on |
|---|---|
| Territory State writes (`register_claim`, `resolve_contest`) | Relay only |
| Game Session Lifecycle | Relay only |
| Win Condition Tracker | Relay only |
| Combat resolution | Relay only |
| Territory Claiming logic (presence, eligibility, occupation) | Relay only |
| Unit Movement simulation | Relay only (per MN-14) |
| Rendering (Globe View, HUD, Victory Screen, animations) | Both clients |
| Input gathering | Each client (its own player only) |
| Territory State *read mirror* | Both clients (replicated copy) |

#### Match Initiation

**MN-4 — Match initiation flow (room-code lobby on relay).**
1. Player A navigates to "Host Match." Client sends `request_create_room()` to relay. Relay returns a 6-character `room_code: String` (e.g., `"K7F2QX"`).
2. Player A's UI displays the room code with a "Copy" button. Player A shares it out-of-band.
3. Player B navigates to "Join Match" and enters the room code. Client sends `request_join_room(room_code)` to relay.
4. Relay validates: room exists, room is awaiting a second player. On match: assigns Player B to the room, sends `_rpc_room_filled(faction_assignment)` to both clients.
5. Both clients send `_rpc_client_ready()`. Relay emits `peer_connected(faction_id)` for both, internally — Game Session running on relay receives both confirmations and transitions `CONNECTING → PLAYING` per its C.3.3.
6. Relay broadcasts `_rpc_match_started(faction_ids)` to both clients. Match begins.

Faction assignment: Player A is faction slot 0; Player B is faction slot 1. The pre-match setup (which faction each slot plays — e.g., "Vermilion Empire") is captured in the room creation payload.

#### State Synchronization

**MN-5 — State sync protocol (snapshot + signal-driven deltas).** When a client connects (or reconnects), relay sends a full Territory State + Gold snapshot via `@rpc("authority", "call_remote", "reliable") _rpc_territory_state_snapshot(records: Array)`. Client must process the snapshot before applying any delta RPCs (gated by `_state_snapshot_received: bool`). After snapshot, ongoing deltas flow as event-driven RPCs:

| Signal Source | Replication RPC | Channel |
|---|---|---|
| Territory State `ownership_changed` | `_rpc_ownership_changed(territory_id, old_owner, new_owner, status)` | reliable |
| Territory State `territory_contested` | `_rpc_territory_contested(territory_id, contesting_faction_id)` | reliable |
| Game Session `gold_changed` | `_rpc_gold_changed(faction_id, new_amount)` | reliable |
| Win Condition `victory_achieved` | `_rpc_victory_achieved(winner_faction_id, reason)` | reliable |
| Game Session `match_started` / `match_ended` / `match_cancelled` | corresponding `_rpc_*` | reliable |
| Combat resolved (display feedback) | `_rpc_combat_resolved(territory_id, winner_faction_id, attacker_losses, defender_losses)` | reliable |
| Unit position update (when MN-14 unblocks) | `_rpc_unit_position_update(unit_id, cell_id, path_progress)` | unreliable_ordered |
| Heartbeat ping/pong | `_rpc_ping(server_time_ms)` / `_rpc_pong(echo_time_ms)` | unreliable |

On client, replication RPCs apply state to the local Territory State / Game Session mirror and re-emit the equivalent Godot signals locally — code that subscribes to `ownership_changed` works identically on relay and client.

#### Player Intent RPCs

**MN-6 — Player intent RPCs (client → relay).** All use `@rpc("any_peer", "call_remote", "reliable")`:

| RPC | Parameters | Validated by relay |
|---|---|---|
| `request_claim(territory_id, faction_id)` | territory, claiming faction | Faction matches sender peer ID; territory NEUTRAL or eligible per Territory Claiming C.4; match state PLAYING |
| `request_pass_through(territory_id, faction_id)` | territory, faction | Faction matches sender; territory has active claim prompt for faction |
| `request_unit_move(unit_id, dest_cell_id, faction_id)` | unit, destination | Faction matches sender; unit owned by faction; destination valid |
| `request_concede(faction_id)` | conceding faction | Faction matches sender; match PLAYING |
| `request_recruit_infantry(faction_id, count)` | faction, quantity | Faction matches sender; gold sufficient; capital not enemy-occupied |

Relay processes RPCs in arrival order — second-arrival of conflicting actions becomes CONTESTED per Territory State rules. Race arbitration (Territory Claiming OQ-CL-RACE) is **resolved by the single-source-of-truth model** — no timestamp comparison or tiebreaker needed.

#### Connection Lifecycle

**MN-7 — Handshake + heartbeat.**
- **Handshake (after WebSocket connect)**: Client sends `_rpc_hello(protocol_version, faction_slot)`. Relay validates `protocol_version == NetworkProtocol.VERSION`; on mismatch, sends `_rpc_reject("version_mismatch")` and closes peer. On match, sends `_rpc_welcome(server_time_ms)` for clock display sync (NOT used for gameplay arbitration).
- **Heartbeat**: Relay sends `_rpc_ping(server_time_ms)` to each client every `HEARTBEAT_INTERVAL_SECONDS` (TK-MN-2, default 5 s). Client replies `_rpc_pong(echo_time_ms)`. Relay tracks `last_pong_received_at` per peer; missing pong for `DISCONNECT_TIMEOUT_SECONDS` (TK-MN-3, default 10 s) triggers MN-8.
- Heartbeat RPCs use `unreliable` — silence is the signal, not a missed packet.

**MN-8 — Disconnect detection + reconnect grace.**
- Relay detects disconnect via `peer_disconnected` signal OR heartbeat timeout. Relay records `disconnect_time_unix`, transitions network-layer `CONNECTED → RECONNECTING`, emits `peer_disconnected(faction_id)` to Game Session. Game Session begins TK-3 (30s) grace countdown.
- During grace: relay continues running gameplay simulation. Disconnected player's units freeze (no AI; Game Session C.3.4).
- Client attempts reconnect: every `RECONNECT_RETRY_INTERVAL_SECONDS` (TK-MN-4, default 3 s), client calls `create_client(saved_relay_url)`. On success, sends `_rpc_hello(protocol_version, faction_slot)` plus `room_code` to rejoin. Relay recognizes faction_slot+room_code as reconnect, sends fresh state snapshot.
- Grace expiry: Game Session emits `victory_achieved(other_faction_id)` per its C.3.4. Network layer transitions to `MATCH_CONCLUDED`.
- **Browser refresh = disconnect**: a player refreshing the tab triggers WebSocket close; reconnect flow restores state via snapshot. There is no special "rejoin with state" path — reconnect IS that path.

**MN-9 — Cancellation paths.**
- `match_cancelled("timeout")`: TK-2 (60s) expires in CONNECTING before both players join. Relay closes any partial connections, releases room.
- `match_cancelled("both_disconnected")`: both grace periods expire. Game Session emits the signal; relay transitions to `OFFLINE` for that room.
- Client `connection_failed("connect_timeout")`: client's `create_client` doesn't establish within timeout. UI displays error; Game Session never enters CONNECTING for this client.

#### Validation, Tick Rate, Determinism

**MN-10 — Relay-side RPC validation.** Every intent RPC must pass before being applied. Failure = silent reject + log (no `_rpc_rejected` to sender, to avoid exposing validation boundary to cheating clients):
- Sender identity: `multiplayer.get_remote_sender_id()` matches peer ID registered for `faction_id`
- Match state: `PLAYING`
- Faction ownership: `faction_id` is one of two participating factions
- Action legality: per-action rules (claim eligibility, gold sufficiency, etc.)
- Rate limit: ≤ `MAX_RPCS_PER_SECOND_PER_PEER` (TK-MN-5, default 30) — excess silently dropped, warn log

Anti-cheat: relay is trusted infrastructure (project-controlled). Both player clients are untrusted. Relay-cheating risk is operational (someone gains access to the relay), not gameplay (players cannot tamper with the authority).

**MN-11 — Tick rate / send rate.** State updates are event-driven (no fixed tick) — `ownership_changed` RPC sent exactly once when ownership changes, not on a polling timer. Unit position (when MN-14 unblocks) capped at `POSITION_SYNC_HZ` (TK-MN-6, default 20 Hz) via `unreliable_ordered`. Intent RPCs are event-driven on input. Heartbeat at TK-MN-2.

**MN-12 — Determinism boundary.** No deterministic lockstep. Server-authoritative model: relay state is canonical, never diverges. Client state is a replicated mirror, may briefly lag during in-flight RPC, will converge. No client-side prediction in MVP — clicking "Claim" sends RPC, UI shows "pending" state, awaits relay confirmation (~1 RTT). At 150ms RTT, this is ~300ms perceived latency. See **Pillar 4 Validation** subsection below — this latency budget is the load-bearing pillar test for the entire GDD.

#### Pillar 4 Validation (Load-Bearing Pillar Test)

The no-prediction architecture in MN-12 is an MVP simplification that **may not deliver Pillar 4 (Decisive Inputs)** at realistic Internet latency. Pillar 4 is this GDD's primary pillar; if the architecture fails to deliver it, the architecture must change. This is a contingent-scope decision, NOT a polish item.

**SPIKE-MN-3 is the primary success criterion.** At 150 ms simulated RTT, claim-confirmation latency must feel responsive enough that players experience their actions as "decisive" rather than "delayed." If the spike fails:
- **ADR-MN-2 (client-side optimistic prediction) becomes mandatory MVP scope, not Tier 1.5.**
- Implementation expands by approximately 2 weeks for the rollback layer (show CONTESTED on click; revert if relay rejects within timeout window).
- Territory State and Territory Claiming must add rollback-aware state mutation — the rollback contract becomes a cross-system addendum.
- Schedule risk: this is a known branch, not a surprise — the team must be prepared to enter this branch at spike-time.

**SPIKE-MN-3 protocol must include**:
1. Realistic Internet RTT (50, 150, 300 ms) — not just localhost
2. A representative player workflow: hover over neutral territory, click Claim, observe response time
3. A blind playtest (player does not know which latency they're experiencing) to capture honest impressions
4. Pillar 4 acceptance: player reports the action felt "immediate" or "responsive," not "delayed" or "laggy," at 150 ms RTT

If the spike passes, MVP proceeds with no-prediction as designed and ADR-MN-2 stays Tier 1.5+. If it fails, the producer must be notified before any further gameplay implementation, and the optimistic-prediction scope must be added to the project plan.

**MN-13 — Local development test mode.** For two-machine-free testing:
1. Run relay locally: `godot --headless --main-pack relay.pck` on `ws://localhost:9080`.
2. Open two browser tabs to a locally-served Web export of the game.
3. Tab 1 hosts a room (creates room on local relay); tab 2 joins via the displayed code.
4. `ws://localhost` is browser-exempt from mixed-content blocking — no TLS needed locally.

Spike SPIKE-MN-2 validates this loop end-to-end before broader development relies on it.

#### Suspended Cross-System Gap

**MN-14 — Unit Movement replication SUSPENDED.** Unit Movement (#12) is marked SUSPENDED in `game-concept.md` pending real-time redesign. Position replication schema (MN-5's `_rpc_unit_position_update`) is documented but cannot be finalized until #12 specifies its own networking contract. This is a BLOCKING gap for visible unit movement in Tier 1 multiplayer. Tracked as **DG-MN-1** — joint network-programmer + gameplay-programmer review required before Unit Movement implementation begins.

#### Tab-Background Soft-Pause (MVP)

**MN-15 — Browser tab visibility-change soft-pause.** Web-first games experience tab-backgrounding as a baseline player behavior (email check, notification, brief context-switch). The strict heartbeat-timeout disconnect path (TK-MN-3 = 10 s) would forfeit a player's match for a 30-second tab-switch — directly contradicting the "Trust in the Board" principle (Section B) and the explicit anti-experience "Mid-match disconnects that erase a 20-minute campaign with no recovery."

**Soft-pause protocol (MVP-required, not Tier 1.5)**:

1. Client subscribes to browser visibilitychange via `JavaScriptBridge.eval()`:
   ```gdscript
   JavaScriptBridge.eval("""
     document.addEventListener('visibilitychange', () => {
       if (document.hidden) godotSendAway();
       else godotSendReturned();
     });
   """)
   ```
2. On `visibilitychange → hidden`: client sends `_rpc_player_away()` to relay BEFORE the browser throttles JS timers. This RPC is `reliable` so it arrives even under throttling delay.
3. On receipt: relay extends `DISCONNECT_TIMEOUT_SECONDS` for that peer to `AWAY_TIMEOUT_SECONDS` (TK-MN-9, default 300 s = same as ROOM_TIMEOUT_SECONDS). Heartbeat continues but slow heartbeats no longer trigger disconnect during the away window. Relay emits `peer_away(faction_id)` signal (new — Game Session can optionally pause its own elapsed-time counter).
4. On `visibilitychange → visible`: client sends `_rpc_player_returned()`. Relay restores normal `DISCONNECT_TIMEOUT_SECONDS`, emits `peer_returned(faction_id)`.
5. If the away window expires (5 minutes hidden): relay treats as standard disconnect; Game Session begins normal grace period.

**Opponent visibility**: when a player goes away, the opponent's UI displays a non-modal banner: "Opponent is away — match is paused." (Carved Empire register: "Opponent has stepped from the table." — final wording in UI Shell scope.) The banner dismisses on `peer_returned` or transitions to standard disconnect overlay if away expires.

This protocol resolves the Section B contradiction: backgrounding the tab IS a signal the player gave us, and we honor it. Forfeit only follows true silence (network drop, player closes tab) or extended away (300 s).

**Closes**: OQ-MN-5 (formerly Tier 1.5), DG-MN-3 (formerly known issue).

### States and Transitions

Network-layer state machine (distinct from Game Session's match state):

| State | Description | Concurrent GSL state |
|---|---|---|
| `OFFLINE` | No WebSocket peer; pre-connection idle | `PRE_MATCH` |
| `JOINING` | Client `create_client()` in progress; TCP/handshake not yet complete | `PRE_MATCH` |
| `IN_ROOM` | Connected to relay; waiting for second player to join room | `CONNECTING` (relay-side; first client is in CONNECTING from GSL's perspective) |
| `CONNECTED` | Both clients in room; handshake complete; snapshot delivered; gameplay live | `PLAYING` |
| `RECONNECTING` | One client dropped; grace period running; reconnect attempts in progress | `PLAYING` (GSL stays PLAYING during grace) |
| `DISCONNECTED_TERMINAL` | Grace expired without reconnect, OR both clients dropped, OR connection failed unrecoverably | `MATCH_OVER` (forfeit) or `PRE_MATCH` (cancel) |
| `MATCH_CONCLUDED` | `victory_achieved` received; gameplay stopped; awaiting `reset_session()` | `MATCH_OVER` |

**Transition table:**

| From | Trigger | Condition | To | Side effects |
|---|---|---|---|---|
| `OFFLINE` | Player initiates "Host" or "Join" | `create_client` issued | `JOINING` | Begin connect attempt |
| `OFFLINE` | `create_client` fails immediately | — | `OFFLINE` | Emit `connection_failed("server_unreachable")`; UI error |
| `JOINING` | `connected_to_server` fires | — | `IN_ROOM` | Send `_rpc_hello`; await `_rpc_welcome` + room confirmation |
| `JOINING` | Connect timeout | `CONNECTION_TIMEOUT_SECONDS` elapsed | `OFFLINE` | Emit `connection_failed("connect_timeout")` |
| `IN_ROOM` | `_rpc_room_filled` received | Both players in room | `CONNECTED` | Snapshot received; `_rpc_client_ready` sent; `peer_connected(faction_id)` to GSL |
| `IN_ROOM` | GSL emits `match_cancelled("timeout")` | TK-2 expired | `OFFLINE` | Close peer; release room |
| `CONNECTED` | `peer_disconnected` OR heartbeat timeout | — | `RECONNECTING` | `peer_disconnected(faction_id)` to GSL; begin reconnect retry (client side) or grace period (relay side) |
| `CONNECTED` | `_rpc_victory_achieved` received | Any win path | `MATCH_CONCLUDED` | Stop sending gameplay RPCs |
| `RECONNECTING` | Reconnect succeeds + snapshot acknowledged | Within grace | `CONNECTED` | `peer_connected(faction_id)` to GSL; cancel grace |
| `RECONNECTING` | Grace expires | No reconnect | `DISCONNECTED_TERMINAL` | GSL emits `victory_achieved(other_faction)` (forfeit) |
| `RECONNECTING` | Both clients drop simultaneously | Both grace periods expire | `DISCONNECTED_TERMINAL` | GSL emits `match_cancelled("both_disconnected")` |
| `DISCONNECTED_TERMINAL` | GSL transitions to MATCH_OVER | — | `OFFLINE` | Close any remaining WebSocket resources |
| `MATCH_CONCLUDED` | GSL `reset_session()` called | — | `OFFLINE` | Close peer cleanly (`multiplayer.multiplayer_peer = null`) |

**Prohibited transitions:** `CONNECTED → JOINING` (must pass through `OFFLINE`); `RECONNECTING → MATCH_CONCLUDED` directly (must pass through forfeit path → DISCONNECTED_TERMINAL).

### Interactions with Other Systems

| System | Direction | Interface | Owner | Hard / Soft |
|---|---|---|---|---|
| **#1 Game Session Lifecycle** | OUT (signals) | `peer_connected(faction_id)` / `peer_disconnected(faction_id)` / `connection_failed(reason)` | Networking owns; GSL consumes | **Hard** |
| **#1 Game Session Lifecycle** | IN (signals) | `match_cancelled(reason)` consumed → triggers OFFLINE; `match_started` / `match_ended` / `victory_achieved` (running on relay) → broadcast to clients via RPC | GSL emits on relay; Networking transports | **Hard** |
| **#8 Territory State** | IN (relay-side) | Relay's `ownership_changed` / `territory_contested` / `territory_state_initialized` signals trigger replication RPCs | Territory State emits on relay; Networking transports | **Hard** |
| **#8 Territory State** | OUT (client-side) | RPC handlers apply state to client mirror, re-emit local Godot signals | Networking applies; Territory State (client mirror) re-emits | **Hard** |
| **#13 Territory Claiming** | RACE arbitration | Resolved: relay processes intent RPCs in arrival order; second-arrival becomes CONTESTED. OQ-CL-RACE closed by this GDD. | Territory Claiming logic on relay; Networking delivers intent | **Hard** |
| **#14 Combat System** | Display only | Combat resolution runs on relay; results replicate as `_rpc_ownership_changed`. Optional `_rpc_combat_resolved` for damage-number / audio feedback display | Combat owns logic; Networking delivers display events | **Hard** for state; **Soft** for combat-event display RPC |
| **#12 Unit Movement** | **SUSPENDED — DG-MN-1** | Unit Movement GDD does not specify networking contract. Position-replication schema (MN-5) documented but unimplemented until #12 redesign. | **Joint review required** | **Hard, BLOCKING** |
| **#16 Win Condition Tracker** | Replication | Runs on relay only; `victory_achieved(winner, reason)` broadcast to clients via reliable RPC; client re-emits locally → UI Shell hides + Victory Screen activates | Win Condition emits on relay; Networking transports | **Hard** |
| **#21 UI Shell** | Indirect | UI Shell observes Game Session signals (peer_connected/disconnected, match_cancelled) — does NOT know whether running on relay or client. Concession `concede(faction_id)` routes through `request_concede` RPC. | Game Session is the interface intermediary | **Soft** (no direct coupling) |
| **#33 Victory Screen** | Indirect | Victory Screen observes `victory_achieved` and `match_ended` (replicated to client). `reset_session()` call from Victory Screen runs on the relay (Game Session entry point) — sent as `request_reset_session` RPC from client, OR called directly if running on relay. | Game Session intermediary | **Soft** |
| **#6 Input System** | None direct | Each client gathers its own player's input. Consuming gameplay system translates input → intent RPC. | Input owns gathering; consuming systems own translation | **Soft** |
| **#5 Save/Load** | None (MVP) | No mid-match save. Browser refresh = disconnect; reconnect path restores state via snapshot. | — | **None** |

### Flags Summary

#### ADRs Required After GDD Approval

| ID | Decision | Why |
|---|---|---|
| **ADR-MN-1** | Relay infrastructure choice (Godot headless vs. Node.js relay vs. managed service) | Operational ownership, language/maintenance choice, scaling path |
| **ADR-MN-2** | Client-side optimistic prediction (if playtest demands it) | 300ms RTT confirmation may feel sluggish; rollback prediction is the mitigation but adds complexity |
| **ADR-MN-3** | Unit Movement replication schema | DG-MN-1 — co-design with #12 GDD before Tier 1 multiplayer implementation |
| **ADR-MN-4** | Match initiation flow specifics (room codes vs. shareable URLs vs. lobby browser) | MVP picked room codes; needs production ops decision (code generation, expiry, abuse prevention) |
| **ADR-MN-5** | Relay deployment + ops responsibility | Who owns the relay process? Update cadence, monitoring, incident response |

#### BLOCKING Spike Validations

| ID | Question | Consequence if false |
|---|---|---|
| **SPIKE-MN-1** | Does Godot 4.6 headless `WebSocketMultiplayerPeer.create_server()` reliably handle 2-client connections under sustained gameplay load? | Relay implementation blocked; need alternative (Node.js + RPC bridge) |
| **SPIKE-MN-2** | Does `ws://localhost` two-tab loop work end-to-end with relay process for development? | Local dev workflow blocked |
| **SPIKE-MN-3** | At realistic Internet RTT (50–200ms), does the no-prediction event-driven RPC loop produce acceptable Pillar 4 "Decisive Inputs" feel for the Claim Territory action? | ADR-MN-2 (optimistic prediction) becomes mandatory |
| **SPIKE-MN-4** | Does `wss://` TLS termination via nginx/Caddy reverse proxy work cleanly in front of Godot headless WebSocket server? | Production deployment blocked |

## Formulas

Multiplayer Networking is mostly tuning constants (Section G) rather than computational formulas. The formulas below cover derived values and bandwidth budgeting — values that depend on the constants but produce useful design-check numbers.

### F-MN-1 — Reconnect attempts available within grace period

```
RECONNECT_ATTEMPTS_AVAILABLE = floor(RECONNECT_GRACE_PERIOD_SECONDS / RECONNECT_RETRY_INTERVAL_SECONDS)
```

| Variable | Definition | Default | Source |
|---|---|---|---|
| `RECONNECT_GRACE_PERIOD_SECONDS` | Grace period for reconnect | 30 s | Game Session TK-3 |
| `RECONNECT_RETRY_INTERVAL_SECONDS` | Time between client retry attempts | 3 s | TK-MN-4 |

**Output range**: 5–20 attempts under sane tunings (10–60 s grace, 3–6 s retry).
**Default calculation**: `floor(30 / 3) = 10` attempts within the 30-second grace.

If `RECONNECT_RETRY_INTERVAL_SECONDS > RECONNECT_GRACE_PERIOD_SECONDS`, the client gets zero attempts before forfeit — defensive validation: if this constraint would produce 0, force at least 1 attempt at half the grace period.

### F-MN-2 — Missed heartbeats before disconnect declaration

```
HEARTBEAT_MISSES_TO_DISCONNECT = ceil(DISCONNECT_TIMEOUT_SECONDS / HEARTBEAT_INTERVAL_SECONDS)
```

| Variable | Definition | Default |
|---|---|---|
| `DISCONNECT_TIMEOUT_SECONDS` | Time without pong before disconnect declared | 10 s (TK-MN-3) |
| `HEARTBEAT_INTERVAL_SECONDS` | Time between relay → client pings | 5 s (TK-MN-2) |

**Output range**: 1–10 (under sane tunings).
**Default calculation**: `ceil(10 / 5) = 2` missed heartbeats trigger disconnect declaration.

The number must be ≥ 2 to absorb single-packet loss (heartbeats are `unreliable`); 1 would produce false-positive disconnects on any dropped UDP packet.

### F-MN-3 — Initial state snapshot size estimate

```
SNAPSHOT_BYTES = TERRITORY_COUNT × BYTES_PER_TERRITORY_RECORD + GAME_SESSION_HEADER_BYTES
```

| Variable | Definition | Default | Range |
|---|---|---|---|
| `TERRITORY_COUNT` | Number of territories on the map | ~50–200 | Per Map Data |
| `BYTES_PER_TERRITORY_RECORD` | Serialized size of one TerritoryRecord (id + owner + status + contesting + flags) | ~200 bytes | 100–400 bytes |
| `GAME_SESSION_HEADER_BYTES` | Faction list + Gold reserves + match-start metadata | ~500 bytes | 200–1000 bytes |

**Output range**: ~10–80 KB per snapshot.
**Default at 100 territories × 200 bytes + 500 bytes**: `100 × 200 + 500 = 20,500` bytes ≈ **20 KB**.

A 20 KB snapshot over a 5 Mbps WebSocket connection is ~33 ms transfer time — well within the connection-confirmation budget. SPIKE-MN-1 should validate end-to-end snapshot delivery time at production-realistic territory counts.

### F-MN-4 — Steady-state bandwidth estimate (per client direction)

```
BANDWIDTH_BYTES_PER_SEC =
    (STATE_CHANGE_RATE × STATE_RPC_AVG_BYTES) +
    (HEARTBEAT_RATE × HEARTBEAT_RPC_BYTES × 2) +
    (INTENT_RPC_RATE × INTENT_RPC_AVG_BYTES) +
    (POSITION_SYNC_HZ × ACTIVE_UNITS × POSITION_RPC_AVG_BYTES)
```

| Variable | Definition | Default |
|---|---|---|
| `STATE_CHANGE_RATE` | Ownership/Gold/contest changes per second (peak) | ~2 events/s during sweep play |
| `STATE_RPC_AVG_BYTES` | Average state-change RPC payload | ~100 bytes |
| `HEARTBEAT_RATE` | 1 / TK-MN-2 | 0.2 Hz (5 s interval) |
| `HEARTBEAT_RPC_BYTES` | Ping or pong payload | ~50 bytes |
| `INTENT_RPC_RATE` | Player actions per second (peak) | ~1 action/s |
| `INTENT_RPC_AVG_BYTES` | Average intent RPC payload | ~80 bytes |
| `POSITION_SYNC_HZ` | Unit position update rate (when MN-14 unblocks) | 20 Hz (TK-MN-6) |
| `ACTIVE_UNITS` | Units actively moving | ~10 units (peak) |
| `POSITION_RPC_AVG_BYTES` | Position update payload | ~40 bytes |

**Default calculation (peak load, with unit position sync active)**:
- State: `2 × 100 = 200 B/s`
- Heartbeat: `0.2 × 50 × 2 = 20 B/s`
- Intent: `1 × 80 = 80 B/s`
- Position: `20 × 10 × 40 = 8,000 B/s`
- **Total ≈ 8.3 KB/s per client per direction** ≈ **66 kbps**

Without position sync (MVP without #12 unblocked): **~300 B/s ≈ 2.4 kbps**. Trivial bandwidth; relay can support thousands of concurrent matches at MVP scope.

### Non-formulas — explicitly out of scope

- Latency targets (RTT) → not under our control; depends on internet conditions; SPIKE-MN-3 measures empirically
- Specific port numbers, URL schemes → operational config, see Section G
- Protocol version increments → manual versioning, not formulaic
- Room code format / generation → Section G operational policy + ADR-MN-4
- Anti-cheat thresholds → mostly binary (valid/invalid) per MN-10; rate-limit threshold is a knob (TK-MN-5), not a formula
- Connection timeout (TK-2) → owned by Game Session GDD, not redefined here

## Edge Cases

**E-MN-1 — WebSocket TCP RST / abrupt close.** Same handling as graceful close: `peer_disconnected` fires; relay/client transition to `RECONNECTING`. The transport layer cannot distinguish "user closed tab" from "router rebooted" — both are "connection gone." Reconnect path handles either case. Log as `"peer disconnected (cause: TCP RST or close)"`.

**E-MN-2 — Room code collision (relay generates duplicate code).** Cannot occur: relay generates room codes in a CSPRNG namespace large enough that collisions are vanishingly unlikely (6 chars × 32 valid chars = ~10⁹ namespace; matches in flight ≤ ~1000). Defensive: relay checks generated code against active-room set; on collision (theoretical), regenerate up to 5 times before logging fatal `"room code namespace exhausted"`.

**E-MN-3 — Room code expires before second player joins.** Rooms have a `ROOM_TIMEOUT_SECONDS` lifetime (TK-MN-7, default 300 s). On expiry, relay closes the host's connection with `_rpc_room_expired()` and releases the code for reuse. Host client returns to `OFFLINE`; UI shows "Room expired — share a new code."

**E-MN-4 — Client sends an intent RPC before snapshot received.** Relay rejects (silently). Client's `_state_snapshot_received` flag must gate intent RPC emission — premature RPCs are a client-side bug; relay's silent reject prevents state corruption. Log at warn: `"intent RPC from peer [id] before snapshot — peer client bug?"`.

**E-MN-5 — Relay restart mid-match.** All connected clients receive `server_disconnected`; both transition to `RECONNECTING`. Reconnect attempts fail until relay returns. If grace period expires before relay returns: clients receive `match_cancelled("server_unreachable")` (relay's expected exit-time signal — relay must emit this if it's terminating gracefully). If relay crashes without warning: clients eventually time out; UI displays "Connection lost — match result unavailable." This is an MVP gap; **DG-MN-2** flags relay-crash recovery as Tier 2 work (state escrow / replay).

**E-MN-6 — Heartbeat pong arrives after disconnect declared.** Relay has already transitioned to `RECONNECTING`. Late pong is ignored (the disconnect path is already running). If the late pong is followed by a fresh `_rpc_hello`, that's a reconnect attempt — handled by MN-8.

**E-MN-7 — Reconnect with stale protocol version (relay was updated mid-match).** Relay rejects with `_rpc_reject("version_mismatch")` and closes the peer. Client UI shows "Server updated — please refresh to play." Match cannot continue. Game Session emits `match_cancelled("server_version_mismatch")` for the surviving connected client (if any). This is operationally avoidable: don't deploy relay updates while matches are in progress (deploy windows, drain mode).

**E-MN-8 — Reconnect with wrong faction slot.** Relay validates `faction_slot` from `_rpc_hello` against the slot the original disconnected peer held. Mismatch = reject (`"faction_slot_mismatch"`). Cannot impersonate the opponent on reconnect.

**E-MN-9 — RPC arrives with wrong sender peer ID.** Relay's MN-10 validation catches this: `multiplayer.get_remote_sender_id()` does not match the registered peer ID for `faction_id`. Silent reject + log.

**E-MN-10 — Browser tab background throttling (resolved by MN-15).** When a player's tab is backgrounded, browsers throttle JS timers to ~1 Hz. Without intervention, heartbeat pongs slow drastically and relay's heartbeat timeout (TK-MN-3 = 10 s) would trigger disconnect ~10 s after backgrounding — forfeiting the match for a 30-second tab-switch. **MN-15 resolves this** by sending `_rpc_player_away()` on `visibilitychange → hidden`, extending the relay's timeout to `AWAY_TIMEOUT_SECONDS` (TK-MN-9 = 300 s). DG-MN-3 closed.

**E-MN-11 — Mixed-content blocking (HTTPS-served game tries `ws://`).** Production must use `wss://`. If a player navigates to a misconfigured deployment (HTTPS page, `ws://` target), the browser blocks the connection. Client's `create_client` returns failure; UI shows "Connection blocked — contact support." Operational issue, not runtime. SPIKE-MN-4 validates `wss://` proxy.

**E-MN-12 — Outbound WebSocket blocked by NAT / corporate firewall.** Some networks block outbound `wss://` to non-standard ports. Relay should run on port 443 (standard HTTPS port) to maximize firewall compatibility. If even 443 is blocked, the player simply cannot play; UI shows "Connection failed." No MVP mitigation.

**E-MN-13 — Itch.io iframe sandbox restrictions.** Itch.io serves games inside `<iframe>`. The iframe must have appropriate `sandbox` attributes for WebSocket connections to work. Generally Itch.io permits this by default; SPIKE-MN-2 must validate the actual deployment configuration. If blocked: deploy elsewhere (own domain) or accept the limitation.

**E-MN-14 — Player closes tab during match.** Standard disconnect path. WebSocket closes cleanly; `peer_disconnected` fires; grace period begins. Other player has 30 s to wait; if no return, forfeit win.

**E-MN-15 — Both players close tabs simultaneously.** Both grace periods begin. Both expire without reconnect. Game Session emits `match_cancelled("both_disconnected")`. Relay cleans up the room. Neither player gets a "winner" status — the match is voided.

**E-MN-16 — Reconnecting client requests `_rpc_hello` while another reconnect is mid-flight.** Defensive: relay tracks `_reconnect_in_progress: Dictionary` keyed by faction_slot. Second `_rpc_hello` from same slot rejects (`"reconnect_already_in_progress"`). Prevents reentry corruption from rapid retries.

**E-MN-17 — Out-of-order RPC delivery.** Cannot occur on `reliable` channel — Godot's reliable RPC preserves order per peer. On `unreliable_ordered`, Godot drops older packets in favor of newer; this is the desired behavior for position updates. On `unreliable` (heartbeat), order doesn't matter — silence is the signal.

**E-MN-18 — Oversized packet (potential DoS).** Godot's `WebSocketMultiplayerPeer` has implicit per-packet size limits. Relay should explicitly cap inbound packet size at `MAX_INBOUND_PACKET_BYTES` (TK-MN-8, default 64 KB — large enough for state snapshots with margin, small enough to prevent memory exhaustion). Larger inbound packets: drop + disconnect peer with `_rpc_reject("oversized_packet")`.

**E-MN-19 — Slow client falls behind state stream.** WebSocket has TCP-level backpressure; if the client cannot consume RPCs fast enough, the relay's send buffer fills and `peer.put_packet()` returns an error. Relay's behavior: log warning, drop the slow client (treating as effectively-disconnected). Real-time game cannot tolerate persistent backpressure. Triggers the standard disconnect / grace period path.

**E-MN-20 — Clock skew between relay and client.** Relay and clients have no shared real-time clock. The `_rpc_welcome(server_time_ms)` provides a one-time offset for display purposes only (Game Session elapsed-time render). Drift over a 30-minute match is negligible at human-perceptible scales (~milliseconds). Gameplay is never gated on shared time — only on event ordering, which is enforced by relay-as-authority.

**E-MN-21 — Player B tries to join Room A's code while Player A is cancelling host.** Race resolved by relay-side serialization: `request_join_room(code)` and `request_close_room()` are processed in arrival order. If close arrives first, the room is gone; B's join fails with `"room_not_found"`. If join arrives first, B is admitted; A's subsequent close becomes a forfeit (A leaves a populated room → grace period begins for A).

**E-MN-22 — Two clients connect to same room code (concurrent join).** Relay enforces room capacity (2 slots) atomically. Second client's `request_join_room` checks `room.client_count < 2` before admitting; on race, second-arrival's check fails and the third connection is rejected with `"room_full"`. Cannot have 3+ clients in a 2-player room.

## Dependencies

### Upstream — Systems Multiplayer Networking Depends On

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **#1 Game Session Lifecycle** | Provides match state machine, signals to broadcast, entry points to call | Networking emits `peer_connected` / `peer_disconnected` / `connection_failed` to GSL. Networking observes GSL's `match_started`, `match_ended`, `match_cancelled`, `victory_achieved` (running on relay) and broadcasts them. | **Hard** |
| **#8 Territory State** | Provides authoritative state to replicate | Networking observes `ownership_changed`, `territory_contested`, `territory_state_initialized` on relay → emits replication RPCs. | **Hard** |
| **#13 Territory Claiming** | Defines claim eligibility, contest rules | Networking transports `request_claim` intent; Territory Claiming validates and applies on relay. Race arbitration delegated here (OQ-CL-RACE resolved). | **Hard** |
| **#14 Combat System** | Defines combat resolution | Combat runs on relay; Networking transports results via `_rpc_ownership_changed` (state) + `_rpc_combat_resolved` (display). | **Hard** for state replication |
| **#16 Win Condition Tracker** | Detects victory | Win Condition runs on relay; emits `victory_achieved`; Networking broadcasts via `_rpc_victory_achieved`. | **Hard** |
| **#2 Faction Data** | Provides faction IDs, names | Networking uses faction_id for peer-faction registration; faction names resolved on client for display. | **Hard** for ID validation |

### Downstream — Systems That Depend on Multiplayer Networking

| System | Direction | Interface | Hard / Soft |
|---|---|---|---|
| **All gameplay systems (#1, #8, #13, #14, #16)** | Run on relay; depend on Networking to be the transport | Without Networking, these systems can run only in single-player or local-hot-seat mode (which is out of MVP scope per real-time revision). | **Hard** — networking is foundational infrastructure |
| **#21 UI Shell** | Indirect — observes Game Session signals that flow through Networking | Sees `peer_connected` / `peer_disconnected` indirectly via Game Session. Concession routes through Networking via `request_concede`. | **Soft** (no direct API) |
| **#33 Victory Screen** | Indirect — receives `victory_achieved` and `match_ended` via Networking-replicated signals | `reset_session()` call is sent as an intent RPC to the relay. | **Soft** |
| **#6 Input System** | Each client gathers input locally; consuming systems translate to intent RPCs | No direct interface; consumers (Territory Claiming, Game Session, etc.) own the translation. | **Soft** |

### Indirect / Cross-Cutting Concerns

- **DevOps / Hosting** — relay process must run on a publicly-accessible VPS with a TLS certificate. Operational responsibility (deployment, monitoring, incident response) is owned outside this GDD; ADR-MN-5 captures it.
- **Security / Anti-cheat** — relay is trusted infrastructure (project-controlled); clients are untrusted. All gameplay RPCs validated server-side per MN-10. Host-cheating risk is zero with relay-as-authority (vs. host-and-client architectures where it would be present).
- **Save/Load (#5)** — no mid-match persistence in MVP. Browser refresh = disconnect; reconnect path restores state via snapshot, not via local save.
- **Localization** — connection-state UI strings (room codes, error messages) are localization surfaces; standard `tr()` lookup applies.

### Bidirectional-Dependency Audit

| This GDD says | Verify in target GDD |
|---|---|
| Networking emits `peer_connected` / `peer_disconnected` / `connection_failed` to Game Session | ✅ `game-session-lifecycle.md` C.3.1–C.3.4 references these signals |
| Networking transports `concede(faction_id)` via `request_concede` RPC | ⚠ `game-session-lifecycle.md` says UI Shell calls `concede()` directly — needs revision noting that on the client side, this routes through `request_concede` RPC to the relay |
| Networking replicates `ownership_changed` from Territory State | ⚠ `territory-state-system.md` Interactions table — verify Networking is listed as consumer |
| Networking resolves Territory Claiming OQ-CL-RACE | ⚠ `territory-claiming.md` OQ-CL-RACE — should be marked RESOLVED with reference to MN-6 |
| Networking transports `victory_achieved` from Win Condition Tracker | ⚠ `win-condition-tracker.md` — verify Networking listed as transport layer |
| Networking interfaces with #12 Unit Movement (DG-MN-1) | ⚠ `unit-movement.md` is SUSPENDED — joint redesign required |
| Reset_session() flows through `request_reset_session` RPC | ⚠ `victory-screen.md` and `ui-shell.md` — verify reset_session call path acknowledges multiplayer routing |

⚠ markers identify cross-GDD revisions needed during `/review-all-gdds`. None block MVP GDD authoring. **DG-MN-1 (Unit Movement)** is the only one that blocks implementation.

## Tuning Knobs

| ID | Knob | Default | Safe Range | Affects | Notes |
|---|---|---|---|---|---|
| **TK-MN-1** | `RELAY_PORT` | 9080 (dev), 443 (prod) | Dev: 1024–65535; Prod: 443 (HTTPS) recommended | Port the relay binds for incoming WebSocket connections | Port 443 maximizes firewall compatibility in production. Non-443 ports may be blocked on corporate networks. |
| **TK-MN-2** | `HEARTBEAT_INTERVAL_SECONDS` | 5 s | 2 – 30 | Time between relay → client pings (MN-7) | Below 2 s: bandwidth-wasteful for `unreliable` keepalive. Above 30 s: disconnect detection too slow for real-time RTS. |
| **TK-MN-3** | `DISCONNECT_TIMEOUT_SECONDS` | 10 s | 5 – 60 | Time without pong before disconnect declared (MN-7) | Must be ≥ 2× `HEARTBEAT_INTERVAL_SECONDS` to absorb single-packet loss (F-MN-2). |
| **TK-MN-4** | `RECONNECT_RETRY_INTERVAL_SECONDS` | 3 s | 1 – 10 | Time between client reconnect attempts (MN-8) | Below 1 s: hammers relay during outage. Above 10 s: too few attempts within grace period (F-MN-1). |
| **TK-MN-5** | `MAX_RPCS_PER_SECOND_PER_PEER` | 30 | 10 – 100 | Rate-limit cap on intent RPCs (MN-10) | Below 10: legitimate fast-clickers may be rate-limited during sweep play. Above 100: DoS protection is weak. |
| **TK-MN-6** | `POSITION_SYNC_HZ` | 20 | 10 – 30 | Unit position update rate (MN-11; MN-14 SUSPENDED) | Below 10: visible stutter in unit movement. Above 30: bandwidth waste; humans cannot perceive >30Hz position updates at typical screen refresh rates. |
| **TK-MN-7** | `ROOM_TIMEOUT_SECONDS` | 300 s (5 min) | 60 – 1800 (1 min – 30 min) | Lifetime of an unfilled room (E-MN-3) | Below 60 s: hosts share code, second player may not arrive in time. Above 1800 s: room codes accumulate, abandoned rooms hold relay resources. |
| **TK-MN-8** | `MAX_INBOUND_PACKET_BYTES` | 65,536 (64 KB) | 16,384 – 262,144 (16 KB – 256 KB) | Per-packet inbound size cap on relay (E-MN-18) | Floor protects against trivial DoS. Ceiling sized to accommodate maximum state snapshot (F-MN-3 ~80 KB worst case) with margin. |
| **TK-MN-9** | `AWAY_TIMEOUT_SECONDS` | 300 s (5 min) | 60 – 900 (1 min – 15 min) | Extended disconnect timeout when peer is in tab-background away state (MN-15) | Below 60 s: forfeit-on-quick-context-switch problem returns. Above 900 s: abandoned-but-tab-still-open matches hold relay resources too long. |

### Tuning Authority

| Knob | Owner | Modification Process |
|---|---|---|
| TK-MN-1 | DevOps Engineer | Operational config (deployment) |
| TK-MN-2, TK-MN-3, TK-MN-4 | Network Programmer | Adjust based on observed RTT distributions and disconnect-rate telemetry; coordinate with Game Session GDD's TK-3 grace period |
| TK-MN-5 | Network Programmer + QA Lead | Raise only if observed legitimate clicks are being rate-limited |
| TK-MN-6 | Network Programmer + Gameplay Programmer | Tied to Unit Movement GDD when DG-MN-1 unblocks |
| TK-MN-7 | UX Designer + Network Programmer | Lobby experience question primarily |
| TK-MN-8 | Network Programmer + Security Engineer | DoS-defense calibration |

### Excluded from Tuning

The following are NOT tuning knobs — they are architectural contracts:

- Server-authoritative model (MN-3) — not a knob; Tier 2 may revisit
- WebSocket transport choice (MN-1/MN-2) — not a knob; Tier 2 may add WebRTC
- Reliable channel for state RPCs (MN-5) — not a knob; required for state correctness
- Snapshot-then-deltas state sync model (MN-5) — not a knob; required for correctness on join/reconnect
- Silent-reject anti-cheat policy (MN-10) — design rule, not a tuning value
- Two-player capacity per room (MN-4) — fixed in MVP; Tier 2 expansion is a separate design

## Visual/Audio Requirements

Multiplayer Networking is infrastructure — visual and audio output is limited to connection-state feedback. The actual gameplay visuals/audio are owned by the gameplay GDDs they replicate.

### Tonal Register for Network UI (Locked Constraint)

All player-facing networking strings (error messages, status text, room code labels, lobby chrome, banners) MUST be authored in the Carved Empire register. Technical vocabulary — "server," "relay," "RPC," "connection," "WebSocket," "host," "client," "peer," "ping" — is **forbidden** in player-facing copy. This is the locked tonal constraint that all V-MN, A-MN, and UI-MN text must respect.

Period-framed alternatives (illustrative; final copy authored by Narrative Director + UX Designer in coordination):
- "Server unreachable" → "Contact with the campaign archive is lost"
- "Connecting to relay..." → "Restoring contact with the front..."
- "Connection failed" → "The dispatch did not arrive"
- "Server updated — please refresh" → "The campaign archive has been revised — please refresh to continue"
- "Room code" → "Dispatch Cipher" / "Campaign Seal" / "Letter of Marque"
- "Heartbeat / ping" → never user-facing (silent infrastructure)

The room code presentation (V-MN-3) is the player's **first** contact moment with the game's tone — a 6-character ASCII string in a copy-paste box framed as "Room Code" reads as Discord/Among-Us vernacular and breaks Carved Empire at the worst possible moment. The cipher framing protects this.

This constraint applies equally to error messages: a player who sees "Connection failed: WebSocket peer disconnected" has been kicked out of the world the rest of the game establishes. Period framing keeps them inside it even when things go wrong.

### Visual Requirements

**V-MN-1 — Connection-state UI surfaces** (owned by UI Shell or pre-match flow, specified here for behavior):

| State | What the player sees |
|---|---|
| `OFFLINE` (pre-match) | Main menu — "Host Match" / "Join Match" buttons |
| `JOINING` | Spinner + "Connecting to relay..." |
| `IN_ROOM` (host side, awaiting client) | Room code displayed prominently with "Copy" button + "Waiting for opponent..." |
| `IN_ROOM` (client side, joining) | "Joining room..." |
| `CONNECTED` | Connection-state UI dismisses; gameplay HUD takes over |
| `RECONNECTING` | Full-viewport overlay: "Connection lost — reconnecting... [N seconds remaining]" with a countdown that mirrors Game Session's grace period (TK-3) |
| `DISCONNECTED_TERMINAL` | Error screen: "Connection lost — match ended." Routes to main menu after acknowledgment |
| `MATCH_CONCLUDED` | No special UI — Victory Screen takes over per its own GDD |

**V-MN-2 — Reconnecting overlay tone.** The reconnecting overlay covers gameplay (the player cannot interact with the now-stale game state). Carved Empire register: not a frantic "RECONNECTING!" banner — a calm "Restoring contact with the front..." with a brass-toned spinner. Period-flavored. The countdown is honest: "30 seconds remaining" (not gamified).

**V-MN-3 — Room code display (period framing required).** The room code is the primary action element of the host's pre-match wait state — and the player's first contact with the game's tone. It must be:
- Framed within the Carved Empire register per the Tonal Register constraint above. The label is NOT "Room Code" — final naming is owned by UI Shell + Narrative + Art Bible coordination, candidates include "Dispatch Cipher," "Campaign Seal," "Letter of Marque." The 6-character string is the *content* of the cipher; the *frame* must be period.
- Large enough to read at conversation distance (font size at least 1.5× body face)
- Selectable for copy (text input or `<input readonly>` pattern)
- Accompanied by a "Copy" button (MVP minimum; share-link button is Tier 1.5) — button label also period-framed: "Copy Cipher" or similar
- Unambiguous in character set: avoid `0/O/I/1` confusables — use a 32-char alphabet (0-9 minus 0/1, A-Z minus O/I) or simply A-Z minus O,I

**V-MN-4 — No in-gameplay network indicators in MVP.** Latency indicators (ping display, "good/poor connection" icons) are deliberately absent in MVP. Networking aspires to invisibility. Tier 1.5+ may add ping display as a polish item.

### Audio Requirements

**A-MN-1 — Connection-loss audio cue.** On transition `CONNECTED → RECONNECTING`: a subtle, low-register audio cue (~200 ms). NOT alarmist. Carved Empire: a distant bell, a quill paused. Distinct from victory/defeat audio. The audio anchors the player's attention to the new overlay without panic.

**A-MN-2 — Connection-restored audio cue.** On transition `RECONNECTING → CONNECTED`: a brief affirmative tone (~150 ms). Brass register; companion to A-MN-1 (the bell resuming, the quill returning). The ambient gameplay audio resumes after this cue.

**A-MN-3 — Connection-failed audio cue.** On `DISCONNECTED_TERMINAL`: a final, low-register tone (~300 ms). Period-flavored: a closing book, a seal pressed in finality. Distinct from Victory Screen audio (which is the verdict-stinger, not a defeat-by-disconnect).

**A-MN-4 — No audio for handshake / pings / heartbeats.** These run silently. They are infrastructure, not events the player is meant to hear.

### Cross-References

| Concern | Owner | Status |
|---|---|---|
| Reconnecting overlay visual treatment (parchment? brass spinner?) | Art Bible | Pending — pattern parallels UI Shell modal scrim and Victory Screen parchment |
| Connection-state audio cues final selection | Audio Director (future GDD) | Specifications above are requirements; final selection deferred to Audio Feedback (#23, Tier 1.5) |
| Room code character set + format | Network Programmer + UX Designer | Discussed in V-MN-3; final choice locked in MN-4 implementation |

## UI Requirements

The UI surfaces required by Multiplayer Networking are pre-match (host/join flow), in-match (reconnect overlay), and post-match (disconnect error screen). Detailed visual specs are in Section H; this section covers layout, accessibility, web-platform compliance, and localization-readiness.

### Required UI Surfaces (MVP)

| Surface | Owner | Persistence |
|---|---|---|
| **Main menu** | Pre-match flow (separate GDD or main-menu system, not yet authored) | Pre-match only |
| **"Host Match" / room code display screen** | Pre-match flow + this GDD's MN-4 | `IN_ROOM` (host) |
| **"Join Match" / code entry screen** | Pre-match flow + this GDD's MN-4 | `IN_ROOM` (client) |
| **Connecting spinner** | Pre-match flow + this GDD's V-MN-1 | `JOINING` |
| **Reconnecting overlay** | Owned by this GDD (UI Shell may render it; Networking emits the state signal) | `RECONNECTING` |
| **Disconnect error screen** | Pre-match flow / main menu | `DISCONNECTED_TERMINAL` (terminal) |

### Layout Requirements

**UI-MN-1 — Reconnecting overlay covers the full viewport.** During `RECONNECTING`, the player cannot interact with the gameplay scene (state is stale). The overlay is full-viewport with a centered status block. The HUD continues to render behind the overlay (frozen-state visible) but is not interactive — the overlay's scrim covers it visually.

**UI-MN-2 — Room code display is the focus of the host's pre-match screen.** No other action competes for attention. "Cancel" / "Back to menu" affordance exists but is visually subordinate. Room code is centered, large.

**UI-MN-3 — Code entry input has no autocomplete, autocorrect, or auto-capitalize.** Player types the literal characters of the code. `<input>` attributes: `autocomplete="off" autocorrect="off" autocapitalize="off" spellcheck="false"`.

**UI-MN-4 — Connection error messages are specific and actionable.** Generic "Connection failed" is forbidden. Use the specific reason: "Server unreachable," "Connection timed out," "Server updated — please refresh," "Room expired — request a new code," etc.

### Web Platform Compliance

**UI-MN-5 — All UI works without hover.** Touch / mobile do not have hover. Room code "Copy" button must work on tap; reconnect overlay must be readable without hover-revealed details.

**UI-MN-6 — Touch targets meet 44×44 px minimum.** "Host Match," "Join Match," "Copy," "Cancel," "OK" — all action buttons enforce this floor.

**UI-MN-7 — Compatibility renderer constraints.** Pre-match UI and reconnect overlay run in Compatibility renderer. No compute shaders. Total UI Shell + Networking UI draw call budget: ≤ 30 (HUD ~10, modal ~5, reconnecting overlay ~5, pre-match ~10).

**UI-MN-8 — iframe focus fallback.** Itch.io iframe context: keyboard focus may require a click into the iframe. The "Host Match" / "Join Match" buttons must be mouse/touch-clickable as the keyboard-focus-independent path. The "Paste room code" input must accept a click before keyboard input — standard browser focus behavior.

### Accessibility Requirements

**UI-MN-9 — Connection-state announcements.** Screen readers must announce state changes: "Connecting to relay," "Waiting for opponent," "Connected — match starting," "Connection lost — reconnecting," "Connection failed." MVP minimum: ARIA live regions for status text. Tier 1.5+: structured screen reader integration via Godot 4.5/4.6 AccessKit.

**UI-MN-10 — Room code accessibility.** Code must be announced to screen readers character-by-character (e.g., "K-7-F-2-Q-X" not "kayseven..."). Use `aria-label` with each character separated by spaces or pauses.

**UI-MN-11 — Text contrast.** Connection-state text must meet WCAG AA (4.5:1 body, 3:1 large). The reconnecting overlay's scrim contributes to background contrast — verify against final scrim alpha.

**UI-MN-12 — Reconnecting countdown reduced motion.** The countdown timer is text-only; no animation that flashes > 3 Hz. Reduced motion: no spinner animation; replace with static "..." text.

### Localization Readiness

**UI-MN-13 — All connection-state strings string-table-fetched.** No hard-coded literals in scene files. Variable substitution (countdown seconds, error reasons) resolves at render time.

**UI-MN-14 — Error reason strings localized per locale.** Each `connection_failed` reason and each `match_cancelled` reason has a localization key. MVP English-only; structure is locale-table-ready.

## Acceptance Criteria

Each criterion is testable pass/fail. **BLOCKING** = must pass for MVP. **ADVISORY** = ship-blocker only at QA Lead's discretion.

### Connection Lifecycle

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-CONN-01** | Relay successfully accepts WebSocket connection from a Godot Web export client over `ws://localhost:9080`. | Spike validation (SPIKE-MN-1, SPIKE-MN-2) + GdUnit4 integration test | BLOCKING |
| **AC-MN-CONN-02** | Two clients connecting to a single room are admitted; third client to the same room is rejected with `"room_full"`. | GdUnit4 integration test (3-peer harness) | BLOCKING |
| **AC-MN-CONN-03** | Connection timeout (TK-2 = 60 s) in `IN_ROOM` triggers `match_cancelled("timeout")` from Game Session; relay closes the half-room and frees the code. | GdUnit4 integration test (mock timer) | BLOCKING |
| **AC-MN-CONN-04** | Both clients confirmed and snapshot delivered → Game Session transitions `CONNECTING → PLAYING`; `match_started(faction_ids)` emitted. | GdUnit4 integration test | BLOCKING |
| **AC-MN-CONN-05** | Protocol version mismatch in `_rpc_hello` → relay sends `_rpc_reject("version_mismatch")` and closes peer; client UI displays "Server updated — please refresh." | GdUnit4 integration test | BLOCKING |

### State Synchronization

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-SYNC-01** | On `peer_connected`, relay sends `_rpc_territory_state_snapshot(records)` containing all territories. Client populates local Territory State mirror before any delta RPCs are processed. | GdUnit4 integration test | BLOCKING |
| **AC-MN-SYNC-02** | After `ownership_changed` fires on relay, both clients (including client mirror) receive `_rpc_ownership_changed` and re-emit local `ownership_changed` signal within 1 RTT. | GdUnit4 integration test | BLOCKING |
| **AC-MN-SYNC-03** | After `gold_changed(faction, amount)` on relay, the corresponding faction's client receives `_rpc_gold_changed`; opponent's client also receives it but the local HUD discards it (per UI Shell GUS-3). | GdUnit4 integration test | BLOCKING |
| **AC-MN-SYNC-04** | After `victory_achieved(winner, reason)` on relay, both clients receive `_rpc_victory_achieved` reliably; HUD hides on UI Shell, Victory Screen activates with correct branch. | GdUnit4 integration test | BLOCKING |

### Intent RPC Validation

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-RPC-01** | Client sends `request_claim(territory_id, faction_id)`. Relay validates: sender peer ID matches faction; territory eligible; match PLAYING. On valid: claim applied, `_rpc_ownership_changed` broadcast. On invalid: silent reject + log. | GdUnit4 integration test | BLOCKING |
| **AC-MN-RPC-02** | Client sends `request_claim` with `faction_id` not matching sender peer → reject + log "faction_id mismatch from peer [id]"; no state change. | GdUnit4 integration test | BLOCKING |
| **AC-MN-RPC-03** | Client sends `request_concede(faction_id)` matching sender during PLAYING → `victory_achieved(other_faction)` emitted; relay broadcasts to both clients. | GdUnit4 integration test | BLOCKING |
| **AC-MN-RPC-04** | Client sends > `MAX_RPCS_PER_SECOND_PER_PEER` (TK-MN-5 = 30) RPCs in a 1-second window → excess silently dropped + warn log "rate limit exceeded for peer [id]"; no state change for excess. | GdUnit4 unit test | BLOCKING |

### Race Arbitration

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-RACE-01** | Both clients send `request_claim(territory_X, their_faction)` for a NEUTRAL territory simultaneously. Relay processes them in arrival order. First-arrival sets territory CONTESTED with first faction as contesting_faction_id. Second-arrival sees territory already CONTESTED — rejected per Territory State C.4 rules. (Resolves Territory Claiming OQ-CL-RACE.) | GdUnit4 integration test (clock-controlled harness) | BLOCKING |

### Disconnect / Reconnect

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-DISC-01** | Client closes browser tab during PLAYING → relay receives `peer_disconnected`; transitions to `RECONNECTING`; emits `peer_disconnected(faction_id)` to Game Session; grace period (TK-3 = 30 s) begins. | GdUnit4 integration test | BLOCKING |
| **AC-MN-DISC-02** | Disconnected client reconnects within grace period → `_rpc_hello` validated, snapshot re-sent, `peer_connected(faction_id)` emitted, gameplay resumes from current state. | GdUnit4 integration test | BLOCKING |
| **AC-MN-DISC-03** | Disconnected client fails to reconnect within grace → Game Session emits `victory_achieved(other_faction_id)` (forfeit); relay transitions to `MATCH_CONCLUDED`. | GdUnit4 integration test | BLOCKING |
| **AC-MN-DISC-04** | Both clients disconnect simultaneously → both grace periods expire → Game Session emits `match_cancelled("both_disconnected")`; relay cleans up room. | GdUnit4 integration test | BLOCKING |
| **AC-MN-DISC-05** | Reconnect with wrong `faction_slot` → relay rejects with `"faction_slot_mismatch"`; original faction's grace period continues uninterrupted. | GdUnit4 integration test | BLOCKING |
| **AC-MN-DISC-06** | Heartbeat pong silence for `DISCONNECT_TIMEOUT_SECONDS` (TK-MN-3 = 10 s) → relay declares peer disconnected even if `peer_disconnected` signal hasn't fired. | GdUnit4 integration test (mock timer) | BLOCKING |

### Edge Cases

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-EDGE-01** | Intent RPC arriving before snapshot received → silent reject + warn log. (E-MN-4) | GdUnit4 unit test | BLOCKING |
| **AC-MN-EDGE-02** | Inbound packet exceeds `MAX_INBOUND_PACKET_BYTES` (TK-MN-8 = 64 KB) → relay drops packet + closes peer with `_rpc_reject("oversized_packet")`. (E-MN-18) | GdUnit4 integration test | BLOCKING |
| **AC-MN-EDGE-03** | Two `_rpc_hello` from same faction_slot mid-reconnect → second rejected with `"reconnect_already_in_progress"`. (E-MN-16) | GdUnit4 integration test | BLOCKING |
| **AC-MN-EDGE-04** | Room code expires (TK-MN-7 = 300 s) without second player → relay closes host with `_rpc_room_expired()`; host UI displays expiration message. (E-MN-3) | GdUnit4 integration test (mock timer) | BLOCKING |

### Performance & Bandwidth

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-PERF-01** | Relay supports at least 100 concurrent matches (200 connected clients) without bandwidth saturation under default tunings. | Load test | ADVISORY |
| **AC-MN-PERF-02** | Steady-state bandwidth per client per direction is ≤ 10 KB/s under peak gameplay (per F-MN-4 estimate, including position sync if active). | Wireshark / equivalent capture | ADVISORY |
| **AC-MN-PERF-03** | Initial snapshot delivery completes within 100 ms over a 5 Mbps simulated link for a 100-territory map (per F-MN-3). | Latency test | ADVISORY |

### Spike-Validated Assumptions

| ID | Criterion | Method | Severity |
|---|---|---|---|
| **AC-MN-SPIKE-01** | SPIKE-MN-1: Godot 4.6 headless `WebSocketMultiplayerPeer.create_server()` reliably handles 2 concurrent clients for ≥ 30 minutes under simulated gameplay load. | Spike harness | BLOCKING (pre-implementation) |
| **AC-MN-SPIKE-02** | SPIKE-MN-2: Two-tab `ws://localhost` development loop works end-to-end (host code → join → match start → ownership change replicates). | Manual QA | BLOCKING (pre-implementation) |
| **AC-MN-SPIKE-03** | SPIKE-MN-3: At 150 ms simulated RTT, claim confirmation latency is acceptable per Pillar 4 playtest. (If FAIL: ADR-MN-2 optimistic prediction becomes mandatory.) | Playtest | BLOCKING (pre-implementation) |
| **AC-MN-SPIKE-04** | SPIKE-MN-4: `wss://` via nginx/Caddy reverse proxy routes to Godot headless WebSocket server cleanly, including upgrade handshake and TLS termination. | Deployment test | BLOCKING (pre-deployment) |

## Open Questions

### BLOCKING for Implementation

**OQ-MN-1 — Spike validation must precede gameplay implementation.**
- Owner: Network Programmer + Godot Specialist
- Needed by: Before Tier 1 multiplayer work begins
- 4 spike items (SPIKE-MN-1 through SPIKE-MN-4) are documented in Section C and Section J. The systems index already flags this as a 1–2 week BLOCKING spike before any gameplay implementation. Spike outcomes determine: whether Godot headless `create_server()` is the implementation path, whether we need optimistic prediction (ADR-MN-2), and whether the deployment architecture is feasible.
- Impact: All gameplay implementation is gated on spike pass.

**OQ-MN-2 — Unit Movement replication contract (DG-MN-1).**
- Owner: Network Programmer + Gameplay Programmer
- Needed by: Before Unit Movement (#12) is unsuspended and Tier 1 gameplay implementation begins
- Question: Unit Movement GDD does not specify how unit positions replicate. MN-5 documents a candidate `_rpc_unit_position_update` schema at TK-MN-6 = 20 Hz, but this requires #12's redesign to confirm. Joint design session needed.
- Impact: Visible unit movement in multiplayer is BLOCKED until this is resolved.

**OQ-MN-3 — Relay infrastructure choice (ADR-MN-1).**
- Owner: Technical Director + DevOps Engineer
- Needed by: Before relay implementation begins
- Question: Godot headless export vs. Node.js relay vs. managed real-time service (e.g., Colyseus, PlayFab). Each has different ops, language, scaling implications.
- Recommendation: Godot headless (matches client codebase, easier full-stack maintenance). But: requires sysadmin / ops capacity; managed service may be cheaper at low scale.
- Impact: ADR required before implementation. Cannot be deferred indefinitely.

### INFORMATIONAL — Defer to MVP+1 / Tier 1.5

**OQ-MN-4 — Client-side optimistic prediction (ADR-MN-2).**
- Owner: Network Programmer + UX Designer
- Needed by: Tier 1.5 if SPIKE-MN-3 reveals 300 ms claim confirmation feels sluggish in playtest
- Question: If RTT-driven claim latency is unacceptable, optimistic prediction (show CONTESTED on click; roll back on relay reject) is the standard mitigation. Adds rollback complexity to Territory State + Territory Claiming.
- Impact: Significant if needed; not MVP-blocking unless spike forces it.

**OQ-MN-5 — Browser tab background graceful pause [CLOSED — promoted to MVP].**
- Resolution: CD-GDD-ALIGN concern 5 surfaced an internal contradiction with Section B's anti-experience list. Resolved by promoting visibilitychange soft-pause from Tier 1.5 to MVP. See **MN-15** for full protocol. DG-MN-3 retired.

**OQ-MN-6 — Relay-crash mid-match recovery (DG-MN-2).**
- Owner: Network Programmer + Technical Director
- Needed by: Tier 2
- Question: If the relay crashes during a match, both clients lose connection with no result. MVP accepts this. Tier 2 options: persistent state escrow (relay writes state to disk every N seconds), replay validation (post-match integrity), or warm-standby relay.
- Impact: Operational reliability concern. Not MVP scope.

**OQ-MN-7 — Match initiation flow expansion (ADR-MN-4).**
- Owner: UX Designer + Game Designer
- Needed by: Tier 1.5+ when matchmaking expands
- Question: MVP uses room codes only. Expansion options: shareable URLs (`game.example.com/join/K7F2QX`), public match queue, friend invites, scheduled matches.
- Impact: Tier 1.5+ scope. MVP is fine with room codes.

**OQ-MN-8 — Latency / connection-quality indicators in HUD.**
- Owner: UX Designer + Network Programmer
- Needed by: Tier 1.5
- Question: V-MN-4 explicitly excludes ping display in MVP. Should Tier 1.5 add a subtle indicator (e.g., a small bar showing connection quality)?
- Impact: Not MVP. Adds non-zero visual noise to HUD; needs UX evaluation.

### CROSS-SYSTEM — Resolve Outside This GDD

**OQ-MN-9 — Game Session GDD revision: `concede()` call routing.**
- Owner: Game Session GDD author
- Needed by: Cross-GDD review pass
- Question: Game Session C.5.3 says "UI Shell calls `concede()`." On the client side, this routes through `request_concede` RPC to the relay. Game Session GDD should note this multiplayer routing.
- Impact: Documentation hygiene. Flagged in F bidirectional audit.

**OQ-MN-10 — Territory Claiming OQ-CL-RACE marked RESOLVED.**
- Owner: Territory Claiming GDD author
- Needed by: Cross-GDD review pass
- Question: Territory Claiming's OQ-CL-RACE explicitly defers to this GDD. Should be updated to reference MN-6 race arbitration as RESOLVED.
- Impact: Documentation hygiene.

**OQ-MN-11 — Relay deployment + ops responsibility (ADR-MN-5).**
- Owner: Producer + DevOps Engineer
- Needed by: Before MVP launch
- Question: Who owns the relay process? Update cadence, monitoring (uptime, error rates, concurrent matches), incident response (who's on-call?), cost (~$5–20/mo VPS + TLS cert).
- Impact: Operational. Must be answered before launch but not before GDD approval.

**OQ-MN-12 — Room code policy (ADR-MN-4 sub-question).**
- Owner: Network Programmer + Security Engineer + UX Designer
- Needed by: Before relay implementation completes
- Question: Code lifetime (TK-MN-7 = 300 s default — confirm), reuse after expiry, abuse prevention (rate-limiting room creation per IP?), case sensitivity (uppercase only?).
- Impact: Operational policy. Tunable post-launch.
