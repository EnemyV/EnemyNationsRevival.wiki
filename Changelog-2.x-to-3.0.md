# Changelog — 2.00.003 → 3.00.006

*Enemy Nations, the 1996 Windward Studios RTS, rebuilt: no MFC, no DirectDraw, no 32-bit — one SDL2 codebase running natively on Windows, Linux, and macOS, with cross-platform multiplayer and an AI that finally goes to war.*

**At a glance:** 1,352 commits over 155 days (2026-02-14 → 2026-07-18) · 3 native platforms · 10+ bugs dating to the original 1996 code fixed · 14 new edicts · 64 team colors. Every dated or attributed claim below was verified against the source history.

---

## Contents
- [Platform & Engine](#platform--engine)
- [Graphics, Rendering & UI](#graphics-rendering--ui)
- [AI](#ai)
- [Gameplay, World & Multiplayer](#gameplay-world--multiplayer)
- [Stability & Performance](#stability--performance)

---

## Platform & Engine

### Highlights
- **The game no longer needs MFC.** Enemy Nations was built on Microsoft's 30-year-old MFC/DirectDraw framework. Every dialog, window, and rendering path has been rewritten on SDL2, and the shipping binary no longer links MFC at all — the foundation that made everything else on this page possible.
- **Native 64-bit.** The game builds and ships as a native x64 application, fixing a class of pointer-truncation bugs and giving the engine headroom for large maps and long games.
- **Enemy Nations now runs on Linux** — a full Win32-to-POSIX compatibility layer runs the existing game code unmodified, with SDL2/OpenGL rendering and window management tuned for GNOME.
- **Enemy Nations now runs on macOS (Apple Silicon)** — a native ARM64 port with gameplay, terrain rendering, UI, and audio.
- **Audio & video engines replaced.** Miles Sound System (MSS32) is fully replaced with SDL2 + SDL_mixer; the Indeo-codec .avi movies are replaced with a portable SDL2 MPEG player.

### MFC removal / SDL2 engine
- **Changed:** Every game dialog re-implemented in SDL2 — Options, Advanced Options, Build Structure/Vehicle/Transport, Research, Relations, Load Truck, Create Single/Multi Game, Scenario, Discover, Join, Player/Race pick, cut-scene and license dialogs — all matching the original 1996 art and layout.
- **New:** Detached, multi-monitor game windows — map, radar, and panels are independent, movable, resizable windows with the game's original gold chrome.
- **Fixed:** MFC link fully removed — after months of incremental conversion, the binary imports no MFC DLL.
- **Fixed:** DirectDraw removed entirely, replaced by an SDL2-backed rendering path.
- **Fixed:** Toolbar hover text and hotkeys work through the SDL2 toolbar; selection box and mouse controls modernized in the SDL2 input path.

### Video & audio
- **New:** Miles Sound System replaced with SDL2 + SDL_mixer for all music and sound effects.
- **New:** Intro/cutscene movies re-encoded for SDL2 MPEG playback; "Replay Intro" being a no-op was fixed along the way.
- **Fixed:** Music-thread suspend/resume race — music no longer glitches when the window loses and regains focus.
- **Fixed:** Linux/macOS were completely silent (two missing POSIX audio stubs); a non-blocking thread suspend also garbled music timing — both fixed.

### 64-bit port
- **New:** x64 build enablement — build configuration, inline-assembly removal, and the runtime fixes needed to make 64-bit the primary target.
- **Fixed:** An AI player pointer-truncation bug that only manifested with 64-bit pointers.

### Linux
- **New:** Linux (Ubuntu x64) port — Win32-on-POSIX shim plus SDL2/OpenGL bring-up.
- **Fixed:** GNOME/Mutter window behavior — panels no longer clamped away from screen edges, correct alt-tab icons, no focus-stealing toasts, panels stay attached to their owning window.
- **New:** Single-window mode on one monitor; independent panels when a second monitor is detected.
- **Fixed:** Custom cursors render on Linux/macOS, with attack cursors in red instead of solid black.
- **Fixed:** Software-rendering fallback for VMs — a non-accelerated OpenGL driver now switches the game to SDL's software renderer instead of running unusably slow.
- **Fixed:** Loose file loading was silently broken on POSIX (hard-coded backslash paths) — fixed for saves and video assets.

### macOS
- **New:** macOS ARM64 port — native build with terrain, UI, radar, build windows, and zoom.
- **Fixed:** Proper fullscreen (Dock and menu bar hidden), plus a Dock icon.
- **Fixed:** Three shutdown crashes during world teardown.
- **Fixed:** Relocated/zipped builds failed to launch (a Linux-only library relocation token) — fixed with the macOS-native path.
- **Fixed:** The "Creating world" progress dialog was invisible due to a Core Animation quirk.

### Windowing & display
- **Fixed:** Maximize fills the display instead of a stale undersized rectangle; minimize actually minimizes (a dead no-op since the MFC era).
- **Fixed:** Overlapping always-on-top dialogs no longer flicker fighting for the top spot.
- **Fixed:** "Windows vanish on the second game" — root-caused to the main thread terminating itself during AI-thread cleanup; fixed with thread-generation guards.

### Multiplayer network engine
- **New:** The network engine was ported from Win32 sockets to POSIX — hosting and joining works on all three platforms, with a non-blocking connect path, a select()-based network pump, TCP/UDP fallback, experimental NAT punch-through, and a new headless registration server.

---

## Graphics, Rendering & UI

### Highlights
- **All-new GPU-accelerated terrain renderer.** The 1996 software rasterizer is replaced with a hardware-accelerated engine: zoomed-out views went from under 1 fps to a smooth 30+, panning and zooming rebuild only what changed, and rotation is dramatically faster.
- **The whole interface rebuilt** on a modern toolkit, faithful to the original art — movable, resizable, multi-monitor, on all three platforms.
- **Building info windows, reimagined** — live history graphs with time ranges, Offices and Workforce sections, power/worker requirements, edict toggles, and honest production readouts.
- **64 team colors with matching unit flags** — players beyond the original 7 no longer wear someone else's color.
- **Combat you can actually see** — every shot shows a visible bullet with a trail (even point-blank shots that used to resolve invisibly), and effects draw on top of buildings.

### GPU terrain & frame rate
- **New:** Hardware-accelerated terrain pipeline with baked terrain assets; DirectDraw is gone entirely.
- **Perf:** Incremental terrain updates (edit-heavy scenes ~0.5 → ~10 fps); persistent sprite grid for zoomed-out play (~6 → ~30 fps); incremental sprite capture roughly doubled frame rate during unit movement.
- **Perf:** Zoom/rotate rebuilds roughly halved, then cut a further ~35%; warm zoom-out redraw 4.1s → 2.6s; multi-second stalls removed.
- **Perf:** Leaner geometry and smarter redraws — indexed quads with pooled buffers, pan rebuilds only the newly revealed strip, unified dirty-rectangle tracking.
- **Perf:** Live low-res preview during zoom/rotate gestures; the full-detail rebuild waits for the gesture to settle.
- **Fixed:** Black diamond gaps on fast pans, black flash on zoom-out, flickering terrain after load, trees rendering as black boxes.
- **Fixed:** Terrain refreshes instantly around new buildings and roads (including clearing trees).
- **Fixed:** Road rendering — corners bend correctly, 4-way junctions draw at rotated angles, ghost road previews no longer stick to the map.
- **Fixed:** Renderer crashes (tree indexing, destroyed bridges, sprite decompression overruns) and graceful recovery from GPU device loss.
- **Fixed:** The 20–30 second frozen first frame after load and the 2–3 fps game-start crawl are both gone.

### Zoom, pan & camera
- **New:** Map rotation hotkeys; trackpad multi-finger panning on macOS.
- **Changed:** Modernized mouse controls — left-click selects, right-click commands (drag = line move), middle-click pans.
- **Fixed:** Move-order preview no longer shoots off-screen on wrap-around maps; pan-edge seam gone; stuck mouse-capture fixed.

### Water, coast & rivers
- **Fixed:** Water altitude spikes — flat lakes, leveled rivers, capped shore cliffs.
- **Fixed:** Coastline art — rotated coastlines, mismatched pieces, broken art under rotation, rock now sits on top of water; shorelines fixed in narrow channels and river mouths; ocean no longer turns to land near mountains.
- **Changed:** Smarter shoreline tile selection, with coastlines in old saves automatically repaired on load.
- **Fixed:** Water animation stays in sync with terrain redraws, seam-free at every zoom; ships visually pass under bridges.

### Fog of war, minimap & radar
- **New:** Smoother fog-of-war — gradual per-pixel shading with the classic soft blur restored at all zooms.
- **Fixed:** Fog leaks — bridges no longer draw on unexplored hexes; fog no longer flickers around a landed rocket.
- **Perf:** Fog and minimap redraw only what changed; world-map background rendering ~7× faster.
- **New:** New parchment "navigation map" world-map style with a proper display-mode cycle.
- **Fixed:** Minimap aspect ratio, resize crash, display mode restored on load, radar dot wraps across the map seam.

### Sprites, flags & effects
- **New:** 64-color team palette with matching recolored unit flags.
- **Fixed:** Every shot visible — point-blank shots show a bullet flight with trail and team-color outline; bullets face their direction of travel.
- **Fixed:** Fire and combat effects render on top of buildings; ghost sprites from relocated units eliminated; stale selection boxes can't stick.
- **Fixed:** Weapon range overlay matches actual range (was too large and twice as tall).
- **Fixed:** BioFuel refinery animation plays when on, stops when off.

### Building & unit info windows
- **New:** Detachable info windows with styled borders, gradient health bars, and history graphs with selectable time ranges that survive save/load.
- **New:** Offices and Workforce sections, colony labor balance graph, and power/worker requirements for every building.
- **New:** Edicts section with toggles and per-edict tooltips.
- **Fixed:** Honest production readouts — idle buildings and starved converters show real output; all alternate-output modes display correct icons, rows, and progress.
- **Fixed:** Text fits — big numbers no longer clip; rows auto-size.
- **Fixed:** Info-window crashes (rocket window, closing during reload, windows open across save-load).
- **Changed:** Research window overhaul — corrected list logic, live refresh, persistent Discovery notifications, tech-point costs shown.

### Dialogs & menus
- **New:** Complete SDL2 dialog toolkit — menus, panels, popups, message boxes, pause menu, cutscene screens, video playback.
- **New:** In-game dialogs are non-modal — the simulation keeps running while they're open.
- **Fixed:** Loading is honest — the progress dialog covers the entire game start, can't be cancelled into killing a live game, and doesn't linger.
- **Fixed:** Several "invisible window" bugs that left a running game with zero visible windows.
- **Fixed:** Tooltips word-wrap and size to their text; table columns never overflow.
- **Fixed:** Chat auto-scrolls; Enter in lobby chat sends instead of starting the game; clear feedback when a host leaves.
- **Fixed:** File dialogs work on Mac/Linux, append the right extension, and gained filtering.
- **Fixed:** Relations dialog — inverted radio buttons corrected; working "Give units" button added.

### Windows, toolbar & chrome
- **New:** True multi-window play with authentic 1996 gold caption-bar art, draggable across monitors.
- **New:** Toolbar hover help with shortcuts, click sounds, hex-coordinate readout, restored mineral hover text.
- **Fixed:** Toolbar crash on unit hover; status text no longer vanishes instantly.

### Cursors, fonts & art
- **Fixed:** Custom cursors on Linux/macOS load reliably; attack cursors show red crosshairs.
- **Fixed:** Crisp auto-sized UI text; win/lose screens no longer blank on Mac/Linux.
- **Fixed:** 8-bit art palettes corrected per image; smoother terrain-type edge blending tuned to the original look.

---

## AI

### Highlights
- **AI now fights real wars against other AI.** The 1996 game had no mechanism for AI players to ever start a war with each other — diplomatic drift constantly pulled everyone back to peace. Difficult+ AIs now start warier, drift is capped, and a launching assault formally declares war the moment it commits (attacking waves used to arrive mechanically unable to fire). The first AI-vs-AI elimination ever recorded followed this work.
- **AI armies finally shoot back.** Root causes dating to 1996: the game's most common combat-damage message carried no usable data (a broken message constructor), so no AI ever built anger from being shot; and a one-character coordinate typo aimed return fire at a corrupted position.
- **Amphibious invasions work for the first time.** Sea assaults were gated on land-only reachability checks a boat could never satisfy. Staging now anchors to the real water launch point, and Landing Craft technology actually adds capacity.
- **The AI economy no longer grinds to a halt.** A chain of "zombie" and "deaf" vehicle bugs is fixed — AI colonies now sustain truck deliveries, road networks, and bridge construction deep into long games.
- **AI pathfinding no longer reports distant enemies as "unreachable."** War-planning route budgets are right-sized, and each AI gets its own private pathfinder instead of contending for one shared, lock-protected copy.

### War ignition, attitude & retaliation
- **Fixed:** AI-vs-AI war ignition — starting attitude, a drift ceiling, raw-attitude war pressure, and declare-at-launch let all-AI games reach and sustain war.
- **Fixed:** Vanilla "fuzzy launch" re-enabled — a 30-year-old, never-activated staging relaxation (launch at half strength) was found still commented out and turned on.
- **Fixed:** The batched combat-damage message never reached the AI (broken constructor) — no AI ever retaliated from ordinary combat.
- **Fixed:** Return fire aimed at a corrupted position (a one-character 1996 typo).
- **Fixed:** First hit snaps a defender into war footing; standing armies engage warring enemies on sight.
- **Fixed:** War footing can no longer be silently cancelled by unrelated events; reinforcements rally to ongoing battles instead of idling nearby.
- **New:** Smarter targeting — distance-scaled threat, factory/barracks preference, beachhead retargeting before escalating to sea invasion.
- **New:** Bunker mode — an AI losing buildings goes defense-first while it stabilizes.

### War staging & sea invasion
- **Fixed:** Wiped-out war parties re-arm — a task with zero survivors could never trigger its own reset.
- **New:** War roads — a committed assault plans and builds a real road (with bridges) toward its target.
- **Fixed:** Amphibious staging anchored to the water launch point instead of a land hex a boat can't reach.
- **New:** Sea-invasion escalation — unreachable island enemies trigger navy-building and amphibious assault.
- **Fixed:** Shipyards actually get built and produce for island/pirate AI.
- **Fixed:** Beached forces stranded on the wrong shore are recalled and repooled.

### Pathfinding & reachability
- **Perf:** Per-AI private pathfinders replace one globally locked instance.
- **Fixed:** War-planning search budget resized to map area (was perimeter-based).
- **Fixed:** Search cells no longer re-expanded repeatedly, which burned most of the budget re-visiting territory.
- **Fixed:** Cross-river war roads — the planner treats rivers as bridgeable and builds the bridge.

### Truck economy
- **Fixed:** Truck pool starvation — the available-truck list was computed once at startup; fleets slowly bled to zero over long sessions.
- **Fixed:** The "doorstep loop" — trucks re-sent forever to the hex outside a building instead of driving in to unload.
- **Fixed:** "Deaf" vehicles — delivery responses swallowed by message de-duplication left trucks frozen with live assignments.
- **Fixed:** Stranded and zombie trucks released back to the pool after destroyed destinations or combat interruptions.
- **Fixed:** Trucks reserve the material they pick up and cap unloads at what the destination needs.

### Cranes, roads & bridges
- **Fixed:** "The road killer since 1996" — any crane on road duty was diverted to repairs if anything anywhere was damaged or under construction (in a living colony: always). Roads were effectively only built in untouched colonies.
- **Fixed:** The vehicle-factory "Sisyphus" bug — the AI's own re-issued production orders reset build progress to zero (measured: 508 orders, zero vehicles built).
- **New:** Batch road-building (one order covers up to 8 hexes); road cranes stay on the job.
- **Fixed:** The stuck-crane rescue chain, across several linked bugs that left cranes idling indefinitely.
- **Fixed:** Bridges get built where they previously couldn't — the bridging search now covers the whole planned road network; far-bank arrivals, dead-letter server rejections, and endless re-selection of denied crossings all fixed.
- **Fixed:** Road planning — exact nearest-planned-road selection, tech-appropriate river crossings, no paving through farms, and tasked cranes no longer flee at the first sign of an enemy.

### AI crashes, performance & research
- **Fixed:** A war-scale crash where an optimization dereferenced list entries that by 1996 design can hold freed pointers.
- **Fixed:** 1996 TRAP assertions that fire under sustained war now log and recover instead of killing the game — each verified individually.
- **Perf:** O(1) unit lookup and a lock-free minerals map replace linear scans that dominated per-message cost at 2,300+ units.
- **Perf:** Single-pass, multi-tier target scan — all priority tiers evaluated in one pass with shared pathfinding work; hunters with no findable target stand down to patrol instead of rescanning forever.
- **Fixed:** A copy-paste bug in all four AI research tracks listed one weapon-range tier twice and skipped another entirely; combat research paths also reordered so power tech arrives at a sane point.

---

## Gameplay, World & Multiplayer

### Highlights
- **Cross-platform multiplayer actually works.** Windows, Linux, and macOS players can host, discover, join, and play together — a public discovery server ships built-in so a fresh install finds games with zero configuration.
- **The "kicked to menu" multiplayer bug is fixed.** World generation silently produced a different map on each machine — three separate root causes (per-platform RNG, float rounding, undefined C++ evaluation order) all had to fall.
- **New: Edicts** — 14 toggleable civ-wide policies (Total Surveillance, The Draft, Precision Mining, Austerity, Fortify Border, Meat Shield, AutoResearch, Desperate Measures, and more), each with real costs, benefits, tooltips, and full multiplayer sync.
- **Ocean and river size are adjustable at game creation**, including in multiplayer, and broken lake/river/ocean boundaries are fixed.
- **Save/load overhaul** — the format now persists edicts, build queues, and full history graphs, and several "old save loads subtly broken" bugs self-heal on load.

### World generation
- **Fixed:** Cross-platform world-gen determinism — per-platform random-number formulas, fast-math rounding differences, and unspecified C++ evaluation order all pinned to one canonical behavior.
- **New:** Ocean Size slider for single-player and multiplayer creation, synced across the lobby.
- **New:** World Type "Default vs. Random" — Random rolls a concrete preset, identically resolved for every client.
- **Fixed:** Land no longer creeps into water bodies during generation.

### Edicts & alternate production
- **New:** Edicts system — 14 data-driven civ-wide policies with real upkeep (power/food/workforce), tangible bonuses, tooltips, and network sync.
- **New:** AltOutput system — buildings switch production modes: Charcoal, BioFuel, Coal Liquefaction, Fracking, Scrounging, and Moho Mining.
- **Fixed:** Losing your last edict-hosting building no longer leaves the edict stuck on forever.
- **Changed:** Balance passes from live testing — Total Surveillance upkeep doubled, Precision Mining reworked to a flat per-mine cost, Nutrition's food penalty made real (it had been display-only), alt-fuel loops re-priced.

### Units, buildings & combat balance
- **Changed:** Infantry and Rangers rebalanced — field cost 1 → 5 population, +40% HP, cheaper steel.
- **Changed:** Artillery range +20%; Frigate +25%; Rocket ship +15% HP and +10% range.
- **Fixed:** Landing Craft capacity techs grant full cargo slots (units could board, then be rejected at the final check).
- **New:** Pontoon bridging unlocks from any of three buildings instead of one tier that could strand river-cut players; fuel/engine research trees restructured.

### Save / load
- **New:** Save format v3 → v7 — edict toggles, workforce history, and in-progress factory build queues all persist.
- **Fixed:** History graphs survive save/load in full instead of truncating.
- **Fixed:** Old-save self-healing — corrupted research topics, stale truck claims, and stuck-paused factories repair on load.
- **Fixed:** Team colors beyond 7 save/load compatibly with older builds.

### Multiplayer & networking
- **New:** Built-in public discovery server — zero-configuration game discovery; hosts register by default and stay listed.
- **New:** Experimental NAT punch-through (opt-in) toward router-to-router play without port forwarding. Wire-tested; cross-NAT not yet field-verified.
- **Fixed:** The network layer ported to POSIX and hardened — non-blocking connect, join/teardown use-after-frees, dropped messages from a buffer miscalculation, TCP messages split across reads.
- **Fixed:** Lobby polish — clear "host has left" reporting, auto-scrolling chat, Enter no longer starts the game, and a chat message sent as the host left no longer crashes the game.
- **Fixed:** Game-speed changes sync across the network instead of silently desyncing host and clients.

---

## Stability & Performance

### Highlights
- **AI wars no longer crash the game.** Two rounds of use-after-free root fixes closed the crashes that ended every long war, and 15+ 1996-era "impossible state" checks now log and recover instead of instantly killing the game.
- **"All my windows vanish when I start a second game" — fixed for real.** The game's own main thread was being shut down by AI-cleanup bookkeeping; root-fixed along with a menu re-entrancy race and leaky worker threads.
- **"The game is running incredibly slowly" — found and fixed.** A broken pathfinding cache never matched its own entries, so the AI re-solved identical routes thousands of times a minute.
- **Large wars and big maps (1024×1024, 13 players) actually work.** Search budgets sized to the map's edge, not its area, meant wars never launched at scale; right-sizing them unlocked full-scale war.
- **The multiplayer "MP killer" is dead.** A double-posted network notification re-read freed memory as a game command, crashing every player type in early cross-platform games.

### Crash fixes — AI & combat
- **Fixed:** AI router use-after-frees — one genuine 1996 validation routine dereferencing freed unit records, and one dereference introduced by a 2026 optimization on lists designed to hold dead pointers.
- **Fixed:** Research heap corruption from out-of-range topic IDs — every path bounds-checked; old saves self-heal.
- **Fixed:** Orphaned bridge marks after mid-war destruction crashed the renderer; now treated as non-travelable.
- **Fixed:** Re-teleporting a stuck vehicle could mint a corrupted duplicate "ghost" unit; replaced with a proper relocate.
- **Fixed:** Four carrier/cargo ownership crash sites closed where the invalid state was created.
- **Fixed:** The bridge-order crash chain (silently dropped server rejections, phantom half-built spans), with load-time repair for old saves.

### Crash fixes — engine & multiplayer
- **Fixed:** x64 pointer truncation in player kill/delete paths and an undersized 64-bit memory-pool block.
- **Fixed:** Click crashes during a not-fully-started multiplayer game or right after a host disconnect.
- **Fixed:** The "MP killer" double-posted network notification, plus join/leave teardown use-after-frees and garbage-message crashes.
- **Fixed:** Lobby chat exceptions after a host drop silently exited the whole application; now handled.

### Freezes & hangs
- **Fixed:** A road-building loop could ping-pong forever across a bridge crossing, freezing the game (confirmed by live stack sampling).
- **Fixed:** Second-game thread teardown — main-thread guard, menu re-entrancy fix, and AI workers that actually exit instead of leaking into the next game.
- **Fixed:** The multiplayer "Waiting for Others" deadlock (host force-starts after a timeout) and a seaport truck/ship rendezvous deadlock.
- **Fixed:** A "random freeze" regression traced to the debug-logging pipeline blocking up to 10 seconds per call.

### Memory & hardening
- **Fixed:** Four session memory leaks found via instrumented play.
- **Perf:** O(1) memory-pool frees — the pool behind network messages and projectiles degraded to O(n²) past 200,000 live blocks under heavy combat.
- **Changed:** Non-fatal hardening — 1996 TRAP checks converted case-by-case to log-and-recover; assertions log instead of aborting, matching the original 1996 Release behavior.

### Performance
- **Fixed:** The broken pathfinding cache (scrambled key comparison meant zero cache hits, ever).
- **Perf:** Per-AI pathfinding data, pooled search nodes, generation-stamped grids — lock contention between AI threads removed.
- **Perf:** War/reachability search budgets right-sized (map area, not perimeter); ~4× re-expansion waste per cell eliminated.
- **Perf:** AI decision rate bounded — modern CPUs let AI threads re-decide hundreds of times per second, generating measured order-storms; now throttled.
- **Perf:** Global lock convoy removed; a per-message world sweep throttled; internal indexes sized for big maps so 13-player games stop overflowing.
- **Perf:** Rendering at scale — max-zoom rebuild 1.59s → 0.80s; warm zoomed-out rebuild 4.1s → 2.6s; zoomed-out fps ~6 → ~30.

---

*Original game © 1996–1997 Windward Studios. Community revival project — built from branch `release3_00_006`.*
