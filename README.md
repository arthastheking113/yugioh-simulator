# YuGi-Oh! Simulator

A browser-based Yu-Gi-Oh! board simulator for recording, replaying and sharing combos.
No npm, no build step, no game-rule enforcement — just HTML/CSS/JS.

**Live demos:** [simulator.ygovietnam.com](https://simulator.ygovietnam.com/) (VN) · [simulator.metaduelist.com](https://simulator.metaduelist.com/) (US)

Used as the combo viewer on [ygovietnam.com](https://ygovietnam.com/) and [metaduelist.com](https://metaduelist.com/).

## Features

- Drag cards between hand, monster/spell-trap zones, field, GY, banish, deck and Extra Deck
- Xyz overlays, phases, dice/coin, card info panel, Basic/Advanced board view
- Every action is logged and can be replayed step by step
- Combo graph: a visual flow chart of a recorded combo
- Export/import the full board state as JSON
- Themes

## Quick start

```sh
git clone https://github.com/arthastheking113/yugioh-simulator.git
cd yugioh-simulator
```

Open `index.html` in a browser. If your browser blocks local file features, serve the folder instead, e.g. `python -m http.server` and visit `http://localhost:8000`.

## Embedding / API

```js
board.exportState('json');      // or 'array'
board.importState(objOrJson);   // restore a saved board
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for how the `PlayLog`, `Card`, `Collection` and `Board` classes fit together.

## Contributing

Issues and pull requests are welcome — read [CONTRIBUTING.md](CONTRIBUTING.md) first.
Please follow the [Code of Conduct](CODE_OF_CONDUCT.md). Security issues: see [SECURITY.md](SECURITY.md).

If you use this module in your site, a link back to this repo is appreciated.

## License

Code is [MIT](LICENSE). Made with ❤️ in Vietnam.

*Yu-Gi-Oh! is a trademark of Konami. This is an unofficial fan project, not affiliated with or endorsed by Konami. Card names and artwork belong to their respective owners.*
