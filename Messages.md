# Messages

All communication of this app is based on [protobuf](https://developers.google.com/protocol-buffers/) serialization protocol. All messages can be divided in two categories:
* Value Messages - messages that contain some usefull information
* Enum Messages - messages that provide One-Of-Many relationship

Full list of supported messages:
* GenericMessage - top level representation of any message
* ChatMessage - message, that should be displayed in [Chat](https://github.com/JetBrains/p2p-games/wiki/Chat)
* Query - represents a direct query. Used, when some [ResponseGroup] is expected
* ResponseGroup - set of [GenericMessages] - response for [Query]
* User - information about single [User](https://github.com/JetBrains/p2p-games/wiki/Entities#user)
* Group - information about single [Group](https://github.com/JetBrains/p2p-games/wiki/Entities#group)
* GameMessage - represents information that games want to send each other. All game messages are divided into subgroups:
    - GameInitMessage - initate the game
    - GameStateMessage - all information, that can be used for state transition
    - GameEndMessage - claim, that the game has ended

# Dispatcher
P2PGames uses NIO, so all messages except direct requests are processed asynchronously. That is achieved via Dispatcher/Sevices. Basically - sort of message broker, that is adapted for this project. Any part of application can register a service(listener) for different top level message. Each service is a dispatcher itself (that means, that nested routing is supported)
