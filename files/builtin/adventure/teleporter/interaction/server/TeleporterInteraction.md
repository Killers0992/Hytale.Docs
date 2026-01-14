# builtin/adventure/teleporter/interaction/server/TeleporterInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/teleporter/interaction/server/TeleporterInteraction.java`

## Types

### class `TeleporterInteraction`

```java
public class TeleporterInteraction extends SimpleBlockInteraction /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `BlockComponentChunk blockComponentChunk`
- `int blockIndex`
- `Ref<ChunkStore> blockRef`
- `BlockModule.BlockStateInfo blockStateInfoComponent`
- `BlockType blockType`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `BuilderCodec<TeleporterInteraction> CODEC`  
  _final_
- `String currentState`
- `String particle`  
  _private_
- `Vector3d particlePosition`
- `Player playerComponent`
- `EntityStore> playerSpatialResource`
- `Ref<EntityStore> ref`
- `ObjectList<Ref<EntityStore>> results`
- `Teleport teleportComponent`
- `Teleporter teleporter`
- `TransformComponent transformComponent`
- `BlockType variantBlockType`
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `getArchetype(ref)`
- **ctor** `getBlockForState("default")`
- **ctor** `getBlockType(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getChunkRef()`
- **ctor** `getChunkStore()`
- **ctor** `getEntity()`
- **ctor** `getEntityReference(blockIndex)`
- **ctor** `getPosition()`
- **ctor** `getStateForBlock(blockType)`
- **ctor** `getThreadLocalReferenceList()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(variantBlockType != null)`
- **ctor** `if(this.particle != null)`
- **ctor** `indexBlockInColumn(targetBlock.x, targetBlock.y, targetBlock.z)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `setBlockInteractionState(targetBlock.x, targetBlock.y, targetBlock.z, variantBlockType, "default", true)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_

