# TLDR

What is Believed to be Set up Already:
* `health` and `gold` data can be retrieved from database to change a player's stats on join
* `health`, `gold`, and `current_world_id` can be updated in the database when the player leaves the server (diconnect, death, etc.)
* The Ably channels will be set up properly when switching worlds based on the user's `current_world_id`

Still To Do: 
* Add additional player info to the data pipeline.
* Set up routing data for the different worlds in the database.

# Changes to Supabase

The `characters` table in Supabase originally held 2 main components of a player's information that was used within the potions game:
1. Their `character_id`, used to uniquely identify their mob, and
2. Their `current_world_id` used to set up an Ably channel for communication between the player and the game server.

The `characters` table was expanded to include the following game-related stats for perstistence:
1.  `health`*,
2.  `pname`,
3.  `gold`*, and
4.   `appearance`.

\* Of the new fields, currently, only health and gold are being persisted.

This is so that player info can be saved to a central location and be used to make data consistent when switching between worlds and eventually between user sessions. 

# Player Data Persistence on Player Join

The following diagram describes the flow of information that allows the player character to have its `health` and `gold` attributes set by the information in Supabase.

![PlayerJoinDataFlowDiagram drawio](https://github.com/user-attachments/assets/0004e245-ca39-4713-8a43-89a503294c5b)
Link to Edit the Diagram: [Player Join Data Flow Diagram](https://drive.google.com/file/d/1hbAVEQ-t0q7tLaTQjl7oo7hWPQ0QPxUH/view?usp=sharing)

An important implementation detail is that if the user is not already in the database, a row will be created for them with `null` `health` and `gold` columns. This is accounted for in the MobFactory class, where the player's mob will be created with default values if `health` and `gold` are undefined from the database.

## Where to find related code:
* Steps 2 & 3 -  
file: `packages/auth-server/src/authController.ts`  
function: `auth-controller` (calls the `load_world` function in Supabase, and publishes data to servers)  
* Step 4 -  
file: `packages/server/src/services/clientCommunication/ablyService.ts`  
functions: `handleUserJoin` (handling message from auth-server), `setupChannels` (subscribing to player-specific join event)  
* Step 5 -   
file: `packages/client/src/services/playerToServer.ts`  
function: `startWorld`
* Step 6 - 
file: `packages/server/src/services/clientCommunication/ablyService.ts`  
function: `setupChannels` (declares call-back for user join event)  
file: `packages/server/src/mobs/mobFactory.ts`
function:  `makeMob` (contains logic for missing player data in DB)

# Player Data Persistence on Player Leave

The following diagram describes the flow of information that allows the player character to have its `health`, `gold`, and `current_world_id` columns updated in Supabase when the client disconnects from a game server (dies, leaves to switch worlds, or refreshes browser).

 
![PlayerLeaveDataFlowDiagram drawio](https://github.com/user-attachments/assets/5dbd6c62-626b-4f8c-b560-3355a9b3c214)
Link to Edit Diagram: [Player Leave Data Flow Diagram](https://drive.google.com/file/d/1cRDoroqMXH22p1_Lf843_L5JwUh2ChSc/view?usp=sharing)

There are a few important implementation details regarding target_world_id:
* The target_world_id being sent from the client is meant to correspond to the text `world_id` column of the `worlds` table 
* The target_world_id may also be the variable MAINTAIN_WORLD_OPTION to indicate that the player is not transferring to another world
* Since the 'leave' message is not explicitly sent by us when a user unexpectedly disconnects (refreshes page), the target_world_id in that case is `undefined` which is also taken to indicate that the user is staying in the same world.
* When the requests gets to the auth-server, the `worlds` table is queried to get the integer `id` of the corresponding world and that integer id is used to update the player's row in the `characters` table.

## Where to find related code:
* Step 1 -  
file: `packages/client/src/services/playerToServer.ts`  
function: `leaveWorld` (publishes leave message with the target world id) 
* Steps 2 & 3 -  
  file: `packages/server/src/services/clientCommunication/ablyService.ts`  
  functions:  
      `setupPresenceSubscriptions` (receives leave message)  
      `sendPersistenceRequest` (collects necessary player information)  
      `sendPlayerData` (sends request to auth server to update database)
* Step 4 -  
file: `packages/auth-server/src/characterData.ts`  
function: `characterData` (Supabase query and update)
 
# Relation to World Expansion

It seems that this set up will properly configure the proper server to set up communication with the client if all server's subscribe to the topic `join` in the `userMembershipChannel` and if it is guaranteed that the write to update a player's `current_world_id` happens before the read for them to join again. 

This persistence data flow does not currently reroute the world assets used by the client when switching between worlds. This requires the routes to world-specific assets to be stored in Supabase and used dynamically.