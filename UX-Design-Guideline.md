Here's a general guideline for user controls. Generally, User controls should be fully modular. Implementations that rely on other functionality should not depend solely on the key. With that, here's some important guidelines:

## Movement 
The two most popular forms of movement in video games are either D-pad style (WASD, arrow keys) or point-and-click based movement. As of 1/29/2025, Potions has a implemented a point-and-click movement. Point-and-click movement allows for more more flexible and optimal movement, but can be confusing throughout the movement as well it can easily confound with certain features. Here are some guidelines about point-and-click movement:

1. Point-and-click movement should be clear with its pathing. Many point-and-click movement video games such as League of Legends and DOTA2 implement this transparency with markers, where the final destination is temporarily marked with a brightly colored spot to indicate that that's where the player is heading to. It could also be nice to incorporate a way to display the entire path as well, maybe as a thin line from the start to finish.
2. If a point-and-click movement action isn't possible (e.g. a player trying to access a walled-off location) the game should inform the player in some fashion to indicate this.

## Actions 
Since potions have moments where players need to act quickly (e.g. avoiding a slime to pick up a heartbeet) it's important that the actions should be separated from other functionalities, such as movement. As of 1/29/2025, players can only access their actions tabs by clicking, which is confounded with their movement. Here are some guidelines to make gameplay more streamlined and comfortable:

1. Actions should ideally be selected physically with the hand that you are not using to control movement. So in this case, since you're using your mouse to control movement, you should use the left side of your keyboard to control actions. 
2. Action keys should make canonical sense in conjunction, and should be comfortable to access. Something like 1,2,3,4 or QWER to access the 4 tabs would make the most sense. 
3. The most important thing is that action keys should be able to be changed in game. This allows for players to customize their controls to best fit their play style. 

Since the number of actions a player can take can theoretically be infinite, it's a little tricky to implement a key-based action selection even within tabs. My suggestion is to make 1,2,3,4 to access the tabs, and Q,W,E,A,S,D,Z,X,C to access the actions within each tab. This unfortunately restricts the user to only have 9 actions at a time, as well it can be inconsistent with what key accesses a certain action, but it makes the selection intuitive as actions in a tab are displayed in a nx3 grid. 

Because of the theoretical unlimited upper limit of actions a player can take, this supports the idea that D-pad style movement would fit Potions better rather than point-and-click. If D-pad style movement was implemented, a mouse driven action selector would make more sense. 

## Cheat Codes:
The implementation of cheat codes (for debugging or whatever other reason) should...

1. Should be somewhat complex and not easily executed on accident (so maybe a two-key shortcut like shift + /)
2. Shouldn't interfere with any browser or OS shortcuts (so no alt-tab, ctrl + w, etc.)
3. Should be easily changeable. Since the game design is everchanging there could be a new functionality that would make canonical sense to be used keys that may interfere with this shortcut in the future. So being able to change it would help.
4. Should be documented!!!

Hope this helps! Good Luck!