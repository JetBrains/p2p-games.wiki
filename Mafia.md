# Mafia 

Mafia - popular [card game](https://en.wikipedia.org/wiki/Mafia_(party_game)), that involves verbal communication. 

First of all [Game initialization] is performed

Game consists of several rounds. One round can be divided in following phases:

1. [Day Phase]
    1. [Communication Phase]
    2. [Open voting for person to kill]
2. [Night Phase]
    1. [Doctor(I)]
    2. [Detective]
        1. [Target Choice]
        2. [Role revealing]
    3. [Mafia]
        1. [Communication]
        2. [Voting]
3. [Round results]

## Game Initialization
At this stage roles should be distributed among players and some secrets are shared
### RSA handshakes
Each player creates his own RSA key pair and broadcasts his public key.
After this step all players have their own RSA engine. 
