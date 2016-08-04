# Preferans
Preference - is popular (at least in Russia) card game for three players(four-player variation is not supported yet). 

Game is played with 32-card deck.

Game consists of multiple rounds. At the beginning of each round deck is shuffled and each player is given 10 cards. Then bidding process starts: player bid on the highest contract they think they can play, and other players can whist(check). 

Full set of rules for that game can be found [here](https://en.wikipedia.org/wiki/Preferans)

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
Use SPACE to toggle zoom

TAB - to show scoreboard

## How it works
Each round starts with generating a [new deck](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#random-deck-game) and [shuffling](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#deck-shuffle-game) it

Each player is dealt 10 cards (player 1 gets cards 1-4-7...(etc) cards from shuffle deck). Last two cards - called Talon

Players exchange keys for all cards, that they don't  hold right now. After that step all players know all cards in their hands and have no idea, what hands of other players contain.

Next steps - pretty much following the [rules](https://en.wikipedia.org/wiki/Preferans)