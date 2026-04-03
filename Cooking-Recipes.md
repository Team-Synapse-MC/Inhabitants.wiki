**Cooking Recipes** are custom **JSON** files that tell Bogres how to interact with Cauldrons to create new food or items.

## JSON Format
All cooking recipes must be placed in `data/inhabitants/bogre_recipes/`.

Here is the basic structure you need to follow:
```json
{
  "type": "cooking",
  "ingredients": [
    "minecraft:apple",
    "minecraft:sugar",
    "minecraft:egg",
    "minecraft:wheat"
  ],
  "container": "minecraft:bowl",
  "result": "minecraft:apple_pie",
  "time_ticks": 40
}
```
## Breakdown of Fields
- **type**: This must always be `"cooking"` so the game knows it belongs to the cauldron system.
- **ingredients**: A list of **1 to 4 items**. You can use specific item **ID**s (like `minecraft:apple`) or tags (like `#inhabitants:cauldron_fish`).