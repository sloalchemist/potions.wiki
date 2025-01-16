We will have documentation for each package here:
## [[Client|Client]]  
The client is the static HTML/JS presentation layer for the game. It communicates with the auth-server to retrieve credentials and opens a WebSocket to Ably for communicating with a game server.

## [[Auth-server|Auth-server]]  
The auth-server is a web server that the client interacts with to retrieve credentials for a game world.

## [[Common|Common]]  

The common package contains shared interfaces between the client and the server. It includes pathfinding and movement interpolation logic, enabling the client to preemptively handle movement for smooth gameplay without waiting for the server.

## [[Server|Server]]  
The server runs the game world as a background worker. It ticks every half-second, managing all interactions in the game world. It uses the common library to send messages to the client and the Converse library to handle conversations. This is the main place where you should focus your attention for understanding how the game world works.

## [[Converse|Converse]]  
Converse manages conversations, which can be envisioned as navigating a knowledge graph between players.

## [[World-generator|World-generator]]
The world-generator creates random terrain to populate worlds for the server. You will not need to worry about this package initially.