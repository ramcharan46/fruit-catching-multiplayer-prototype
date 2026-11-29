# Fruit Catching — Multiplayer Prototype — PRO-C40

A p5.play fruit-catching exercise with player registration, basket sprites, fruit artwork and score tracking. Firebase Realtime Database synchronizes game and player state.

## Preview locally

From the repository root, start a static HTTP server with Python 3 and open <http://localhost:8000> in a browser.

```sh
python -m http.server 8000
```

The page loads scripts from a CDN and needs network access.

For a local demo with persistent state, configure a Firebase Realtime Database that you control in `index.html`. Use the paths read and written by the sketch and game scripts.

## Source guide

- [index.html](index.html)
- [js/form.js](js/form.js)
- [js/game.js](js/game.js)
- [js/player.js](js/player.js)
- [libraries/matter.js](libraries/matter.js)
- [libraries/p5.dom.min.js](libraries/p5.dom.min.js)
- [libraries/p5.js](libraries/p5.js)
- [libraries/p5.play.js](libraries/p5.play.js)
- [libraries/p5.sound.min.js](libraries/p5.sound.min.js)
- [sketch.js](sketch.js)
- [style.css](style.css)

The repository also includes artwork, models, or audio loaded by the scene. Keep assets at their checked-in paths when serving the project.
