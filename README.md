# Recursive Tic-Tac-Toe

A browser-based recursive tic-tac-toe game supporting standard tic-tac-toe, ultimate tic-tac-toe, and deeper board levels.

- Available online at [https://crw405.github.io/uttt/](https://crw405.github.io/uttt/)

## Features

- Generates nested 3×3 boards from a user-selected game depth.
- Alternates X and O marks, restricts moves to the valid board after each move, and awards free moves when a target board is complete.
- Captures nested boards and detects root-level wins or draws.
- Highlights corresponding boards while moving over cells.
- Supports mouse drag panning and scroll-based zooming for larger boards.

## Run

The game has no build step. Serve `uttt/` with a static HTTP server so the JavaScript modules load correctly:

```sh
cd uttt
python3 -m http.server
```

Then open `http://localhost:8000/`.

