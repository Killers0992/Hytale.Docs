# builtin/adventure/farming/interactions/FertilizeSoilInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/FertilizeSoilInteraction.java`

## Types

### class `FertilizeSoilInteraction`

```java
public class FertilizeSoilInteraction extends SimpleBlockInteraction
```

#### Fields

- `Ref<ChunkStore> blockRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<FertilizeSoilInteraction> CODEC`  
  _final_
- `FarmingBlock farmingState`
- `String[] refreshModifiers`  
  _protected_
- `TilledSoilBlock soil`
- `Ref<ChunkStore> soilRef`
- `WorldChunk worldChunk`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ensureBlockEntity(worldChunk, targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getStore()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `if(blockRef == null)`
- **ctor** `if(blockRef == null)`
- **ctor** `if(farmingState == null)`
- **ctor** `if(soilRef == null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `setFertilized(true)`
- **ctor** `setFertilized(true)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

