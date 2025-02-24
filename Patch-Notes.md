# 02/21/2025
### Merged
* Added three new potion effects: grey, gold, purple #225
* Grafana: cloud #318 
* LLM implementation #166 
* Spawning new items for villager world #383
* Getting world posted #451
* Improving server test coverage & wiki page #373, #382
* World refinement for Water World #355
* Web app for mixing #348

### _Working on for next week_  
* Add more potions and refactor previous potions #225
* Grafana: Expand metrics collecting, bug fixing #318 
* Sound effects (tentative)
* Server things for prod
* Finish item spawning for Valoron #344
* Client tests
* Basic functionality for market stands #216
* Item ownership #258 
* Moving from static in client to work with world id #214
* Adding default effects for potions not in recipe #442
* Adding specialized resources attributes with affiliations #229
* Game freezes on death #485
* World switching via Portals to handle death #489

# 02/14/2025
### Merged   
* Local database table for Grafana dashboard #379
* Mob aggro/ fighting logic #324
* Add new items into global #308 
* Automatic test coverage #357
* Added orange functionality #360
* Terraform dockerization #332
* Hosting the worlds 
* Cauldron refactoring #309
* UI for switching between worlds #256
* Refactor community ownership of items #369
* Moved world assets to separate folders #307

### _Working on for next week_   
* Improving test coverage #372, 373, 374, 375
* Creating prometheus endpoints to obtain data for Grafana visualization and working with cloud hosting #318
* Building the rest of the potions 
* Keeping items and NPCs within bounds #363, #364
* Terraform dockerization continued
* Market stand: Add functionality #378
* Water world: Volcano #354, Appearance #355
* Individual ownership #258
      
# 02/07/2025
### Merged
* Got potions.gg hosted for villager world (deployed!)
* Implemented WASD keys for movement
* Added the template and assets for water world 
* Made the mobs smarter (work as a group vs. individual)
* Health bar not showing up over items #249
* UI cauldron 
* Potion stands and fixing bugs
* Added assets, not interactable

### PRed
* Made it so server data is persistent (stored in s3 bucket) 
* Developers will have to do new setup (path/env variables)
* Look at the bottom of the README!
* shift_s saves the game, otherwise every 10 min
* Unified global JSON file: client + server JSON file is centralized into one file, and then you can split it
* Adding Git testing coverage on CI/CD Pipeline. 
* Made assets for fire world
* Potion effects
* Added player chat UI 

### _Working on for next week_
* Continuing to incorporate test coverage CI/CD to reports #222
* Making sure all 3 worlds are connected.  #283 (maybe)
* Fire world template + implementation #277
* Making objects interactable in water world #282
* Refactoring potion effects. PR #299
* Make world persisting data better for multiple worlds #305
* Grafana dashboard (to visualize the data)
* Market stands #269 
* Refactor UI cauldron so items can show up
* Add/Edit Potions #225
* Add New Items and Potions #306 
* Make it so that owners of market stands can take gold out of market stands #258
* Making items interactable (pick up, build, making potions) #282
* Abstraction of world assets #307
* UI for switching between worlds (2 groups collaborating on this)
 
