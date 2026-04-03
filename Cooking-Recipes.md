**Cooking Recipes** are custom **JSON** files that tell Bogres how to interact with Cauldrons to create new food or items.

## JSON Format
All cooking recipes must be placed in `data/inhabitants/bogre_recipes/`.

Here is the basic structure you need to follo:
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
  "time_ticks": 100
}
```
```