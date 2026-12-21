# AVENTRA

**One world. Endless ways to play.**

AVENTRA is a modular, 3D-inspired web gaming platform bringing together sports, skill-based competition, mystery, learning, life simulation, and adventure.

## Development status

The project is in **Stage 0 — Foundation**. This stage establishes the repository conventions, technical baseline, and architecture documentation. Gameplay features will be added in gated stages.

## Planned worlds

- **Sports City** — football challenges, tournaments, and player statistics.
- **Champions Arena** — regulated sporting competitions and timing-based challenges.
- **Mystery World** — investigations, clues, riddles, and escape-room missions.
- **Brain Academy** — mathematics, spelling, vocabulary, memory, and geography.
- **LifeVerse** — home, business, shopping, and everyday-life simulation.
- **Adventure Realm** — exploration, treasure hunts, collectibles, and environmental puzzles.

## Technology baseline

- React + TypeScript + Vite
- Three.js + React Three Fiber for 3D scenes
- Modular TypeScript game systems
- Supabase integration planned for optional accounts, cloud saves, and future online features

## Local development

Requirements: Node.js 20.19+ or 22.12+, and npm.

```bash
npm install
npm run dev
```

Quality checks:

```bash
npm run typecheck
npm run build
```

## Project principles

1. Build and verify one stage at a time.
2. Keep worlds independent and consistently structured.
3. Keep gameplay/engine state separate from React interface state.
4. Route persistence and backend access through service interfaces.
5. Design responsively for desktop, tablet, and mobile.
6. Keep the core experience free-to-play and avoid pay-to-win mechanics.

See [docs/architecture.md](docs/architecture.md), [docs/world-contract.md](docs/world-contract.md), and [docs/asset-pipeline.md](docs/asset-pipeline.md).
