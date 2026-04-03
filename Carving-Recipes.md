**Carving Recipes** are custom **JSON** files that tell Bogres how to use their **Hammer** to reshape blocks in the world into new items.

## JSON Format
All carving recipes must be placed in `data/inhabitants/bogre_recipes/`.

Here is the basic structure you need to follow:
```json
{
  "type": "carving",
  "block": "minecraft:bone_block",
  "required_blocks": 3,
  "result": "inhabitants:giant_bone",
  "hammer_hits": 7,
  "hammer_sound": "minecraft:block.bone_block.break"
}
```

## Breakdown of Fields
- **type**: This must always be `"carving"` so the game knows it belongs to the carving system.
- **block**: The specific block ID that **Bogre** will look for to start carving.
- **required_blocks**: How many of these blocks must be together in a group for **Bogre** to start working.
- **result**: The item ID of what **Bogre** will produce once the block is fully carved.
- **hammer_hits**: How many times **Bogre** needs to strike the block with his **Hammer**.
- **hammer_sound**: (Optional) A custom sound ID that plays every time **Bogre** hits the block with his **Hammer**.

---

## Animation & Timing
When a **Bogre** starts carving, it uses its **Hammer** to strike the blocks. Here is how the timing works:

1. **Start Animation (15 ticks)**: **Bogre** sets down, takes out his **Hammer** and gets into position to strike the blocks.
2. **Carving Phase (10 ticks per hit)**: This is when **Bogre** strikes the blocks. The total time depends on your `"hammer_hits"` value.

**Total interaction time** = `15 (Start Animation)` + (`Your hammer_hits` * `10` Ticks).

* **Example**: If you set `hammer_hits` to 7, **Bogre** will be busy for a total of 85 ticks (almost 4.2 seconds).*

---
> Make sure your block **ID**s are correct, or **Bogre** will never find anything to carve!