As a modified Battleships player, I would like my Destroyers to have a captain's quarter in middle square. I want the ship to sink immediately when the captain's quarters are hit twice (the first hit counts as a miss), so that I do not get bored having to play with the original rules of Battleships.

Details: The ship class will be the parent. It will be abstract, and it will have an abstract method called checkIfQuarters(Square s) which will be implemented only in the children. A Destroyer class will be one of these children, and its implementation will return true if that square represents the middle / second square in its list of occupied squares. In the board class, if the ship gets hit, it will check if its the captain's quarters. If it is, it will mark it as a SUNK / SURRENDER, and mark all of the ship's squares as hit.

Confirmation / CI tests: Hitting a destroyer's captains quarters should always result in a SUNK or SURRENDER result. Hitting the destroyer's other squares will result in a HIT.

Browser test: When hitting the captain's quarters, the returned JSON game state object should mark ALL of the destroyer's squares at hit / sunk.