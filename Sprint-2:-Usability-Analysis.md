### Learnability: 

The previous buttons which allowed the user to specify what type of ship they would like to place were not intuitive and provided false affordances. A button should do something to the display which is immediately visible. Rather, those buttons simply changed a sort of background data representing which type of ship the user is trying to place. By removing those buttons and imposing a ship placement order, we've made the UI more intuitive and consequently learnable. The design also adds a tutorial button, so if you don't know how to play Battleships, you can learn very quickly.

### Efficiency:

Also by removing said buttons, we have increased the application's usability efficiency. The user is able to place ships much more quickly now if they so desire, in that they do not have to click on a button outside of the board grid after every ship placement. If they wish for all of their ships to be in one orientation, they can place their ships even more quickly as they wouldn't have to ever change the orientation.

### Memorability:

As the application is so intuitive and easy to learn, memorability is not all that significant for this design. Even if you've never played the game before, you can figure it out very quickly. That being said, the UI components are fairly simple and memorizing their states is not a difficult task. For instance, it is not difficult to remember that clicking on an opponent's square will attack it, or throw an error if you've already attacked that space. Learnability and memorability sort of go hand and hand in this sense; since it is simple, it is both easy to learn and easy to remember.

### Errors:

Users may accidentally try to place a ship in a place which extends off the board, try to place two ships overlaying each other, or try to attack the same square twice. Both of these errors are handled in the back-end, meaning that it simply prevents the action from happening and tells the user that they made a mistake. As a result, the errors are not at all severe, and recovery is essentially automatic. You simply have to click the "OK" button in the error alert, and the game resumes as if nothing happened. These errors are also fairly avoidable if the user has played the game before; they should know that they cannot place a ship off of the board, place two ships on top of each other, or attack the same square twice. As a result, these particular errors should not occur too frequently, and even if they do, it is of no consequence.

However, it is also possible that the user may accidentally attack a square adjacent to the square they were trying to attack. Unfortunately, avoiding this error is essentially impossible without introducing inefficiency. It can only happen as a result of the user accidentally moving their mouse when trying to click on a square. This can happen in any desktop application. It is simply a fault of the user being unfamiliar or imperfect with their hardware of choice. The only solution would be to ask for confirmation during each attack or ship placement action, which would be extremely inefficient and only occasionally prevent errors.

### Satisfaction:

The background animation and ship images provide a certain visual satisfaction to the UI. Without them, the game is simply played on a static white background and the ships are shown as black squares. Both displays are visually appealing, and the ship images make the game more intuitive. Removing the ship type selection buttons and increasing gameplay efficiency will also satisfy the user in that they will not have to constantly click external buttons to simply place ships.