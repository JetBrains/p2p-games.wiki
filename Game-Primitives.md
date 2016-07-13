## Game Primitives
Game primitives - are games, that don't require user interaction. Mostly used for common computations between players

**List of supported Game Primitives**:
* Moo Game
* Random Number Game
* Random Deck Game
* Deck Shuffle Game

## Moo Game
This is almost a joke. Game proceeds as follows:

1. All players perform handshake (send empty message)
2. All players say "Moo"
3. All players verify, that they receive "Moo" from all other players
4. All players end the game

## Random Number Game
Random Number Game(RNG) - is one of the most used game primitives. It's purpose is to decide a fair common random number modulo N between players. Game has following states

1. All players perform handshake (send empty message)
2. All players pick their private random number
3. All players broadcast hash of their (Salted) number
4. All players broadcast their number as well as the salt they used in step 3
5. Common random number - sum of random numbers of all players modulo N

## Random Deck Game
Random Deck Game - widely used in various card games. Deck is represented by points on [secp256k1](https://en.bitcoin.it/wiki/Secp256k1) elliptic curve. To Build a deck of **n** cards players follo algorithm for [Mental Poker Deck Generation](https://github.com/JetBrains/p2p-games/wiki/References)

## Deck Shuffle Game
Deck Shuffle Game - name is self explanatory. 

1. Players perform handshake (send hash of deck, to verify, that everyone are shuffling the same deck)
2. Follow Algorithm for [Mental Poker Deck Shuffling](https://github.com/JetBrains/p2p-games/wiki/References)
