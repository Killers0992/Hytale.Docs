# server/core/event/events/ecs/DamageBlockEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/DamageBlockEvent.java`

## Types

### class `DamageBlockEvent`

```java
public class DamageBlockEvent extends CancellableEcsEvent /* */
```

#### Fields

- `BlockType blockType`  
  _final_
- `float currentDamage`  
  _final_
- `float damage`  
  _private_
- `ItemStack itemInHand`  
  _final_
- `Vector3i targetBlock`  
  _private_

#### Methods / Constructors

- **method** `public DamageBlockEvent(@Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull BlockType blockType, float currentDamage, float damage)`
- **method** `BlockType getBlockType()`  
  _public_
- **method** `float getCurrentDamage()`  
  _public_
- **method** `float getDamage()`  
  _public_
- **method** `ItemStack getItemInHand()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `void setDamage(float damage)`  
  _public_
- **method** `void setTargetBlock(@Nonnull Vector3i targetBlock)`  
  _public_

