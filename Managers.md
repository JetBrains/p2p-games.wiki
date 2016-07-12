# Managers
Managers - entities used for forwarding some sort of information to their subsystems. Usually only one instance per application is required

##ConnectionManager

Entity used for managing inbound/outbound channels and serialization of mу. 

Two types of communication are currently supported:
*Broadcasting - send a message to all userd of a [Group](https://github.com/JetBrains/p2p-games/wiki/Entities#group)
*Direct request - send a request to given user waiting for his response

For outgoing messages - takes [GenericMessage] serializes it as protobuf and sends over netwok

For incoming messages - deserializes protobuf into [GenericMessage]

## ChatManager

Entity used for managing chat messages and it's GUIs

