# Decodify - NEXUS AI Module (Person 4)

My part of **Team ROOTx's Decodify game**, built for the DECODE December 2026 hackathon.
Game stack: Phaser 3 + TypeScript + Vite.

Team repo: <TEAM-REPO-LINK-HERE>

## My role

Person 4, AI and Advanced Systems Engineer.

## What I built

| File | What it does |
| --- | --- |
| `src/ai/nexus.ts` | NEXUS hint system: player snapshot in, short gameplay hint out |
| `src/ai/levelFacts.ts` | Authored facts per level, used for offline hints |
| `src/systems/RunAnalytics.ts` | Run stats and rank calculation |
| `docs/NEXUS_INTEGRATION.md`, `docs/NEXUS_README_SECTION.md` | Integration and setup notes |
| `tests/unit/nexus.test.ts`, `tests/unit/runAnalytics.test.ts` | Unit tests |

`src/ai/client.ts` (organizer starter), `src/systems/GameState.ts` and `src/core/EventBus.ts` are shared files, included only so the tests run on their own.

## Run the tests

```
npm install
npm test
```

A full TypeScript typecheck needs the rest of the game from the team repo.

## Setup for live hints

Copy `.env.example` to `.env.local` and add your own gateway values. Never commit `.env.local`. The game stays playable offline with authored level facts.
