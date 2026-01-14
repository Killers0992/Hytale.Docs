# server/core/modules/interaction/interaction/config/client/PlaceBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/PlaceBlockInteraction.java`

## Types

### class `PlaceBlockInteraction`

```java
public class PlaceBlockInteraction extends SimpleInteraction /* */
```

#### Fields

- `boolean allowDragPlacement`  
  _protected_
- `Vector3d blockCenter`
- `BlockChunk blockChunk`
- `BlockPosition blockPosition`
- `BlockRotation blockRotation`
- `String blockTypeKey`  
  _protected_
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `int clientPlacedBlockId`
- `String clientPlacedBlockTypeKey`
- `InteractionSyncData clientState`
- `InteractionSyncData clientState`
- `BuilderCodec<PlaceBlockInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Entity entity`
- `ItemContainer heldItemContainer`
- `ItemStack heldItemStack`
- `BlockType interactionBlockType`
- `String interactionBlockTypeKey`
- `Inventory inventory`
- `boolean isAdventure`
- `LivingEntity livingEntity`
- `int MAX_ADVENTURE_PLACEMENT_RANGE_SQUARED`  
  _final_
- `com.hypixel.hytale.protocol.PlaceBlockInteraction p`
- `Player playerComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `boolean removeItemInHand`  
  _protected_
- `RotationTuple resultRotation`
- `BlockSection section`
- `Vector3i targetBlockPosition`
- `TransformComponent transformComponent`
- `return true`
- `World world`

#### Methods / Constructors

- **method** `new BlockRotation(Rotation.None, Rotation.None, Rotation.None)`
- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getAsset(interactionBlockTypeKey)`
- **ctor** `getBlockKey()`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getClientState()`
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getHeldItem()`
- **ctor** `getHeldItemContainer()`
- **ctor** `getId()`
- **ctor** `getIndex(this.blockTypeKey)`
- **ctor** `getInventory()`
- **ctor** `getPosition()`
- **ctor** `getRotation(blockPosition.x, blockPosition.y, blockPosition.z)`
- **ctor** `getSectionAtBlockY(blockPosition.y)`
- **ctor** `getStore()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `if(!firstRun)`
- **ctor** `if(blockPosition != null && blockRotation != null)`
- **ctor** `if(heldItemStack == null)`
- **ctor** `if(heldItemContainer == null)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(blockPosition.y < 0 || blockPosition.y >= 320)`
- **ctor** `if(!firstRun)`
- **ctor** `indexChunkFromBlock(blockPosition.x, blockPosition.z)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `PlaceBlockInteraction()`
- **ctor** `setHeldItem(null)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `simulateTick0(firstRun, time, type, context, cooldownHandler)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _final_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(blockPosition.x + 0.5D, blockPosition.y + 0.5D, blockPosition.z + 0.5D)`
- **method** `new Vector3i(blockPosition.x, blockPosition.y, blockPosition.z)`

