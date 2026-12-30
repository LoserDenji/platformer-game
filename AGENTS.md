# AGENTS.md

This file guides any agent or contributor working on this repository.

## Repo overview

`platformer-game` is a single-page browser game called **Devil Run**. A devil runner races across moonlit rooftops, double-jumps gaps, and collects paper lanterns in an endless night run.

- There is no build step and no backend. The game is plain HTML, CSS, and JavaScript in `index.html`.
- The game is hosted on GitHub Pages. Deployment runs from `.github/workflows/deploy.yml` on every push to `main`.
- The game must stay playable on both desktop and mobile (touch screen). Any change must keep keyboard, mouse, and touch controls working.

## Structure

- `index.html` — the whole game: markup, styles, and game logic.
- `sdk.js` — the 1-click remix adapter used by the Studio. Do not edit unless the remix contract changes.
- `game.json` — game metadata used by the platform (title, skins, params, i18n).
- `assets/` — base art: `fox.webp`, `lantern.webp`, `rooftop.webp`, `village.webp`, plus `assets/chainsawman/`, `assets/apocalypse-character-pack/`, and `assets/postapocalypse-asset-pack/`.
- `skins/` — alternate looks (`xmas`, `space`, `sea`), each with its own `assets/`.
- `themes/` — theme thumbnails (`original.webp`, `xmas.webp`, `space.webp`, `sea.webp`).
- `heroes/` — selectable hero sprites (`h0.webp`, `h1.webp`).
- `cover.webp` — cover image.
- `.github/workflows/deploy.yml` — GitHub Pages deploy workflow.
- `README.md` — project readme.

## Workflow: change, then PR, then merge

Every change must follow this workflow. Do not push directly to `main`.

1. Create a feature branch from `main`.
2. Make the change on the feature branch.
3. Commit with a clear message.
4. Push the feature branch.
5. Open a pull request into `main`.
6. Review the change. Merge the pull request only after review.
7. Let the GitHub Action deploy to GitHub Pages.

Direct commits or direct pushes to `main` are not allowed. If a change must reach `main`, it must go through a pull request.

## Compatibility requirement

Every change must keep the game playable on both desktop and mobile (touch screen):

- Desktop: keyboard (Space, arrows, W, P, Esc, R) and mouse.
- Mobile: touch input (tap to jump, on-screen controls).
- Layout must not break on small screens. Test on a phone-sized viewport.
- Do not remove or disable touch handlers, pointer events, or the responsive canvas sizing.

## Development notes

- Run locally with any static server, for example `python3 -m http.server 3001`.
- There is no build step. Edit `index.html` directly.
- Keep all game logic in front-end code so it works on GitHub Pages.
- The seeded map generator uses `?seed=N` to replay a layout. Keep that working.
- Before creating any new art, inspect the existing asset packs in `assets/` (`chainsawman`, `apocalypse-character-pack`, `postapocalypse-asset-pack`) and reuse or adapt their sprites first.