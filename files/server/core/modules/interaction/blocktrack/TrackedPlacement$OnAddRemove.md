# server/core/modules/interaction/blocktrack/TrackedPlacement$OnAddRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/blocktrack/TrackedPlacement$OnAddRemove.java`

## Types

### class `OnAddRemove`

```java
public class OnAddRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockCounter> BLOCK_COUNTER_RESOURCE_TYPE`
- `BlockChunk blockChunk`
- `int blockId`
- `BlockModule.BlockStateInfo blockInfo`
- `String blockName`
- `BlockType blockType`
- `Ref<ChunkStore> chunkRef`
- `TrackedPlacement> COMPONENT_TYPE`
- `BlockCounter counter`
- `BlockCounter counter`
- `TrackedPlacement tracked`
- `TrackedPlacement tracked`

#### Methods / Constructors

- **ctor** `getAsset(blockId)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getId()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(BLOCK_COUNTER_RESOURCE_TYPE)`
- **ctor** `getResource(BLOCK_COUNTER_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `if(reason != AddReason.SPAWN)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `trackBlock(blockName)`
- **ctor** `untrackBlock(tracked.blockName)`

