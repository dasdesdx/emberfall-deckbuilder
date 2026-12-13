# EMBERFALL — a roguelike deckbuilder

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/dasdesdx/emberfall-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/dasdesdx/emberfall-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)'s "Make the best roguelike deckbuilder game" bounty, $100 in USDC. Run: open `game/index.html` in a desktop browser.

The Ninth Bell tolls at the summit and the ash never settles. Climb a
branching 12-floor map, build a deck from the embers of every fight, read
each enemy's intent, and ring the bell silent — or join the ash.

## How to play

Open `game/index.html` — no network, no build step.

- **Map:** click a glowing room to ascend — battles, elites (relic drops),
  events, rest sites (heal or upgrade), shops, then the boss
- **Combat:** 3 Energy per turn, draw 5. Click a card (or keys **1–9**);
  targeted cards ask you to click an enemy. **E** ends the turn, **P**
  drinks a potion
- **Intents:** enemies telegraph attack / block / buff / debuff above their
  heads — Block today or burn tomorrow?
- **Deckbuilding:** win 1-of-3 card rewards, buy/remove cards, upgrade at
  rest sites, collect 8 relics with real synergies
- **Statuses:** Strength, Block, Vulnerable (+50% taken), Weak (−25%
  dealt), Burn (damage over time), powers that scale every turn

## Features

- 22 original cards across starter/common/uncommon/rare, upgrades included
- 8 enemy types with distinct intent patterns, 2 elites, 1 boss
- Procedural branching map, events with choices, shop economy, potions
- Animated cards, floating damage numbers, WebAudio sound effects
- Single offline HTML file, vanilla JS, zero dependencies

## Submission

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and
writes the dossier via the kit's `vendor/makefun-game.ts`, unchanged.
MIT licensed.
