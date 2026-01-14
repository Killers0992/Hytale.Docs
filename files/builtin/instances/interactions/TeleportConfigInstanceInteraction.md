# builtin/instances/interactions/TeleportConfigInstanceInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/instances/interactions/TeleportConfigInstanceInteraction.java`

## Types

### class `TeleportConfigInstanceInteraction`

```java
public class TeleportConfigInstanceInteraction extends SimpleBlockInteraction
```

#### Fields

- `Archetype<EntityStore> archetype`
- `int block`
- `BlockChunk blockChunkComponent`
- `BlockComponentChunk blockComponentChunk`
- `Ref<ChunkStore> blockRef`
- `BlockType blockType`
- `Store<ChunkStore> chunkComponentStore`
- `long chunkIndex`
- `long chunkIndex`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `ChunkStore chunkStore`
- `ChunkStore chunkStore`
- `BuilderCodec<TeleportConfigInstanceInteraction> CODEC`  
  _final_
- `ConfigurableInstanceBlock configurableInstanceBlock`
- `Box hitbox`
- `BlockBoundingBoxes> hitboxAssetMap`
- `Message MESSAGE_GENERAL_INTERACTION_CONFIGURE_INSTANCE_NO_INSTANCE_NAME`  
  _final_
- `InstancesPlugin module`
- `return null`
- `Transform personalReturnPoint`
- `Transform personalReturnPoint`
- `Player playerComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `double removeBlockAfter`
- `Transform returnPoint`
- `return returnPoint`
- `RotationTuple rotation`
- `int rotationIndex`
- `Vector3f rotationOutput`
- `BlockSection section`
- `int SET_BLOCK_SETTINGS`  
  _final_
- `BlockPosition targetBlock`
- `World targetWorld`
- `CompletableFuture<World> targetWorldFuture`
- `Universe universe`
- `World world`
- `WorldChunk worldChunk`
- `WorldChunk worldChunk`
- `WorldChunk worldChunkComponent`
- `UUID worldUuid`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `clone()`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `get(rotationIndex)`
- **ctor** `getArchetype(ref)`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(targetBlock)`
- **ctor** `getBlockType(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getBoundingBox()`
- **ctor** `getChunk(chunkIndex)`
- **ctor** `getChunk(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getEntity()`
- **method** `Transform getPersonalReturnPoint(@Nonnull ConfigurableInstanceBlock state, @Nonnull InteractionContext context, @Nullable Transform returnPoint, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `getRemoveBlockAfter()`
- **ctor** `getRotationIndex(targetBlock.x, targetBlock.y, targetBlock.z)`
- **ctor** `getSectionAtBlockY(targetBlock.y)`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorldFuture()`
- **ctor** `getWorldUUID()`
- **ctor** `if(targetWorld == null)`
- **ctor** `if(targetWorld == null && targetWorldFuture == null)`
- **ctor** `if(targetWorldFuture != null)`
- **method** `else if(targetWorld != null)`
- **ctor** `if(removeBlockAfter == 0.0D)`
- **ctor** `if(blockType == null)`
- **method** `new IllegalArgumentException("Can't use OriginSource.BLOCK without a target block")`
- **method** `new IllegalArgumentException("Chunk not loaded")`
- **method** `new IllegalArgumentException("Block type not found")`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **ctor** `indexChunkFromBlock(targetBlock.x, targetBlock.z)`
- **method** `void interactWithBlock(@Nonnull World world, @Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull Vector3i targetBlock, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `return makeReturnPoint(state, context, componentAccessor)`
- **method** `Transform makeReturnPoint(@Nonnull ConfigurableInstanceBlock state, @Nonnull InteractionContext context, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `markNeedsSaving()`
- **ctor** `sendMessage(MESSAGE_GENERAL_INTERACTION_CONFIGURE_INSTANCE_NO_INSTANCE_NAME)`
- **ctor** `setBlock(targetBlock.x, targetBlock.y, targetBlock.z, 0, 256)`
- **ctor** `setBlock(targetBlock.x, targetBlock.y, targetBlock.z, 0, 256)`
- **ctor** `setWorldFuture(targetWorldFuture)`
- **ctor** `setWorldFuture(null)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nullable ItemStack itemInHand, @Nonnull World world, @Nonnull Vector3i targetBlock)`  
  _protected_
- **method** `new Transform(position, rotationOutput)`
- **ctor** `translation("server.general.interaction.configureInstance.noInstanceName")`
- **method** `new Vector3d()`

