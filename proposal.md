# Proposal

## What will (likely) be the title of your project?

KingScript

## In just a sentence or two, summarize your project. (E.g., "A website that lets you buy and sell stocks.")

A two-player chess game in Python that shows the board in the terminal, checks that each move is legal, and announces check, checkmate, and stalemate.

## In a paragraph or more, detail your project. What will your software do? What features will it have? How will it be executed?

The program will be a command-line game. The player runs it with Python, and two people take turns on the same keyboard. Each turn the program prints an 8×8 board, with pieces shown as letters.
They ask for a move in coordinate form such as e2 e4. The program will keep the board in a 2D list and update that list only after a move passes the rules.
Each piece will have its own movement rules: pawns , rooks, knights, bishops, queens, and kings. 
Captured pieces will come off the board. 
The game will detect check, checkmate, and stalemate, then print which side won or that the game is drawn. Illegal input, such asa move of the other player’s piece, or a blocked sliding piece, will get a short message and a new prompt. 
The game will also keep a list of moves so the players can see what has been played.

## If planning to combine 1051's final project with another course's final project, with which other course? And which aspect(s) of your proposed project would relate to 1051, and which aspect(s) would relate to the other course?

Not applicable

## If planning to collaborate with 1 or 2 classmates for the final project, list their names, email addresses, and the names of their assigned TAs below.

working alone
## In the world of software, most everything takes longer to implement than you expect. And so it's not uncommon to accomplish less in a fixed amount of time than you hope.

### In a sentence (or list of features), define a GOOD outcome for your final project. I.e., what WILL you accomplish no matter what?

A two-player terminal game with a printed board, turns, and legal moves for all six pieces, including captures. Illegal moves are rejected and the same player is prompted again.

### In a sentence (or list of features), define a BETTER outcome for your final project. I.e., what do you THINK you can accomplish before the final project's deadline?

Everything in the good outcome, especially check, checkmate, and stalemate, andddd hopefully a printed move history.

### In a sentence (or list of features), define a BEST outcome for your final project. I.e., what do you HOPE to accomplish before the final project's deadline?

Everything in the better outcome, plus a computer opponent that plays a legal move, and the ability to save a game to a file and resume it later.

## In a paragraph or more, outline your next steps. What new skills will you need to acquire? What topics will you need to research? If working with one of two classmates, who will do what?

I need to look up the official rules so those it can match real chess. 
I will start by storing the board as a list of lists and printing it after every move, using an empty starting position so the display is easy to check.
Next I will write one function per piece that returns the squares that piece can reach, and test those functions on their own before the pieces interact.
The harder part is check: after a candidate move I will copy the board, apply the move on the copy, and see whether the mover’s king is attacked.
 Save and load can be a text file of the move list, replayed from the start. I am working alone, so the order above is the order I will build it.
