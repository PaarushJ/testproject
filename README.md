# testproject — Flipbook Animator

A tiny, no-build, frame-by-frame animation tool that runs entirely in the browser.

**[Open the live page](#)** once GitHub Pages is enabled (see below).

## Features
- Draw each frame with a pencil/eraser (adjustable size and color)
- Onion skinning — see the previous frame as a faint guide while you draw
- Add, duplicate, delete, and reorder frames
- Play back your animation with adjustable FPS and looping
- Export the animation as a downloadable `.gif`
- Save/load your project as a `.json` file, plus autosave to your browser's local storage

## Running it
Just open `index.html` in a browser — no build step, no server, no dependencies to install.
It's also hosted live via GitHub Pages once enabled on this repo (Settings → Pages → deploy from `main` / root).

## Tech
Plain HTML/CSS/JavaScript and [gif.js](https://github.com/jnordberg/gif.js) (vendored in `vendor/`) for GIF encoding.
