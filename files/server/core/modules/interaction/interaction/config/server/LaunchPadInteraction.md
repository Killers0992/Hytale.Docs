# server/core/modules/interaction/interaction/config/server/LaunchPadInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/LaunchPadInteraction.java`

## Types

### class `LaunchPadInteraction`

```java
public class LaunchPadInteraction extends SimpleBlockInteraction
```

#### Fields

- `BlockPosition baseTargetBlock`
- `Ref<ChunkStore> blockEntityRef`
- `WorldChunk chunk`
- `BuilderCodec<LaunchPadInteraction> CODEC`  
  _final_
- `LaunchPad launchPadState`
- `Vector3d particlePos`
- `Player playerComponent`
- `EntityStore> playerSpatialResource`
- `Ref<EntityStore> ref`
- `ObjectList<Ref<EntityStore>> results`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `add(0.5D, 0.5D, 0.5D)`
- **ctor** `build()`
- **ctor** `getBlockComponentEntity(baseTargetBlock.x, baseTargetBlock.y, baseTargetBlock.z)`
- **ctor** `getEntity()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

