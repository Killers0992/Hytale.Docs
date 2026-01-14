# builtin/adventure/farming/interactions/UseWateringCanInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/UseWateringCanInteraction.java`

## Types

### class `UseWateringCanInteraction`

```java
public class UseWateringCanInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `Ref<ChunkStore> blockRef`
- `Store<ChunkStore> chunkStore`
- `BuilderCodec<UseWateringCanInteraction> CODEC`  
  _final_
- `long duration`  
  _protected_
- `FarmingBlock farmingState`
- `Instant instant`
- `String[] refreshModifiers`  
  _protected_
- `TilledSoilBlock soil`
- `Ref<ChunkStore> soilRef`
- `Instant wateredUntil`
- `WorldChunk worldChunk`
- `WorldTimeResource worldTimeResource`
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
- **ctor** `if(soil != null)`
- **ctor** `if(farmingState == null)`
- **ctor** `if(soilRef == null)`
- **ctor** `if(soil == null)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `plus(this.duration, ChronoUnit.SECONDS)`
- **ctor** `plus(this.duration, ChronoUnit.SECONDS)`
- **ctor** `setWateredUntil(instant)`
- **ctor** `setWateredUntil(wateredUntil)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

