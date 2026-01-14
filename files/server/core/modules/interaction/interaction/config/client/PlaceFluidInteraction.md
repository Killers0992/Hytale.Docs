# server/core/modules/interaction/interaction/config/client/PlaceFluidInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/PlaceFluidInteraction.java`

## Types

### class `PlaceFluidInteraction`

```java
public class PlaceFluidInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `BlockChunk blockChunkComponent`
- `Ref<ChunkStore> chunkColumn`
- `BuilderCodec<PlaceFluidInteraction> CODEC`  
  _final_
- `BlockFace face`
- `Fluid fluid`
- `int fluidIndex`
- `String fluidKey`  
  _protected_
- `FluidSection fluidSectionComponent`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Ref<EntityStore> ref`
- `boolean removeItemInHand`  
  _protected_
- `Ref<ChunkStore> section`
- `Store<ChunkStore> store`
- `Vector3i target`
- `BlockType targetBlockType`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `getAsset(fluidIndex)`
- **ctor** `getBlockType(target)`
- **ctor** `getEntity()`
- **ctor** `getFluidIdOrUnknown(this.fluidKey, "Unknown fluid: %s", new Object[] { this.fluidKey })`
- **method** `String getFluidKey()`  
  _public_
- **ctor** `getStore()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `setHeldItem(null)`
- **ctor** `setTicking(target.x, target.y, target.z, true)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

