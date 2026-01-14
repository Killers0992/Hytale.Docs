# server/core/modules/interaction/interaction/config/server/DestroyConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/DestroyConditionInteraction.java`

## Types

### class `DestroyConditionInteraction`

```java
public class DestroyConditionInteraction extends SimpleBlockInteraction
```

#### Fields

- `BuilderCodec<DestroyConditionInteraction> CODEC`  
  _final_
- `Ref<EntityStore> ref`
- `BlockState state`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getEntity()`
- **ctor** `getState(pos.x, pos.y, pos.z)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i pos, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

