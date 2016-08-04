# Cheat
Cheat is well known card game with extremely simple [gameplay](https://en.wikipedia.org/wiki/Cheat_(game)#Gameplay)

Game is played with either 36-card or 52-card deck. Players are offered to chose deck size at the beginning of the game

Game consists of a single round. At the beginning deck is shuffled and dealt evenly among players. 
This game involves players passing cards to each-other directly (without other's knowing contents). To achieve taht goal RSA-encryltion is used somtimes
## GUI
Graphics is implemented with [libgdx](https://libgdx.badlogicgames.com/)

Game has two modes - 2D and 3D.  

## Controls


To toggle between 2D/3D - use button 'C'

In 3D mode:
WASD to move around. 
Q - strafe up
E - strafe down

To select a card - click on it. To play it - click on selected cards

Use middle mouse button to zoom location poited by mouse position

SPACE - toggle zoom
TAB - to show scoreboard

## How it works
At first players exchange their public RSA keys
After that players openly vote on desizered deck size
Then a [new deck](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#random-deck-game) and [shuffled](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#deck-shuffle-game) 
When deck is generated, game process starts:
* User chooses his action: To ADD cards, to BELIEVE previous user bet or to claim CHEAT. 
* If user adds cards - he takes this card ID, his [key](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#deck-shuffle-game) for this card and some salt. And send's it to everyone else (see [commitment scheme](https://en.wikipedia.org/wiki/Commitment_scheme))
* If user chooses BELIEVE or CHEAT - he picks a card form cards added by previous user. 
* previous user reveals this card, it's key and salt to everyone
* all cards on the table are passes to receiving player. To do that privately: if we want to pass encrypt card, key, salt with RSA key of receiving player. 
* Repeat untill someone is out of cards after CHEAT or BELIEVE

Note, that during game noone knows who holds which cards: at the beginning of the game privacy is protected by shuffled deck keys. After that keys will be revealed, but due to RSA encryption it is impossible to find holders of all cards

In the end of game - everyone reveal their private RSA keys and reproduce gameflow based on logs (but now all plays are known). 
