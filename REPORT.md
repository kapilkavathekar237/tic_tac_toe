# PROJECT REPORT
## XO Arena — Tic-Tac-Toe Game

### 1. Introduction
XO Arena is a browser-based Tic-Tac-Toe game in which a user plays against the computer. The project demonstrates the use of front-end web technologies to create an interactive and responsive game.

### 2. Objectives
- To develop a working Tic-Tac-Toe game using HTML, CSS and JavaScript.
- To implement player-versus-computer gameplay.
- To provide multiple difficulty levels.
- To create a user-friendly interface with light and dark themes.
- To make the game usable on desktop and mobile screens.

### 3. Technologies Used
**HTML5:** Defines the page structure, board cells, buttons, labels and game panels.

**CSS3:** Provides the visual design, responsive layout, hover effects, colours, and light/dark themes.

**JavaScript:** Controls turns, validates moves, detects wins and draws, updates scores, and implements computer decision-making.

### 4. Game Features
1. Player vs Computer: the user plays as X and the computer plays as O.
2. Easy mode: the computer selects a random empty cell.
3. Medium mode: the computer attempts to win, blocks the player's immediate win, and otherwise makes a strategic move.
4. Hard mode: the computer uses the minimax algorithm to select an optimal move.
5. Theme switch: users can switch between light and dark modes.
6. Scoreboard: tracks wins, draws and losses during the current page session.
7. New Game: clears the board and starts another round.
8. Undo Move: allows the user to undo the most recent turn.
9. Responsive design: the layout adapts to mobile and desktop screens.

### 5. Working / Methodology
At the beginning of a round, the board contains nine empty cells and the player moves first. When the player selects an empty cell, the program records X and checks for a winning combination or a draw. If the game is still active, the computer selects an empty cell according to the selected difficulty. The process continues until a player wins or all cells are filled. The result and session statistics are then updated.

### 6. Algorithm
1. Initialize a 3 × 3 board with empty values.
2. Display the board and wait for the player's move.
3. Check whether the selected cell is empty and the game is active.
4. Place X in the selected cell.
5. Check all winning combinations and check for a draw.
6. If the game is not over, calculate the computer's move based on difficulty and place O.
7. Check for a win or draw again.
8. Repeat until the game ends.
9. Update the result message and scoreboard.

### 7. Testing
- Tested player moves and prevention of selecting occupied cells.
- Tested win and draw detection.
- Tested computer moves in Easy, Medium and Hard modes.
- Tested starting a new round and undoing a move.
- Tested switching between light and dark themes.
- Tested the responsive layout at mobile and desktop widths.

### 8. Conclusion
XO Arena demonstrates how HTML, CSS and JavaScript can be combined to build an interactive front-end game. It includes multiple computer difficulty levels, theme switching, score tracking and a responsive interface.

### 9. Future Scope
Possible improvements include two-player local mode, persistent score history, sound effects, animations and online multiplayer.
