As a user I want to be able to be able to attack my opponents battleship so that I can potentially destroy their ships and win the game.

Acceptance tests:

Attacking an unoccupied square should result in a miss.

Attacking an occupied square that has not been attacked should result in a hit, or a sunk if the ship is sunk, or a surrender if it was sunk and it was the last ship.

Attacking an already attacked square should result in an invalid attack response.