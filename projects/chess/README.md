# Chess in C

[Play locally and run the tests](https://github.com/elliottmkinsley/Chess-in-C) · [Watch the original walkthrough](https://www.youtube.com/watch?v=c5EpBuiD3CU) · [Part two](https://www.youtube.com/watch?v=AzvSEgOATyM)

I wrote my own chess rules engine in C in 2024. I started with how each piece moves, then worked through what makes a move legal. A rook might have a clear path across the board, but moving it could expose its own king to check.

The engine handles move validation, castling, check, checkmate and stalemate. I built a graphical board in Python with Pygame and gave the two programs a small text protocol.

## What happens when you click a piece?

1. Python sends the square's row and column to the C program through standard input.
2. The engine evaluates the position and writes three 8 × 8 grids to standard output. One identifies the pieces, another records which side they belong to, and the third marks the squares to highlight.
3. A background thread in Python reads the response one line at a time and puts it in a queue. The board reads the grids and game status from that queue to update the display.

That third grid is what lets the board show where a piece can move. I could change how I drew those highlights in Pygame without having to write the rules for every piece a second time in Python.

## Where it went next

The C engine started as my solo project. Later, my five-person class team used it as the foundation for a separate chess application.

[Back to my profile](../../README.md)
