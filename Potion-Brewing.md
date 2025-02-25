The current state of potion brewing

## Catalysts and Their Associated Colors

| Catalyst        | Color Code |
|-----------------|------------|
| Heartbeet       | #FF0000    |
| Slimeblob       | #0000FF    |
| Blueberry*      | #0000FF    |
| Bones           | #00FF00    |
| Lightning Bloom | #AA00FF    |
| Tar             | #1B1212    |
| Sun Drop        | #FF8800    |
| Sands of Time   | #808080    |
| Sunflower       | #FF8800    |
| Gun Powder      | #555555    |
| Starfish        | #10BFBF    |
| Fireball        | #FF7509    |
| Pearl           | #FFFFFF    |


## Potion Recipes and Colors
Each recipe can contain a maximum of three ingredients (Potions or Catalysts) in the cauldron at once, and the order in which the third ingredient is added always matters.

### 3 tiers of potions:

Beginner: *require one ingredient*   

| Potion | Recipe | Color Code |
|---|---|---|
| [Red](https://github.com/sloalchemist/potions/wiki/Red-Potion) | Heartbeet | #FF0000 |
| [Blue](https://github.com/sloalchemist/potions/wiki/Blue-Potion) | Slimeblob | #0000FF |
| [Green](https://github.com/sloalchemist/potions/wiki/Green-Potion) | Bones | #00FF00 |  

Intermediate: *require three ingredients (2 basic potions + a catalyst)*   

| Potion | Recipe | Color Code |
|---|---|---|
| [Orange](https://github.com/sloalchemist/potions/wiki/Orange-Potion) | Red + Green + Sunflower | #E79600 |
| [Purple](https://github.com/sloalchemist/potions/wiki/Purple-Potion) | Red + Blue + Lightning Bloom | #AB00E7 |
| [Black](https://github.com/sloalchemist/potions/wiki/Black-Potion) | Green + Blue + Tar | #166060 |

Advanced: *requires three ingredients (2 intermediate potions + a catalyst)*   

| Potion | Recipe | Color Code |
|---|---|---|
| [Gold](https://github.com/sloalchemist/potions/wiki/Gold-Potion) | Orange + Purple + Sun Drop | #EF7D55 |
| [Grey](https://github.com/sloalchemist/potions/wiki/Grey-Potion) | Orange + Black + Sands of Time | #8B7F6E |
| [Bomb!](https://github.com/sloalchemist/potions/wiki/Bomb%21) | Black + Purple + Gun Powder | #614F79 |

Unknown Potions: *A potion for which there is no existing recipe* (Implemented with Issue #442)

* Similar Potions:
    * If a potion is similar to an existing recipe, it will produce a similar effect with weakened results.

* Random Potions:
    * If a potion is far from any existing recipe, it will give a random effect from the following table:

        | Effect       | Description                                                 |
        |--------------|-------------------------------------------------------------|
        | **heavy** | Temporarily receives a speed debuff.              |
        | **harming** | Takes 20 damage or has health reduced to 1, whatever doesn't kill them. |
        | **armor rot**| Temporarily reduces player defense value.          |
        | **dull blade**| Temporarily reduces player attack value.           |
        | **life drain**| Receive a slight reduction to their max health.      |
        | **buff** | Receive a slight temporary buff to all stats.      |
        | **stun** | Significant slow effect for a short period.          |
        | **loose pocket**| Loses 5 gold.                                       |

* Toxic Potions:
    * If a potion is not a recipe and contains too much tar it will kill you.

## To Test Color Mixes

If you would like to test how the cauldron mixes colors and potentially create new potion recipes, visit the [Potion Brewing Color Mixer](https://potion-color-mixer.onrender.com/)!

To test a recipe that requires three ingredients, mix the first two ingredients together, then add the resulting mixture as the new first ingredient, followed by the catalyst.
