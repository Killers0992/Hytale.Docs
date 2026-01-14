# server/core/modules/interaction/blocktrack/TrackedPlacement.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/blocktrack/TrackedPlacement.java`

## Types

### class `TrackedPlacement`

```java
public class TrackedPlacement implements Component<ChunkStore>
```

#### Fields

- `BlockCounter> BLOCK_COUNTER_RESOURCE_TYPE`
- `BlockChunk blockChunk`
- `int blockId`
- `BlockModule.BlockStateInfo blockInfo`
- `String blockName`  
  _private_
- `String blockName`
- `BlockType blockType`
- `Ref<ChunkStore> chunkRef`
- `BuilderCodec<TrackedPlacement> CODEC`  
  _final_
- `TrackedPlacement> COMPONENT_TYPE`
- `BlockCounter counter`
- `BlockCounter counter`
- `TrackedPlacement tracked`
- `TrackedPlacement tracked`

#### Methods / Constructors

- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **ctor** `getAsset(blockId)`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **method** `TrackedPlacement> getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getId()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(BLOCK_COUNTER_RESOURCE_TYPE)`
- **ctor** `getResource(BLOCK_COUNTER_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `getTrackedPlacementComponentType()`
- **ctor** `if(reason != AddReason.SPAWN)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `trackBlock(blockName)`
- **method** `public TrackedPlacement()`
- **method** `public TrackedPlacement(String blockName)`
- **method** `new TrackedPlacement(this.blockName)`
- **ctor** `untrackBlock(tracked.blockName)`

### class `OnAddRemove`

```java
static class OnAddRemove extends RefSystem<ChunkStore>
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

