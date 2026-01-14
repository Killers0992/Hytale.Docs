# server/core/event/events/ecs/PlaceBlockEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/event/events/ecs/PlaceBlockEvent.java`

## Types

### class `PlaceBlockEvent`

```java
public class PlaceBlockEvent extends CancellableEcsEvent /* */
```

#### Fields

- `ItemStack itemInHand`  
  _final_
- `RotationTuple rotation`  
  _private_
- `Vector3i targetBlock`  
  _private_

#### Methods / Constructors

- **method** `ItemStack getItemInHand()`  
  _public_
- **method** `RotationTuple getRotation()`  
  _public_
- **method** `Vector3i getTargetBlock()`  
  _public_
- **method** `public PlaceBlockEvent(@Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull RotationTuple rotation)`
- **ctor** `requireNonNull(targetBlock, "Block can't be null")`
- **method** `void setRotation(@Nonnull RotationTuple rotation)`  
  _public_
- **method** `void setTargetBlock(@Nonnull Vector3i targetBlock)`  
  _public_

