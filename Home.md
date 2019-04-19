# Game Settings
- set local or computer opponent
- set board size

# Game Play
- renders board and message
- current player makes move
- updates board
- check for win / tie / continue
- switch player
- Loop through Game Play again


***
# Classes

## Player
- **get move**
- **current player**
- **opponent**

Subclass: Human
- **get move** -> gets from IO & validate input
- _validate input_ -> throws Error -> output error message

Subclass: Computer
- **get move** -> picks randomly

## IO
- get input
- output board
- output message

## Board
- **update board** 
- board position is available
- board is full 
- update board position
- **board state**

## String Board
- generate string board

## Win Checker
- **analyze**
- board converter

## Messages
- win message
- error messages
- tie message
- play message