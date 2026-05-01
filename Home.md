## What needs to be built : 

Three things, and only three:

1. A way to track the board state — because the engine doesn't give you the full board, it only gives you one move at a time. You must reconstruct the board in your head by recording every move played.
2. A way to compute legal moves — given your internal board state, what moves are actually allowed right now?
3. An AI brain — given the legal moves, which one should you pick?

### # What is GameRules.h for?
This file answers one question: what are the rules? No AI decisions here, just pure rule enforcement. It will contain 4 functions:

- checkWin — did someone win a small board? Or the big board?
"Give me a small board to look at and tell me which player to check for — I'll tell you true or false whether that player won."

- playMove — apply a move to the game state, update everything
- getLegalMoves — what moves are actually allowed right now?
- isGameOver — is the game finished?

