As a Battleships player, I would like to be able to move my entire fleet one square in a single direction twice per game, but only after sinking two enemy ships, so that I can avoid enemy attacks and confuse the enemy.

Acceptance tests:

- Buttons to move fleet appear after sinking two enemy ships
- Moves entire fleet one square in specified direction (N, E, S, or W)\
- If a ship is at the edge of the board, it does not move in that direction. It stays in place
- The board attack results do not change from the fleet movement
- The ships moved still have the same squares damaged as before (will need to store attack result information for each ship's occupied square)