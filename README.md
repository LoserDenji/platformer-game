# Devil Run

Play: https://loserdenji.github.io/platformer-game/

A pixel platformer. Guide a devil runner across moonlit rooftops. Double-jump the gaps and gather glowing paper lanterns in an endless night run.

## Play

The game runs in the browser. Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 3001
```

Then open http://127.0.0.1:3001.

## Controls

- Space / Up / W / click / tap: jump. Hold for more height. Press again in the air for a double jump.
- Down / S / on-screen SLIDE button: slide (short speed boost).
- P / Esc: pause.
- R: restart.
- Sound button: mute and unmute.

## Skins

The game supports alternate looks. Add `?skin=xmas`, `?skin=space`, or `?skin=sea` to the URL. Add `?seed=N` to replay a generated map layout.

## Project structure

- `index.html` — game (markup, styles, logic).
- `sdk.js` — remix adapter for the Studio.
- `game.json` — game metadata.
- `assets/` — base art.
- `skins/` — alternate looks and their art.
- `themes/` — theme thumbnails.
- `heroes/` — selectable hero sprites.
- `cover.webp` — cover image.
- `.github/workflows/deploy.yml` — GitHub Pages deploy workflow.

## Credits

Character sprite: "FreeChainsawman" by murasakiao (https://murasakiao.itch.io/chainsaw-man-sprite). Used under the asset's license (personal and commercial use, modification allowed; no redistribution or resale).

Apocalypse Character Pack by cuddle-bug (https://cuddle-bug.itch.io/apocalypse). Commercial and non-commercial use allowed; modifications allowed; redistribution or resale prohibited.

Post-Apocalyptic Pixel Art Asset Pack by TheLazyStone (https://thelazystone.itch.io/post-apocalypse-pixel-art-asset-pack). Free for non-commercial use; commercial use requires payment; redistribution prohibited.

Basic template: https://github.com/nexu-io/opengame/tree/main/templates/games/lantern-hop

## Deploy

Pushes to `main` trigger the GitHub Pages deploy workflow. In the repo settings, set Pages source to **GitHub Actions**. The live URL is `https://<owner>.github.io/platformer-game/`.