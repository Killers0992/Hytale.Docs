# builtin/adventure/farming/interactions/HarvestCropInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/farming/interactions/HarvestCropInteraction.java`

## Types

### class `HarvestCropInteraction`

```java
public class HarvestCropInteraction extends SimpleBlockInteraction
```

#### Fields

- `BlockChunk blockChunkComponent`
- `BlockType blockType`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<HarvestCropInteraction> CODEC`  
  _final_
- `Ref<EntityStore> ref`
- `int rotationIndex`
- `BlockSection section`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getBlockType(targetBlock)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getEntity()`
- **ctor** `getRotationIndex(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getSectionAtBlockY(targetBlock.y)`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

