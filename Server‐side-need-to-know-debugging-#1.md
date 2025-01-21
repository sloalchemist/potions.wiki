Outline: File Name

Intended Behavior:
Extra code that is a bug:
Any code that doesn’t align with intentions 


**/community**

Intended Behavior: Communities and House classes define methods for creating communities, establishing alliances, and constructing houses within villages. Not implemented in the current state of the game.


**/date**

FantasyDate.ts
Intended Behavior: Calculates the current “FantasyDate based on the global "tick" stored in a database

**/generate**

Intended Behavior: Responsible for initializing and configuring the backend systems, including database schemas and game entities.

**/items**
**/on_ticks**

Intended Behavior: Encapsulates logic for actions or behaviors that occur on ticks. Allows for registration, initialization, and retrieval of specific tick behaviors such as spawning an item of mob.

**/uses**

Intended Behavior: Encapsulates logic for how items can be interacted with, ensuring all interactions follow a consistent structure defined by the Use interface.
Improvements: better abstraction of “use” logic for specific items so that logic can be reused for future functionalities. 

**Brewable.ts**

Intended Behavior: If an item has the attribute ‘brew_color’, it should be brewable. If the brew function is called, the item should be destroyed and a potion should be created with the associated brew_color. The potion should be carried by a mob.
No bugs or code found that does not align with intentions.

**Carryable.ts**

Intended Behavior: If an item has the Carryable type, change it to the Carryable class. Mobs should only be able to carry one item at a time, must be allied, and the event must be published with pubSub. The item can be dropped.
Potential bug: This function makes sure that there are no orphaned items in the world. This is a bug because an extra item in the world that is not picked up does not affect the intended behavior.

**Container.ts**

Intended Behavior: If an item has the ‘items’ attribute, return it as a Container type. A mob can add or remove an item from the container.


**/ItemGenerator.ts**

Intended Behavior: Put an item into the world.
No bugs or misaligned code found. 

**/PotionEffects.ts**

Intended Behavior: If a mob drinks a potion, apply an effect based on the color. The speed of a mob should also change.
Code not aligning with intentions: There is currently only the red potion that applies effects, there is no drink effect for other colored potions.

**/Purchasable.ts**

Intended Behavior: If an item has gold, price, items and templateType attribute, make it a Purchasable type. An item can be purchased if the mob has enough money and gold should be exchanged. 
Code not aligning with intended behavior: The potion-stand from createStandFromItem is the only item that has the function to exchange gold for an item. I think another file could be created called ‘transaction’ or something when buying an item.
Smashable.ts
If an item has health, it should be smashable. If the item’s health is <= 0, it should be destroyed.
Not a bug, but I think the code could be improved for future features. For example, the only item that can drop things after being destroyed is a potion stand. However, it is possible that in the future new items can be made that can also drop things.

**/mobs**
**/mob.ts**

Intended Behavior:  encapsulated logic of the mob’s character and its possible interactions/movements with objects and other players.

**/MobFactory.ts**

Intended Behavior: the mob factory class generates the mob based on several attributes of the mob based on the mob class, then pushes these attributes into `mobs` and `personalities` database tables linked with mob_id as a foreign key.

**/traits/needs.ts**

Intended Behavior: Passively update (reduce) the values of needs like satiation, max_energy, energy, and social. The current state of the program accounts only for losing the need but does not restore it. 
It is not a bug, but the class's behavior could be improved if the Needs class also encapsulates restoring need functionality.

**/services**

**/clientCommunication**

Intended Behavior: Provides methods for broadcasting updates, managing player presence, handling in-game messaging, and updating entity states. Enables event-driven communication ensuring that player actions and world updates are shared across connected clients.

**/gameWorld**

Intended Behavior: Manages the server-side representation of the game environment, including terrain, entities, and real-time simulation. Provides methods for pathfinding, spawning, walkability checks, portal management, and date tracking. Handles elements like mobs and items by running their "ticks" to simulate behaviors and interactions over time.


**Database:**

Manages the SQLite database for the application


**Setup:**

Initialization functions that set up database operations and client-server communication.



**/util**

utility functions and supportive logic designed to facilitate common operations and calculations across the application.


**/Server.ts**

Intended Behavior: 
Code not aligning with intended behavior: 
