## What needs to be built : 

Three things, and only three:

1. A way to track the board state — because the engine doesn't give you the full board, it only gives you one move at a time. You must reconstruct the board in your head by recording every move played.
2. A way to compute legal moves — given your internal board state, what moves are actually allowed right now?
3. An AI brain — given the legal moves, which one should you pick?

## The logic behind the files : 
- Board.h — because its only job is to describe the board. When your teacher asks "where do you define your data structures?" you point at one file with a clear name.
- Rules.h — because it answers one question: what are the rules? Nothing in this file makes decisions, it only enforces. Easy to explain at the oral.
- AI.h — the simplest possible name for the most important file. When your teacher asks "show me your algorithm", you open this file.

### # What is GameRules.h for?
This file answers one question: what are the rules? No AI decisions here, just pure rule enforcement. It will contain 4 functions:

- checkWin — did someone win a small board? Or the big board?
"Give me a small board to look at and tell me which player to check for — I'll tell you true or false whether that player won."

- playMove — apply a move to the game state, update everything
- getLegalMoves — what moves are actually allowed right now?
- isGameOver — is the game finished?

### # What is MyIA.h for?
This is your AI brain. It has one job — given a GameState, return the best Move. Everything in GameBoard.h and GameRules.h was built to serve this file.
We'll build it in two stages:

First a random AI — picks any legal move randomly. This lets you test that everything compiles and connects to the teacher's engine before worrying about strategy.  
Then Minimax with Alpha-Beta — the real algorithm that actually thinks ahead.

Starting with random is important — if something is broken you want to know it's a rules bug, not an AI bug.
### After a player plays a move, 5 things need to be updated in order:

1. Place the piece — put currentPlayer into the cell that was played
2. Check if that small board is now won — if yes, update isWon, winner, and bigBoard
3. Check if the big board is now won — if yes, the game is over
4. Calculate the next forced board — the cell position inside the small board tells you which small board the next player goes to
5. Switch the current player — X becomes O, O becomes X

# Strategy choice : 
<img width="1055" height="406" alt="image" src="https://github.com/user-attachments/assets/680a4fdb-611d-4ed7-94cb-254210e73fec" />  
<img width="1055" height="405" alt="image" src="https://github.com/user-attachments/assets/9f17957f-f18b-4809-b0ae-c45b2283d3ef" />  
<img width="1055" height="409" alt="image" src="https://github.com/user-attachments/assets/3b3d4306-0cc6-4d20-932c-4c2fd7f3a3cb" />  
<img width="1055" height="296" alt="image" src="https://github.com/user-attachments/assets/8e5175fb-899a-4cda-a18f-bebaa1f86cc8" />  

The best approach would be this two-step plan:  

Step 1 — Minimax + Alpha-Beta at depth 3 with a basic evaluate(). This beats EASY and MEDIUM reliably.  

Step 2 — Improve evaluate() progressively. Each improvement is one small addition, this is what pushes you toward HARD_1.  The things that make the biggest difference in evaluate() for Ultimate Tic-Tac-Toe are: rewarding two-in-a-row threats on the big board, rewarding center control, and penalising moves that send the opponent to a free board.

  




