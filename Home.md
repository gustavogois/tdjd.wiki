# Welcome to the Tic-Tac-Toe v2 wiki!

## Tic-Tac-Toe v2 requirements

The requirements of our Tic-Tac-Toe v2 application are simple. We should add a persistent storage so that players can continue playing the game at some later time. We'll use MongoDB for this purpose.

*Add MySQL persistent storage to the application.*

### Requirement 1 – store moves

We should be able to save each move to the DB. Since we already have all the game logic implemented, this should be trivial to do. Nonetheless, this will be a very good example of mock usage.

*Implement an option to save a single move with the turn number, the x and y axis positions, and the player (X or O).*

### Requirement 2 – store every turn

Let us employ the TicTacToeCollection methods inside our main class TicTacToe. Whenever a player plays a turn successfully, we should save it to the DB. Also, we should drop the collection whenever a new class is instantiated so that a new game does not overlap the old one. We could make it much more elaborate than this; however, for the purpose of this chapter and learning how to use mocking, this requirement should do for now.

*Save each turn to the database and make sure that a new session cleans the old data.
Let's do some setup first.*