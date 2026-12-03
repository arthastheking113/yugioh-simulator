# Contributing

Thanks for helping! This project has no build step: edit files, reload the browser.

## Workflow

1. Fork, then branch from `main` (`fix/...` or `feat/...`).
2. Make your change and test it in a browser, including **record → replay** of the action you touched.
3. Bump the `?v=N` query string in `index.html` for every JS/CSS file you changed (cache-bust).
4. Open a pull request describing what changed and how you tested it. Screenshots/GIFs help for UI changes.

## Rules for game-state code

1. **Log every action** — any state change must call `board.playlog.writelog(step)`, or replay desyncs.
2. **Mutate through `board.updateItem()`** — never set `card.property` directly.
3. **Keep export/import in sync** — new card properties go in both `Board.exportState()` and `Board.importState()`.

The simulator never enforces game rules — please don't add rule enforcement.

## Docs

If your change affects architecture or event flow, update [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
More design notes live in `.claude/app-knowledge/` and `docs/`.

## Style

Match the surrounding code. Colors go in `css/theme.css` as CSS variables. Don't hand-edit `js/example.js` (generated sample data).

By contributing you agree your contribution is licensed under the [MIT License](LICENSE).
