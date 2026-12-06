# Workbench results

Headline measurements over time. Raw per-cell data lives in `tools/workbench/results/<run>/` (not committed); this file keeps the conclusions.

Engines: **base** = upstream `e9d1993` + workbench only (fork branch `workbench-base`); **dev** = fork `master` (performance patches + reviewed community PRs + workbench); **nosim** = dev with our simulation performance patches reverted.

## 2026-12-06: upstream merge (engine to upstream 2026-12-06, game and lobby to 2026-12-06); build for lemon's CPU

Engine `20f18d5` plus the merged game, 1 repetition. Conflicts: `GameServer.cpp` (upstream merged our replay-port fix as #3460: theirs taken), `LuaOpenGL.cpp` (`gl.RenderToTexture` keeps restoring the framebuffer that was bound, over upstream's scene-target default), `test/CMakeLists.txt` (both sides' tests kept); game: `cmd_area_commands_filter_spec.lua` (upstream's spec taken, the widget is now identical to upstream's). Upstream #3708 added `CGlobalRendering::backgroundWindow` without a creg entry, which failed `testCreg`: registered as ignored on the fork.

Headless, `--sim-speed max`: logic suite 744/744 (`unit_movement` 338, `ship_movement` 100, `weapon_range_all` 238, `air_attack` 18, `unit_behaviours` 41, `engine_regressions` 9), `sync_repro` identical over 2 repetitions, big_battle, mass_move_5000 and lategame_load 6/6. GUI smoke 31/31, with `ui_lowfps` 2/2 after the pointer fix (see FINDINGS). C++ tests 38/39 (`testUnitSync` fails on "duplicate base content", as on every lemon build). Game specs 3006 passed, 0 failed, 1 pending.

The installed engine had been a generic x86-64 build (`-march=x86-64 -mtune=generic`, SSE2 only): the build dir's CMake cache had no `MARCH_FLAG`. It is now configured with `docker-build-v2/build.sh --configure linux -DMARCH_FLAG=native` (i9-14900K; play is local against AIs only, so it need not sync with other machines); the cache keeps the flag for later `--compile` runs. Logic 744/744 and smoke 31/31 were run on the native build; its speed was not measured this round.

## 2026-11-06: upstream merge and stability PR batch (engine to upstream 2026-11-06, game to 2026-11-06)

Merged engine (`85a2b5f`) on the merged game. Logic suite 756/756, GUI smoke 27/27, big_battle, mass_move_5000 and lategame_load all pass, game Lua specs 2043 passed with 0 failures and 1 pending. C++ tests 34/35 on the merge before the PR batch (`testUnitSync` fails on "duplicate base content", the known install-dir issue) and not re-run after it. `sync_repro --seed 1234 --spectate`, 2 reps: same final checksum (`688a3b34`, frame 7127). Upstream's merged sim fixes change results on purpose, so this isn't comparable with earlier digests.

Headless, `--sim-speed max`, 1 repetition, mean sim time per frame (ms): big_battle 6.32, lategame_load start 14.73, steady 12.13, mass_move_5000 10.36. In line with or below the 2026-10-11 numbers, but one repetition with no interleaved baseline is not a comparison.

## 2026-10-11: community PR batch timed; COB slot store re-measured

Idle machine, headless, `--sim-speed max`, 3 interleaved repetitions, mean sim time per frame (ms), median of the repetitions (range in brackets).

The 2026-10-10 PR batch: **old** = the engine before it (`257bcfe`), **new** = with it (`b41079c`), same game.

| Window | old | new | change |
|---|---|---|---|
| big_battle | 6.58 (6.34-6.69) | 6.65 (6.15-6.79) | +1% (noise) |
| lategame_load start | 15.02 (14.99-15.03) | 14.51 (14.29-14.62) | -3% |
| lategame_load steady | 13.10 (13.10-13.19) | 12.41 (12.29-12.51) | -5% |
| mass_move_5000 | 11.21 (10.96-11.32) | 10.76 (10.53-10.76) | -4% |

Ranges don't overlap except big_battle. Worker-thread CPU in lategame_load fell ~8% (main thread saturated at 100% on both).

The COB slot store (3948e654a6, reverted on 2026-09-24 because its timing cell was disturbed), re-applied on top of **new**: replays bit-identically (`sync_repro --seed 1234 --spectate`, 2 reps each), but big_battle 6.41 -> 6.95 (+8%), lategame_load steady 12.30 -> 12.35, mass_move_5000 10.52 -> 10.76. Not carried. A profile of lategame_load on **new** no longer shows `CCobEngine::AddThread` (8.7% of the sim thread on 2026-09-24); the sim thread's self profile is flat (top entry 1.3%).

Tests on the same day: standard suite (GUI engine) 552/552 once `ship_movement` stopped leaving the map flooded, logic suite 756/756 in 64 s, smoke 27/27, game Lua specs 380/380.

## 2026-10-10: community PR batch (22 engine PRs, 7 game PRs)

**A** = fork master plus 11 bug-fix PRs (#3459, #3448, #3460, #3461, #3438, #3333, #3368, #3293, #3218, #3202, #3319). **B** = A plus 11 performance PRs (#3446, #3437, #3435, #3420, #3426, #3411, #3417, #3416, #3428, #3436 with #3433, #3434). Both run with the game fork plus its 7 merged game PRs. Headless, `--sim-speed max`.

| Check | A | B |
|---|---|---|
| `sync_repro --seed 1234 --spectate`, 2 reps | digest `mRF24COb3tz7JJS2fn+acQ==` | identical over all 3,000 frames, both reps |
| Logic suite | 747/747 | 747/747 |
| big_battle, mass_move_5000, lategame_load | - | all pass |

So the performance PRs don't change simulation results. #3438, #3333 and #3368 do change them on purpose (they're bug fixes), so A no longer replays bit-identically against upstream. Game Lua specs 375/375. Timings were taken while the machine was in use, so they're not a performance comparison.

## 2026-10-10: upstream merge (engine to upstream 2026-10-09, game to 2026-10-10)

Merged engine (`3578122`) on the merged game, headless, `--sim-speed max`, 1 repetition. Logic suite 747/747 (`unit_movement` 346, `ship_movement` 104, `weapon_range_all` 238, `air_attack` 18, `unit_behaviours` 41), big_battle, mass_move_5000 and lategame_load: all checks pass. C++ tests 32/33 (`testUnitSync` fails on "duplicate base content", as on every lemon build). The first logic run crashed: see the 2026-10-10 entry in [the findings log](FINDINGS.md). Smoke suite on the installed GUI engine (after the switch): 26/26 (`ui_lowfps` 2/2, `weapon_range` 12/12, `api_selftest`, `lua_api_regressions`, `mass_move_500`, `render_baseline`). No A/B: the machine wasn't idle during the merge, so timings aren't comparable.

## 2026-10-03: upstream merge (engine to upstream 2026-10-02, game to 2026-10-03)

Pre-merge engine (`57b480f`) vs merged engine (`261d926`), both on the merged game, headless, `--sim-speed max`, 3 interleaved repetitions, median sim time per frame (ms; range in brackets).

| Scenario | pre-merge | merged | change |
|---|---|---|---|
| big_battle | 7.65 (7.60-9.42) | 6.15 (5.52-6.37) | -20% |
| mass_move_5000 | 12.56 (12.46-12.58) | 12.06 (12.06-12.19) | -4% |

Ranges don't overlap. Upstream's slow-update target search early exit (`MayHaveEnemyUnits`) and weapon-update skip of idle work, on top of our nearest-first target search, are the likely source. mass_move_5000 is slower than the 2026-09-24 table below (~10.7) on both engines: the merged game costs more there, not the engine. Logic suite, smoke suite (GUI engine), big_battle, mass_move_5000 and lategame_load: all checks pass, no log issues.

## 2026-09-24: simulation optimisations on lemon (i9-14900K, max sim speed, identical game state)

Measured with `--sim-speed max` (simulation time per frame, median of interleaved runs) on the headless engine; every step keeps the game state identical (sync_repro state digests over 3,000 frames).

| Step | big_battle ms/sim frame | mass_move_5000 ms/sim frame |
|---|---|---|
| before (fork master at start of the day) | ~11.4 | ~12.5 |
| + collision transform cache | ~10.4 (-10%) | - |
| + closest-target search nearest-first | ~7.2 (-24%) | - |
| + `-march=native` build | ~7.4 (noise) | ~11.5 (-1.5%) |
| + quad-field stamps out of the objects | ~7.1 (-13% vs native) | ~10.7 (-7%) |
| + model-uniform slot cache (draw side) | ~7.1 | ~10.7 (GetObjOffset gone from the profile) |

Overall: big battles ~1.6x the simulation throughput (3.9x real time at max speed), 5,000 moving units ~15% less sim time. On the RTX 4090, drawing is ~1.3-1.9 ms per frame at 1920x1080, so on lemon the simulation is the limit. Rejected: a `TraceRay` bounding-sphere pre-check (the exact version gives no gain), LTO (build image's gold lacks the LTO plugin; not pursued), `-march` beyond native (no gain: strict float flags block vectorisation).

## 2026-09-24: do our performance patches speed the engine up? (A/B, identical battles)

**noperf** = master with only our performance patches reverted (merged community PRs, fixes, workbench and the non-blocking GPU timer kept), so both engines simulate the same battles; `--seed 1234`, 5 interleaved repetitions each, median of per-window p50 (ms).

| Scenario | Metric | noperf | dev | change | verdict |
|---|---|---|---|---|---|
| big_battle | frame | 27.82 | 25.60 | -8.0% | same (noperf 22.3-28.7, dev 23.8-28.2) |
| big_battle | sim | 26.34 | 25.61 | -2.8% | same |
| big_battle | GPU | 30.24 | 28.56 | -5.6% | same |
| mass_move_500 | frame / sim | 14.45 / 6.40 | 14.43 / 6.37 | ~0% | same |
| mass_move_2000 | frame / sim | 26.05 / 16.92 | 25.90 / 16.75 | ~-1% | same |
| mass_move_5000 | frame / sim / GPU | 14.70 / 45.60 / 31.96 | 15.23 / 45.61 / 31.50 | +3.6% / 0% / -1.5% | same |
| render_baseline | frame / GPU | 13.86 / 11.75 | 13.36 / 11.87 | -3.6% / +1.0% | same |

**Conclusion: no measurable speed-up.** Every difference is inside run-to-run noise. The earlier "big_battle sim -14.9%" (base vs dev, below) came from the merged community PRs changing the battle, not from faster code. Where the time goes (dev, ms per sim frame): at 5000 units `Sim` 45 = `Sim::Unit::MoveType` 24 + unit scripts (`CUnitScriptEngine::Tick`) 11, with thread-pool wait time showing the parallel sections are not keeping cores busy; in `big_battle`, `Sim::Unit::SlowUpdate` 20, unsynced Lua callins (BAR widgets) 11, `TransformsUploader::Update` 7. Those are the targets for real gains.

## 2026-09-24: game logic coverage, update (dev, max sim speed)

After the fixes below, the whole logic set passes: `unit_movement` 346/346, `ship_movement` 104/104, `weapon_range_all` 238/238, `air_attack` 18/18, `unit_behaviours` 41/41 (restricted to the tech tree players can reach; the earlier 94 included scavenger and evolution-only defs). Wall clock: 219 s for all five, against ~58 min at 1x.

## 2026-09-24: game logic coverage (dev, flat arena)

Generated from the game's defs, so new units are covered without writing tests. Every failure names what happened (which unit and weapon hit, which weapons fired, how far short a unit stopped).

| Scenario | What each case checks | Cases | Pass |
|---|---|---|---|
| `unit_movement` | every mobile ground unit type arrives within budget, never over maxSpeed +10% | 346 (173 types) | 346 |
| `ship_movement` | the same for every ship and submarine, on a flooded arena | 104 (52 types) | 104 |
| `weapon_range_all` | every armed ground unit hits a structure inside its must-hit range and nothing it fires reaches past its reach | 238 (119 types; 18 without a weapon that can hurt a structure skipped) | 237 in the full run; the one failure (`corsiegebreaker`, 1500 energy per shot on an arena with no energy) passes after the fix (`--filter corsiegebreaker`) |
| `air_attack` | every armed aircraft that can hurt a structure strikes one 1500 elmos away | 18 | 18 (first hits after 5.0 s for drones to 13.1 s for `armpnix`) |
| `unit_behaviours` | every land factory produces, every mobile builder builds; transport, cloak, radar | 94 | 94 |
| `ui_lowfps` | box select and shift-drag build with the whole gesture inside one ~8 fps frame | 2 | 2 |

Getting there took four test-design fixes, each found by the workbench's own diagnostics: map terrain, leftover projectiles between batches, the range model (dummy weapons, underwater-only lasers, stockpiles, splash), a cloak widget holding fire, and weapons that need energy.

## 2026-09-24: settings sweep (`--suite render`, dev, 1 rep, median of per-window p50)

| Profile | render_baseline frame | GPU | mass_move_500 frame | GPU |
|---|---|---|---|---|
| low (no shadows, MSAA off, basic water) | 9.7 ms | 9.0 ms | 10.3 ms | 10.7 ms |
| default | 13.6 ms | 12.2 ms | 14.8 ms | 13.8 ms |
| ultra (shadow quality 6, MSAA 8, 40k particles) | 40.4 ms | 37.4 ms | 41.4 ms | 38.9 ms |

Ultra costs about 3x default and is GPU-bound at every profile (GPU ≈ frame time). The first run of this sweep exposed that GPU time was not being measured at high frame rates (see findings); these numbers are from the fixed engine.

## 2026-09-24: determinism (`sync_repro`, seed 1234, spectate, 3000-frame seeded battle)

| Comparison | Result |
|---|---|
| base vs base (2 runs) | identical |
| dev vs dev (2 runs) | identical |
| dev vs nosim | **identical**: our simulation performance patches are behaviour-neutral on this battle |
| base vs dev | diverged at battle frame 4: expected, merged community PRs change behaviour on purpose (#3354, #3240, ...) |

## 2026-09-24: performance, light load (3 reps each, median of per-window p50)

| Scenario / metric | base | dev | change | verdict |
|---|---|---|---|---|
| render_baseline frame time | 13.48 ms | 13.07 ms | -3.0% | same |
| render_baseline CPU draw | 5.76 ms | 5.16 ms | -10.4% | same (noisy) |
| render_baseline GPU | 12.68 ms | 10.85 ms | -14.5% | same (base spread 10.6-13.9) |
| mass_move_500 frame time | 14.58 ms | 12.66 ms | -13.2% | same (base spread 12.6-14.9) |
| mass_move_500 sim | 5.56 ms | 5.42 ms | -2.4% | same |
| peak memory | ~7.89 GB | ~7.88 GB | ~0% | same |

The direction favours dev on rendering, but at this load and with 3 repetitions the differences stay inside the run-to-run noise, so the report does not claim them. Heavier scenarios (`mass_move_2000/5000`, `big_battle`) and more repetitions are needed to measure the patches' effect.

## 2026-09-24: performance, heavy load (3 reps each, median of per-window p50)

| Scenario / metric | base | dev | change | verdict |
|---|---|---|---|---|
| mass_move_2000 frame time | 26.85 ms | 25.92 ms | -3.5% | same |
| mass_move_2000 sim | 16.58 ms | 16.23 ms | -2.1% | same |
| mass_move_5000 frame time | 51.56 ms | 51.78 ms | +0.4% | same |
| mass_move_5000 sim | 40.50 ms | 40.68 ms | +0.4% | same |
| mass_move_5000 GPU | 34.14 ms | 33.00 ms | -3.3% | same (dev lower in all 3 runs) |
| big_battle sim | 24.30 ms | 20.67 ms | -14.9% | **improvement** (just beyond base spread) |
| big_battle frame time | 33.03 ms | 31.66 ms | -4.2% | same |
| big_battle GPU | 34.43 ms | 32.33 ms | -6.1% | same |

Caveats: base and dev do not simulate identical battles (merged community PRs change behaviour; see determinism above), so part of the `big_battle` sim difference may be a different fight rather than faster code. At 5000 units the frame is sim-bound (~40 ms/frame) and our patches do not move it: that is where the next optimisation work should go. Per-window profiler timings (added after this run) show which subsystems own that time.

## 2026-09-24: where the time goes at 5000 units (`mass_move_5000`, dev, ms per sim frame)

| Subsystem | ms |
|---|---|
| Sim (total) | 36.3 |
| Sim::Unit::MoveType | 19.1 |
| - CollisionDetection | 7.0 |
| - UpdateTraversalPlan | 7.0 |
| - UpdatePreCollisions | 1.7 |
| CUnitScriptEngine::Tick (unit animation scripts) | 9.2 |
| Sim::Unit::UpdatePreFrame | 1.9 |
| Draw (total) | 16.7 |
| Lua::Callins::Unsynced (BAR widgets) | 7.7 |
| Draw::Screen | 5.3 |

The two biggest targets for sim optimisation at scale are ground-unit movement (collision detection and traversal planning) and the unit script engine tick; on the draw side, BAR's unsynced Lua callins cost more than the world draw.
