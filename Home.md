# Potions the Game

# [[How to use the Wiki|Using Wiki]]

## Introduction

**Potions the Game** is:
- Web-based
- Real-time 
- Multiplayer

## Technologies

**Potions the Game** uses:
- **Ably** for real-time communication between client and server.
- **Phaser** for client-side web sprite rendering.
- **Supabase** for centralized management of state in Postgres. Active game state does not interact with Supabase at all; it is only used for entry/transition between worlds.
- **SQLite** for managing all in-world state.
- **TypeScript** as the ubiquitous language across all packages.

## Packages

### Client
The client is the static HTML/JS presentation layer for the game. It communicates with the auth-server to retrieve credentials and opens a WebSocket to Ably for communicating with a game server.

### Auth-server
The auth-server is a web server that the client interacts with to retrieve credentials for a game world.

### Common
The common package contains shared interfaces between the client and the server. It includes pathfinding and movement interpolation logic, enabling the client to preemptively handle movement for smooth gameplay without waiting for the server.

### Server
The server runs the game world as a background worker. It ticks every half-second, managing all interactions in the game world. It uses the common library to send messages to the client and the Converse library to handle conversations. This is the main place where you should focus your attention for understanding how the game world works.

### Converse
Converse manages conversations, which can be envisioned as navigating a knowledge graph between players.

### World-generator
The world-generator creates random terrain to populate worlds for the server. You will not need to worry about this package initially.