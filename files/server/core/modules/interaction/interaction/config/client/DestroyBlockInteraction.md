# server/core/modules/interaction/interaction/config/client/DestroyBlockInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/DestroyBlockInteraction.java`

## Types

### class `DestroyBlockInteraction`

```java
public class DestroyBlockInteraction extends SimpleInstantInteraction
```

#### Fields

- `BlockPosition blockPosition`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `ChunkStore chunkStore`
- `Store<ChunkStore> chunkStoreStore`
- `BuilderCodec<DestroyBlockInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Vector3i position`
- `Ref<EntityStore> ref`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getStore()`
- **ctor** `getTargetBlock()`
- **ctor** `getWorld()`
- **ctor** `if(blockPosition == null)`
- **ctor** `if(chunkReference == null)`
- **ctor** `indexChunkFromBlock(blockPosition.x, blockPosition.z)`
- **method** `new Vector3i(blockPosition.x, blockPosition.y, blockPosition.z)`

