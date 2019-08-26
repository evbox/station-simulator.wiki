
![Architecture diagram of station simulator](https://github.com/evbox/station-simulator/blob/master/diagram.svg "Architecture diagram of station simulator")

Each station is run by one separate thread, with its own state, call registry and WebSocket connection.

In order to prevent concurrent changes of state any interaction with station is based on message queueing.

In the same manner, station is using message queue to send messages to WebSocketClient, although WebSocketClient can also be accessed by other threads from underlying WebSocket library.
