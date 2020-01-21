### General Game Play
Each turn, the player draws a new card and must place the corresponding tile on the playing field. In each game there is exactly one 'second chance'. If the second chance button is pressed, the player draws another card. The aim of the game is to connect as many cities and factories as possible and to place power plants and parks in such a way that they score as many points as possible.

## Score
### General Tiles
These tiles are placed randomly on the playing field by the computer.

![City](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile0.png)**City**

Base Points:
* Connection to Cities: +5 each
* Connection to Factory: +3 each
* Adjacent Power Plant: +3 each
* Adjacent Park: +5 each


![Factory](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile3.png)**Factory**

Base Points:
* Connection to Cities: +5 each
* Connection to Factory: +3 each
* Adjacent Power Plant: +5 each
* Adjacent Park: 0 each


![Mountain](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile1.png)**Mountain**

No effect on the score


![Forest](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile2.png)**Forest**

No effect on the score

### Playing Cards
These tiles have corresponding cards that are in the deck.

![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile4.png)**Rail (N-S)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile5.png)**Rail (W-E)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile6.png)**Rail (W-S)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile7.png)**Rail (S-E)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile8.png)**Rail (N-W)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile9.png)**Rail (N-E)**

Add +1 to score if within a valid connection.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile10.png)**Rail (Intersection)**

Add +1 to score if within a valid connection. The intersection only works as N-S and W-E (Trains cant turn on this tile).


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile11.png)**Rail Station (N-S)**

Add +5 to score if within a valid connection. Every rail tile worth is doubled on this track.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile12.png)**Rail Station (W-E)**

Add +5 to score if within a valid connection. Every rail tile worth is doubled on this track.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile13.png)**Park**

Increases base points of Cities. If not placed adjacent to a City, a penalty of 5 points will be added.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile14.png)**Power Plant**

Increases base points of Cities/Factories. If not placed adjacent to a City or Factory, a penalty of 5 points will be added.


![Rail](https://github.com/NimbleBeasts/GodotWildJam17/blob/master/wiki/tile15.png)**The Nimble Beast Statue**

"Obey the Nimble Beast" is written in the inscription of this worthy and thoroughly decorative statue. However, it has no deeper meaning or effect on the result.



