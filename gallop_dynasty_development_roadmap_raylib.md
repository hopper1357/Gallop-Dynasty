# Gallop Dynasty — Development Roadmap

**Project:** Horse Racing Game (Training stage → Racing stage)

**Engine / Framework:** raylib (C/C++)

---

## Vision
A compact, polished single-player horse racing game inspired by *Derby Owners Club*. Players train horses using skill-based mini-games, then race them in dynamic races where training decisions, stamina management, and split-second inputs affect the outcome.

---

## Success Criteria (how we'll know the game is working)
- Player can create/select a horse, complete training sessions, and enter a race.
- Training affects horse stats and race performance in measurable ways.
- Race stage runs smoothly with visible HUD, AI opponents, and clear win/lose outcomes.
- Save/load of horses and progress works reliably.

---

## Scope (initial release)
**In-scope:**
- Single-player training + racing cycle
- 4 training mini-games
- 1–3 race tracks and multiple race distances
- Simple economy (entry fees, prize money)
- Basic AI opponents with adjustable difficulty
- Save/load via JSON (or SQLite as option)

**Out-of-scope (post-launch / stretch):**
- Online multiplayer
- Complex breeding system (stretch goal)
- Large stable management features

---

# Milestones (Step-by-step roadmap)

> Each milestone lists: Objectives, Tasks, Deliverables, Acceptance Criteria, and Implementation Notes.

### Milestone 1 — Project foundation & repo setup
**Objectives:** Create a clean, reproducible project skeleton and toolchain.

**Tasks:**
- Initialize git repo and README with roadmap link.
- Setup build system (CMake recommended) for Windows/macOS/Linux.
- Add raylib as dependency (submodule or package manager) and a minimal example that opens a window.
- Create folder structure: `src/`, `assets/`, `data/`, `build/`, `tools/`, `doc/`.
- Add coding style and contribution notes.

**Deliverables:** Repo with buildable example `main.c` showing a window and basic input.

**Acceptance:** Project builds and runs on developer machine; `README` lists build steps.

**Notes:** Keep platform-specific code isolated; use `platform/` if needed.

---

### Milestone 2 — Core game architecture & data models
**Objectives:** Define core data structures and game state manager.

**Tasks:**
- Design `Horse` struct (stats, condition, experience, id).
- Implement `GameState` enum (MENU, TRAINING, RACING, RESULTS, EXIT).
- Implement resource loaders (images, sounds, JSON config parser).
- Create simple save/load (JSON) for one horse.
- Implement simple UI overlay system (text, progress bars).

**Deliverables:** Code with `Horse` type, save/load, and a state manager that can switch states via keys.

**Acceptance:** Create a horse object and persist it; switch between MENU/TESTING states and render horse info.

**Notes:** Keep structures serializable; plan ahead for database migration to SQLite if needed.

---

### Milestone 3 — Training stage skeleton
**Objectives:** Build the training stage flow and a single working mini-game.

**Tasks:**
- Implement training session controller: choose mini-game, apply stat changes, deduct stamina.
- Build one working mini-game prototype (e.g., Sprint Training — react to prompts).
- Implement stamina and fatigue modelling for a single day/session.
- Hook training results to horse attributes.
- Add simple UI for training results and confirmation.

**Deliverables:** Training flow that starts a mini-game, computes stat gains, updates horse, and returns to stable/menu.

**Acceptance:** Completing the mini-game changes horse stats and consumes stamina; UI shows before/after.

**Notes:** Make mini-games pluggable — define a `training_game` interface with `init/update/draw/result`.

---

### Milestone 4 — Remaining training mini-games & balancing tools
**Objectives:** Implement all training mini-games and tools to tune stat gains.

**Tasks:**
- Implement Endurance, Strength, Temperament mini-games.
- Add config file to control per-minigame stat gains (data-driven tuning).
- Implement overtraining/injury chance and cooldown rules.
- Create a simple debug/tuning UI to run many sessions quickly and view stat deltas.

**Deliverables:** 4 playable mini-games, tuning UI, config file format.

**Acceptance:** All mini-games produce plausible stat changes and are tuneable via config without recompiling.

**Notes:** Make difficulty scale with horse level and player-selected training intensity.

---

### Milestone 5 — Race engine prototype
**Objectives:** Core racing loop, rendering a track, and basic horse movement.

**Tasks:**
- Implement simple track map (flat 2D side-scrolling or pseudo-3D with scaling sprites).
- Create `Runner` entity for each horse with position, speed, lane.
- Implement simple physics: acceleration, max speed, stamina drain over time.
- Render multiple horses and a UI showing distance and positions.

**Deliverables:** Race scene where player + N AI horses run and finish; positions calculated.

**Acceptance:** Race runs from start to finish and returns placement; UI shows final standings.

**Notes:** Start with a side-view to iterate quickly; consider layering for parallax.

---

### Milestone 6 — Player controls & race strategy
**Objectives:** Allow player to influence pacing and implement gameplay systems (whip, positioning).

**Tasks:**
- Map player inputs to pacing (hold/press to sprint/push, or toggle pace modes).
- Implement whip mechanic (temporary boost with morale/stamina cost and possible penalty).
- Implement lane logic (inside lane gains small advantage but higher chance of bumping).
- Add HUD: stamina, current speed, remaining distance, position.

**Deliverables:** Controllable horse with trade-offs between speed and stamina; whip and lane options.

**Acceptance:** Player can win/lose based on smart pacing; HUD empowers decision-making.

**Notes:** Tune values so player input matters but does not trivialize training stats.

---

### Milestone 7 — AI opponents & race events
**Objectives:** Create robust AI behaviors and in-race events (surges, stumbles, bumping).

**Tasks:**
- Build AI state machine: Start, Settle, Mid-Race, Final Sprint.
- Implement randomized events and small collisions that affect speed/stamina.
- Create difficulty tiers by adjusting AI aggression and reaction.
- Add debug overlay to visualize AI decisions.

**Deliverables:** Multiple AI opponents with visible, believable race behavior.

**Acceptance:** AI shows varied behavior and provides a competitive but beatable challenge.

**Notes:** Keep AI deterministic if replay/recording is needed; use seeded RNG for reproducible races.

---

### Milestone 8 — Menus, economy, and progression
**Objectives:** Add main menu, race selection UI, currency, and progression systems.

**Tasks:**
- Implement Main Menu, Stable view, Race Browser (filter by distance, prize).
- Implement currency (entry fee, prize payout), horse experience gain, level-ups.
- Implement post-race results screen, rewards, and horse condition updates.

**Deliverables:** Complete flow from stable to race entry to results and persistent updates.

**Acceptance:** Player can enter races, receive payouts, and see updated horse stats and balance.

**Notes:** Make UI navigable by keyboard/gamepad; add context help tooltips.

---

### Milestone 9 — Polish (audio, visuals, feedback) and accessibility
**Objectives:** Improve game feel, add sound, animations, particle effects, and accessibility options.

**Tasks:**
- Add sound design (gallop loop, crowd, UI cues) and simple music.
- Implement horse animation frames or sprite swaps for speed states.
- Add VFX for sprint bursts, dust, and finish-line flourish.
- Add colorblind mode, adjustable UI scale, and input rebinding.

**Deliverables:** Visually and aurally satisfying game with accessibility options.

**Acceptance:** Multiple testers report improved clarity and enjoyment; accessibility settings visible and functional.

**Notes:** Keep audio assets small; stream large music files.

---

### Milestone 10 — QA, performance, release prep
**Objectives:** Test thoroughly, fix bugs, and prepare builds for release.

**Tasks:**
- Create test cases for training/race edge cases (zero stamina, ties, stumbles).
- Profile performance and optimize hot paths (rendering and physics).
- Add autosave and manual save; ensure migrations work.
- Create platform-specific builds and packaging (installer or compressed archive).
- Prepare simple marketing materials (screenshots, short description) if releasing.

**Deliverables:** Release candidate build and QA checklist.

**Acceptance:** No critical bugs; game playable from start-to-finish; builds for target platforms.

**Notes:** Keep a list of known issues for post-launch patching.

---

## Stretch Goals (post-launch)
- Breeding system that combines parent stats with randomness.
- Tournaments and cups with multi-race scoring.
- Local or online multiplayer.
- Advanced AI personalities and long-term horse careers.

---

## Suggested File / Module Layout
```
/src
  main.c
  game_state.c
  horse.c
  training.c
  training_games/
    sprint.c
    endurance.c
    strength.c
    temperament.c
  race.c
  ai.c
  ui.c
  assets.c
/data
  tracks.json
  horses/
assets/
  sprites/
  audio/
  fonts/
/doc
  roadmap.md
  design_notes.md
```

---

## Developer Tools & Tips
- Use CMake for cross-platform builds; add a `--build` script for convenience.
- Create an editor mode or debug hotkeys to skip training, spawn horses, or fast-forward races for testing.
- Keep game logic deterministic where possible for debugging (seeded RNG).
- Make tuning values data-driven (JSON or simple CSV) so balancing doesn’t require recompiles.

---

## Next steps I can do for you now
- Generate a code skeleton for Milestone 1 and Milestone 2 (C + CMake files + GameState manager).
- Produce the first training mini-game implementation (Sprint) in C with raylib stubs.
- Create a checklist of assets to source or make.

Tell me which of these you want next and I’ll generate files/snippets.

---

*End of roadmap.*

