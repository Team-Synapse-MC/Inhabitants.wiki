**Transformation Recipes** are custom **JSON** files that tell Bogres how to use their **Hammer** to convert an item on the ground into another item.

## JSON Format
All transformation recipes must be placed in `data/inhabitants/bogre_recipes/`.

Here is the basic structure you need to follow:
```json
{
  "type": "transformation",
  "ingredient": "minecraft:music_disc_11",
  "result": "inhabitants:music_disc_bogre",
  "hammer_hits": 7,
  "hammer_sound": "inhabitants:entity.bogre.hammer_knock"
}
```

## Breakdown of Fields
- **type**: This must always be `"transformation"` so the game knows it belongs to the item conversion system.
- **ingredient**: The item **ID** of the item that must be dropped on the ground for **Bogre** to start Transformation the item.
- **result**: The item **ID** of what **Bogre** will produce once the transformation is complete.
- **hammer_hits**: How many times **Bogre** needs to strike the item with his **Hammer**.
- **hammer_sound**: (Optional) A custom sound **ID** that plays every time **Bogre** hits the item with his **Hammer**.

---

## Animation & Timing
When a **Bogre** starts a transformation, he stands over the item, sets it down, takes out his **Hammer**, and strikes it repeatedly. Understanding these phases helps you balance the "feel" of the conversion:

1. **Start Animation (15 ticks)**: **Bogre** takes out his **Hammer** and gets into position over the item.
2. **Transformation Loop (10 ticks per hit)**: This is the main phase where **Bogre** strikes the item on the ground with his **Hammer**. The total time depends on your `"hammer_hits"` value.

**Total interaction time** = `15 (Start Animation)` + (`Your hammer_hits` * `10`).
* **Example**: If you set `hammer_hits` to 7, **Bogre** will be busy for a total of 85 ticks (almost 4.2 seconds).

---
> Make sure your item **ID**s are correct, or **Bogre** will ignore the items you drop!
