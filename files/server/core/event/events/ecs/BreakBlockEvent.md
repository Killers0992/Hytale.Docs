# server/core/event/events/ecs/BreakBlockEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/BreakBlockEvent.java`

## Types

### class `BreakBlockEvent`

```java
public class BreakBlockEvent extends CancellableEcsEvent /* */
```

#### Fields

- `BlockType blockType`  
  _final_
- `ItemStack itemInHand`  
  _final_
- `Vector3i targetBlock`  
  _private_

#### Methods / Constructors

- **method** `public BreakBlockEvent(@Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType)`
- **method** `BlockType getBlockType()`  
  _public_
- **method** `ItemStack getItemInHand()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `void setTargetBlock(@Nonnull Vector3i targetBlock)`  
  _public_

