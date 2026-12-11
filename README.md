<p align="center">
  <a href="https://www.livive.net/">
    <img src="docs/assets/livive-banner.png" alt="Livive — interactive portfolio of games, AI/ML, vision, language, and dev tools" width="100%">
  </a>
</p>

# pri-livive-net

A zero-build, browser-based princess play studio: layered SVG dress-up, makeup,
coloring, ballroom decorating, a playable piano, Royal Academy lessons, and
kindness-driven story episodes.

[![CI](https://github.com/jpeckenpaugh/pri-livive-net/actions/workflows/ci.yml/badge.svg)](https://github.com/jpeckenpaugh/pri-livive-net/actions/workflows/ci.yml)
[![Live demo](https://img.shields.io/badge/live%20demo-pri.livive.net-e85d9f.svg)](https://pri.livive.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](#license)

**▶ [Play in the browser](https://pri.livive.net/)** — dress up a princess,
decorate a ballroom, play the royal piano, and complete academy lessons.

<p align="center">
  <a href="https://pri.livive.net/">
    <img src="docs/assets/screenshot.png" alt="Princess Play Time dressing studio with a custom SVG princess, royal name, and dress-up tabs" width="100%">
  </a>
</p>
<p align="center"><sub><a href="https://pri.livive.net/">Play live</a> · <a href="https://www.livive.net/p/pri-livive-net/">Livive project page</a></sub></p>

## What it is

- **Zero-build browser game.** Native ES modules and JSON data served as static
  files — no bundler, framework, or compile step.
- **Paper-doll studio.** Layer-by-layer 2D SVG princess with skin tones, hair,
  gowns, tiaras, accessories, makeup, wings, powers, pets, and named pals, all
  autosaved to `localStorage`.
- **Ballroom, prince, and piano.** Decorate a grand ballroom, invite guests,
  waltz with the prince, and play a 13-key Web Audio piano with preset songs.
- **Royal Academy and stories.** Five interactive subjects — math, spelling,
  science, music, and geography — earn Royal Stars, while five-beat episodes
  with Princess Maya explore kindness choices and multiple endings.
- **Castle, shop, and carriage.** Build and furnish a castle (ballroom, bedroom,
  kitchen/dining), spend stars in the Royal Shop, and customize a royal carriage.

## Quick start

```sh
npm start     # serves the app at http://localhost:4174
npm test      # runs 801 node:test checks
```

Or run the same static site in a container:

```sh
docker compose -f docker/compose.yaml up --build
```

Then open [http://localhost:4174](http://localhost:4174).

## Automation API

The running page exposes a small, permanent control surface for guided demos:

```js
window.princess.version; // 1
window.princess.control.getState(); // plain JSON snapshot + tour status
window.princess.control.startTour(); // style a look, open the first story,
                                     // choose kind options, finish the episode
window.princess.control.stopTour();  // cancel pending steps
window.princess.control.restart();   // stop + start again
```

Tour steps, story completion, lesson completion, and tour completion dispatch
`princess:event` with `{ v: 1, type, label, ... }` (`turn`, `win`, `score`,
`state`, `step`). Real keyboard or pointer input stops the tour immediately.

## Documentation

| Doc | Contents |
| --- | --- |
| [Phase 1](docs/PHASE1_DECISIONS.md) | architecture, paper-doll scope, coloring, makeup, audio, testing |
| [Phase 2](docs/PHASE2_DECISIONS.md) | ballroom scene, themes, decor options, state persistence |
| [Phase 3](docs/PHASE3_DECISIONS.md) | piano keys and synthesis, prince character, dance animation |
| [Phase 4](docs/PHASE4_DECISIONS.md) | character types, magical powers, companion pets |
| [Phase 5](docs/PHASE5_DECISIONS.md) | Royal Academy subjects, lessons, stars, save migration |
| [Phase 6](docs/PHASE6_DECISIONS.md) | five-beat episodes, choices, endings, read-aloud speech |

## Project layout

```
index.html     app shell and Google Fonts
src/           ES modules: UI, state, SVG art, ballroom, piano, lessons, episodes
css/           theme, responsive layout, and CSS keyframe animations
data/          JSON content for princess, ballroom, lessons, episodes, and castle
test/          node:test suites and data validation
docs/          phase decision records and README assets
docker/        nginx image and compose file
config/        app name and port defaults
```

The `pp-livive-net/` and `kor-livive-net/` folders are sibling-game git
submodules kept in the same workspace.

## License

MIT License © 2026 Jarad Peckenpaugh. See [LICENSE](LICENSE).

-----

[![Mapped by AI-Atlas](https://getaiatlas.com/api/badge/jpeckenpaugh/pri-livive-net)](https://getaiatlas.com/projects/jpeckenpaugh/pri-livive-net)
