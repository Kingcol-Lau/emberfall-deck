# emberfall-deck

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Kingcol-Lau/emberfall-deck/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Kingcol-Lau/emberfall-deck/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Emberfall Deck is a complete, original roguelike deckbuilder that plays offline
in a desktop browser. Climb 6 rooms — fights, a rest shrine, an elite, and the
Ash Tyrant boss — draft a card after each victory, and manage energy, block,
poison and strength while reading enemy intents. Ten distinct cards, five
enemies, mouse or keys 1-9 plus Space, and `?seed=N` for a reproducible run.

## Run it

```sh
node serve.ts   # then open http://localhost:8080
# or just open game/index.html in a browser — no network, no build step
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # hand-in: writes out/dossier.json
```

MIT license. The screenshots in `screenshots/` are real renders of the game,
taken in headless Chrome at the poses listed in `shots.json`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
