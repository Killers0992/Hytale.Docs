# server/core/universe/world/meta/state/BlockMapMarker$OnAddRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/BlockMapMarker$OnAddRemove.java`

## Types

### class `OnAddRemove`

```java
public class OnAddRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `BlockMapMarkersResource> BLOCK_MAP_MARKERS_RESOURCE_TYPE`
- `BlockChunk blockChunk`
- `BlockModule.BlockStateInfo blockInfo`
- `BlockModule.BlockStateInfo blockInfo`
- `BlockMapMarker blockMapMarker`
- `Vector3i blockPosition`
- `Vector3i blockPosition`
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `BlockMapMarker> COMPONENT_TYPE`
- `BlockMapMarkersResource resource`
- `BlockMapMarkersResource resource`
- `WorldChunk wc`
- `WorldChunk wc`

#### Methods / Constructors

- **ctor** `getChunkRef()`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(BLOCK_MAP_MARKERS_RESOURCE_TYPE)`
- **ctor** `getResource(BLOCK_MAP_MARKERS_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeMarker(blockPosition)`

