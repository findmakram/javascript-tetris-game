# JavaScript Tetris

A classic Tetris game drawn on an HTML5 `<canvas>` with plain JavaScript. No libraries or build step.

**Play it:** https://findmakram.github.io/javascript-tetris-game/

![Screenshot of the Tetris game](./screenshot.png)

## Features

- Seven tetromino shapes that fall on a timer
- Collision detection against the walls, floor and settled blocks
- Full rows are cleared and award 10 points each
- Score and level panels drawn on the canvas

## Controls

| Key | Action |
| --- | --- |
| `A` | Move left |
| `D` | Move right |
| `S` | Move down |
| `E` | Rotate |

## Running locally

```bash
git clone https://github.com/findmakram/javascript-tetris-game.git
cd javascript-tetris-game
open index.html   # or double-click the file
```

## Project structure

```
index.html      Page and canvas element
style.css       Page styles
TetrisBasic.js  Game loop, shapes, input, collision and scoring
```

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
