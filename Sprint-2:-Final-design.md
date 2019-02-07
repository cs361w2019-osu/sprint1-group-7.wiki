Check the Sprint 2: Usability Analysis Wiki page for an analysis of this design's usability with regards to Nielsen's 5 quality components of usability.

For our final design, we will incorporate elements from Jinning's designs 2 and 3, as well as a single element present in all of Alexander's designs.

From Jinning's design #2, it will have a background animation. It should be a simple animation with not a lot going on; perhaps simply a moving animated ocean.

From Jinning's design #3, it will have an instructions / tutorial button which will display a modal to explain how to play the game.

From Alex's designs, it will remove the buttons for selecting a ship type, and instead impose a particular order; the player will be forced to first set down their battleship, then their destroyer, and finally their minesweeper. This way, no buttons will be necessary, and the UI will be less cluttered. At the same time, this is a practice of usability; By imposing an order, the client will prevent the user from attempting to do something which the server would deem against regulations anyhow: setting multiple of the same ship type.

The locations of the player's ships will be displayed as simple ship silhouettes, overlaid on top of the table cells.

It will be a vertical display as the game is generally played, with the opponent's board being displayed above the player's; this is the default display, so nothing needs to be changed here.

Game states:

Set up / blank: http://i66.tinypic.com/2cwmura.jpg

No buttons for ship selection, simply forced to place ships in predetermined order. After setting ships, state switches to gameplay mode. The boards and the vertical ship orientation selection checkbox are the only interactable UI elements.

Gameplay: http://i65.tinypic.com/16asnfc.jpg

Clicking a spot highlights as per the default design. Blue means miss, gold means hit.

Error: http://i68.tinypic.com/xpr8ds.jpg

When the server returns a status other than 200 / OK, the error will be displayed by a javascript alert at the top of the browser.