Each NPC of a given species can give you favorability for their species based on your interactions with them.
The amount of favorability given depends on the NPC's personality + attributes, as well as their preferences (they each have one item they like to receive, which you can figure out through chatting with them).

For example, let's say Villager Bob like to eat blueberries. If you gift him a blueberry, he'll give you 2 favorability points. If he's hungry and and you give him a blueberry, he'll give you 3 favorability points. 

Also, each species have their own character traits (* this is not set in stone yet).
* Villagers: generally polite/complimentary; needs lots of resources, so if you give them things they appreciate you
* Blobs: like to be considered scary, so if you insult their appearance it is perceived as a compliment
* Fighters: respect people who take action/are very blunt; like to joke around a lot (wild card on how to interact with them -- can change with personality)

NOTE: For actual implementation, I think this is a challenging problem to hard code. I think this would be suited in engineering which prompts you give the LLM (i.e. respond to this prompt given these traits (for responses) or rank this interaction based on these traits/preferences (to give points)). We could also add a field to NPCs to set their 'favorite item' in terms of gift interactions which could give around 5 points.