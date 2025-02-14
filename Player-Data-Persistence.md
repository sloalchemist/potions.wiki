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

![PlayerJoinDataFlowDiagram drawio](https://github.com/user-attachments/assets/9ddc00b2-a07f-405b-b26b-a79e099f58ce)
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

## Relation to World Expansion

It seems that this set up will properly configure the proper server to set up communication with the client if 
1. all server's subscribe to the topic `join` in the `userMembershipChannel`, and
2. the user's `current_world_id` is set to the world they are meaning to join in Supabase.

# Player Data Persistence on Player Leave

TODO if page is helpful.