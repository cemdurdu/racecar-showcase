# RACECAR (showcase)

A top-down 2D racing game with a career mode, online multiplayer and a race AI that is tuned by simulation against the owner's own lap data.

This repository is a **showcase**. The game source is private and is not included here. It contains screenshots, an explanation of how the game was built, and short code excerpts from the race AI.

## Who did what

I am the product owner. I do not write the code by hand. I define what the game should do, make the design decisions, review results, and play every version. The code is written by AI agents that I direct: a Claude Code orchestrator that delegates to specialist agents, plus OpenAI Codex and Google Gemini for independent work and review. How that is organised is described in [docs/agent-workflow.md](docs/agent-workflow.md). The point of this project, for me, is the operations side of it: planning work, splitting it across workers, gating quality, measuring outcomes and iterating.

## The game

Top-down racing on hand-built circuits, with a car-parts garage, tyre wear and weather, pit stops, and a full race weekend (practice, qualifying, race).

![Main menu (earlier build)](media/main-menu.png)

### Features

- **Career mode**: teams, a season calendar, a garage with upgradeable parts, sponsor contracts, standings and a stats page.
- **Online multiplayer**: lobbies, invites, shared career seats, replay transfer.
- **Quick race**: one-off races with rules (collisions, track limits, penalties, damage, tyres, weather, AI difficulty).
- **Time trial**: 37 circuit definitions, with an AI ghost on the circuits that have one.
- **Replays**: recorded races can be re-watched, including qualifying.
- **In-game updater**: the game checks for a new version and updates itself.
- **Four UI languages**: English, Turkish, German, Spanish (one translation table, tested for missing keys and placeholder order).
- **Race AI** on 10 circuits (full field, pit strategy, tyre wear, weather); see [docs/race-ai.md](docs/race-ai.md).

![Garage](media/garage.png)
![Career stats](media/career-stats.png)
![Quick race rules](media/quick-race-rules.png)
![Session tyre settings](media/session-tyres.png)

### Circuits

Circuits are drawn as top-down maps with kerbs, barriers, pit lanes and scenery. Names are place names only.

![Monza, full map](media/monza-full-track.jpg)
![Barcelona, grid and pit lane](media/barcelona-grid.png)
![Budapest, corner section](media/budapest-corners.png)

## How it is built

- **Engine**: Godot 4, with game logic in GDScript and a small C++ GDExtension for the parts that must be fast (parts of the AI driving and the race simulation). The game falls back to GDScript if the native library is absent.
- **Data-driven**: circuits, racing lines, speed plans, kerbs, barriers, teams and balance tables are data files, not code. Small tools (Python / JavaScript) check and preview that data.
- **Deterministic simulation**: the same code runs in the game and in headless simulations, so a change to the AI can be measured over many races without a window.
- **Layout**: `features/` is split by area (ai, career, garage, network, racing, replay, tracks, ui, update, ...).

## Development process

- **Versions**: development started in early October 2026. The version label has reached v167, shipped to a small group of testers. Each version has release notes, a changelog entry and a git tag (clean numbered tags in the private repository start at v148).
- **Test gates before release**: a headless test suite of 649 test files must pass, with a short list of known flaky tests reported separately rather than ignored. Docs are checked by a script. A release checklist requires a named baseline, a full-suite run, a docs check, and a multi-track career race check (20 cars, dry and wet, three seeds, on every circuit with AI) that reports penalties, track-limit events and retirements and compares them to the previous release.
- **Simulation-based AI tuning against human laps**: the AI's racing lines and speed plans are compared to my own time-trial laps. A change to the AI is accepted only if the simulation gates pass (clean racing, few penalties and contacts, no retirements) and lap times do not get worse. The reference for "fast" is a human lap, not a number picked by the AI.
- **Docs kept current**: every batch of work updates the document that owns the topic (decisions with reasons, current state, per-version done list, open work).
- **Delegation log**: each delegated task is logged with the agent used and the quality of the result, and that log is used to pick agents next time.

## Numbers

Counted from the v167 source tree on 2026-12-20.

| What | Value |
|---|---|
| Game code, GDScript (`features/`, `app/`) | about 88,800 lines |
| Game code, C++ GDExtension | about 2,100 lines |
| Test code (GDScript) | about 121,000 lines in 649 test files |
| Circuit definitions | 37 (plus one test oval) |
| Circuits with full race AI | 10 |
| Commits | about 3,700 |
| Version label | v167 |
| UI languages | 4 |
| First commit | 2026-10-04 |

## Not included

The source code, the game's art assets, the AI's data files and the build pipeline are not in this repository.
