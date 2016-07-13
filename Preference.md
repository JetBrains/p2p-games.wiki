# Preference
Preference - is popular (at least in Russia) card game for three players(4-player variation is not supported yet). 

TODO - brief descripltion

Full set of rules for that game can be found [here](https://en.wikipedia.org/wiki/Preferans)

## GUI
Graphics is implemented with [libgdx](https://libgdx.badlogicgames.com/)
Game has two modes - 2D and 3D.  

## Controls


To toggle between 2D/3D - use button 'C'

In 3D mode use WASD to move around

To select a card - click on it. To play it - click on selected cards
## How it works
Each round starts with generating a [new deck](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#random-deck-game) and [shuffling](https://github.com/JetBrains/p2p-games/wiki/Game-Primitives#deck-shuffle-game) it

Each player is dealt 10 cards (player 1 gets cards 1-4-7 etc. no need to pick random card, because deck is already shuffled). Last two cards - called Talon

Players exchange keys for all cards, that they don't  hold right now. After that step all players know all cards in their hands and have no idea, what hands of other players contain.

Next steps - pretty much following the [rules](https://en.wikipedia.org/wiki/Preferans)