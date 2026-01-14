# server/core/modules/interaction/interaction/config/client/SimpleBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/SimpleBlockInteraction.java`

## Types

### class `SimpleBlockInteraction`

```java
abstract class SimpleBlockInteraction extends SimpleInteraction
```

#### Fields

- `BlockPosition baseBlock`
- `BlockChunk blockChunk`
- `int blockId`
- `int blockId`
- `WorldChunk chunk`
- `WorldChunk chunk`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `InteractionSyncData clientState`
- `BuilderCodec<SimpleBlockInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `CommandBuffer<EntityStore> commandBuffer`
- `BlockPosition contextTargetBlock`
- `double distanceSquared`
- `Entity entity`
- `Entity entity`
- `Inventory inventory`
- `Inventory inventory`
- `ItemStack itemInHand`
- `ItemStack itemInHand`
- `BlockPosition latestBlockPos`
- `LivingEntity livingEntity`
- `LivingEntity livingEntity`
- `com.hypixel.hytale.protocol.SimpleBlockInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `RotationTuple resultRotation`
- `BlockSection section`
- `Vector3i targetBlock`
- `Vector3i targetBlock`
- `BlockPosition targetBlockPos`
- `BlockPosition targetBlockPos`
- `TransformComponent transformComponent`
- `return true`
- `boolean useLatestTarget`  
  _private_
- `World world`
- `World world`
- `World world`

#### Methods / Constructors

- **method** `new BlockPosition(targetBlock.x, targetBlock.y, targetBlock.z)`
- **method** `new BlockPosition(targetBlockPos.x, targetBlockPos.y, targetBlockPos.z)`
- **ctor** `build()`
- **method** `void computeCurrentBlockSyncData(@Nonnull InteractionContext context)`  
  _protected_
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `distanceSquaredTo(latestBlockPos.x + 0.5D, latestBlockPos.y + 0.5D, latestBlockPos.z + 0.5D)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(targetBlockPos.x, targetBlockPos.y, targetBlockPos.z)`
- **ctor** `getBaseBlock(latestBlockPos)`
- **ctor** `getBlock(targetBlock)`
- **ctor** `getBlock(targetBlock)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity()`
- **ctor** `getInventory()`
- **ctor** `getInventory()`
- **ctor** `getItemInHand()`
- **ctor** `getItemInHand()`
- **ctor** `getRotation(targetBlockPos.x, targetBlockPos.y, targetBlockPos.z)`
- **ctor** `getSectionAtBlockY(targetBlockPos.y)`
- **ctor** `getTargetBlock()`
- **ctor** `getTargetBlock()`
- **ctor** `getTargetBlock()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(this.useLatestTarget)`
- **ctor** `if(clientState != null && clientState.blockPosition != null)`
- **ctor** `if(targetBlockPos == null)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(chunk == null)`
- **ctor** `if(blockId == 1 || blockId == 0)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(contextTargetBlock == null)`
- **ctor** `if(targetBlock == null)`
- **ctor** `if(chunk == null)`
- **ctor** `if(blockId == 1 || blockId == 0)`
- **ctor** `indexChunkFromBlock(targetBlockPos.x, targetBlockPos.z)`
- **ctor** `interactWithBlock(world, commandBuffer, type, context, itemInHand, targetBlock, cooldownHandler)`
- **method** `void interactWithBlock(@Nonnull World paramWorld, @Nonnull CommandBuffer<EntityStore> paramCommandBuffer, @Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nullable ItemStack paramItemStack, @Nonnull Vector3i paramVector3i, @Nonnull CooldownHandler paramCooldownHandler)`  
  _abstract_
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `putMetaObject(Interaction.TARGET_BLOCK, baseBlock)`
- **ctor** `putMetaObject(Interaction.TARGET_BLOCK_RAW, latestBlockPos)`
- **method** `public SimpleBlockInteraction(@Nonnull String id)`
- **method** `protected SimpleBlockInteraction()`
- **ctor** `SimpleBlockInteraction()`
- **ctor** `simulateInteractWithBlock(type, context, itemInHand, world, targetBlock)`
- **method** `void simulateInteractWithBlock(@Nonnull InteractionType paramInteractionType, @Nonnull InteractionContext paramInteractionContext, @Nullable ItemStack paramItemStack, @Nonnull World paramWorld, @Nonnull Vector3i paramVector3i)`  
  _abstract_
- **method** `void simulateTick0(boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `super(id)`
- **method** `void tick0(boolean firstRun, float time, @Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `new Vector3i(targetBlockPos.x, targetBlockPos.y, targetBlockPos.z)`
- **method** `new Vector3i(contextTargetBlock.x, contextTargetBlock.y, contextTargetBlock.z)`

