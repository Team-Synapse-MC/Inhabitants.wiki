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
- **container**: This is the item required in the **5th slot** (the container slot) to "scoop" the result out. Usually a `minecraft:bowl`.
- **result**: The item ID of what the Bogre will produce once the timer finishes.
- **time_ticks**: How long does Bogre need to stir the pot (20 ticks = 1 second).
> The order of ingredients does not matter & number of ingredients should be between 1-4.

## Animation & Timing
When a **Bogre** starts cooking, it goes through three distinct animation phases.
Understanding these helps you balance how long a recipe "feels" to the player:

1. **Start Animation (37 ticks)**: **Bogre** takes out his spoon and places it in the cauldron.
2. **Cooking Loop (JSON `time_ticks`)**: This is the main phase where **Bogre** stirs the spoon in the cauldron. You control this duration in your **JSON** file.
3. **End Animation (20 ticks)**: **Bogre** finishes cooking and takes out the `result` item from the cauldron.

**Total interaction time** = `37 (Start Animation)` + `Your JSON Time` + `20 (End Animation)`.
> Example: If you set `time_ticks` to 100, the **Bogre** will be busy for a total of 157 ticks (almost 7.8 seconds).

## Technical Notes
- **Tag Support**: You can group multiple items together using tags in your `data/inhabitants/tags/items/` folder.
- **Container Replacement**: The container item is consumed and replaced by the result item once the process is complete.

> Make sure your item **ID**s are spelled correctly.