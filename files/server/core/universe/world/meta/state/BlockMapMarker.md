# server/core/universe/world/meta/state/BlockMapMarker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/BlockMapMarker.java`

## Types

### class `BlockMapMarker`

```java
public class BlockMapMarker implements Component<ChunkStore>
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
- `BuilderCodec<BlockMapMarker> CODEC`  
  _final_
- `BlockMapMarker> COMPONENT_TYPE`
- `String icon`  
  _private_
- `MarkerProvider INSTANCE`  
  _final_
- `MapMarker marker`
- `BlockMapMarkersResource.BlockMapMarkerData markerData`
- `Long2ObjectMap<BlockMapMarkersResource.BlockMapMarkerData> markers`
- `String name`  
  _private_
- `ObjectIterator<BlockMapMarkersResource.BlockMapMarkerData> objectIterator`
- `Vector3i position`
- `BlockMapMarkersResource resource`
- `BlockMapMarkersResource resource`
- `BlockMapMarkersResource resource`
- `Transform transform`
- `WorldChunk wc`
- `WorldChunk wc`

#### Methods / Constructors

- **method** `public BlockMapMarker()`
- **method** `public BlockMapMarker(String name, String icon)`
- **method** `new BlockMapMarker(this.name, this.icon)`
- **ctor** `build()`
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `getBlockMapMarkerComponentType()`
- **ctor** `getChunkRef()`
- **ctor** `getChunkRef()`
- **ctor** `getComponent(ref, COMPONENT_TYPE)`
- **method** `BlockMapMarker> getComponentType()`
- **ctor** `getComponentType()`
- **method** `String getIcon()`  
  _public_
- **ctor** `getMarkers()`
- **method** `String getName()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getResource(BLOCK_MAP_MARKERS_RESOURCE_TYPE)`
- **ctor** `getResource(BLOCK_MAP_MARKERS_RESOURCE_TYPE)`
- **ctor** `getResourceType()`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **method** `new MarkerProvider()`
- **ctor** `next()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeMarker(blockPosition)`
- **method** `new Transform()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(World world, GameplayConfig gameplayConfig, WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

### class `OnAddRemove`

```java
static class OnAddRemove extends RefSystem<ChunkStore>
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

### class `MarkerProvider`

```java
static class MarkerProvider implements WorldMapManager.MarkerProvider
```

#### Fields

- `MarkerProvider INSTANCE`  
  _final_
- `MapMarker marker`
- `BlockMapMarkersResource.BlockMapMarkerData markerData`
- `Long2ObjectMap<BlockMapMarkersResource.BlockMapMarkerData> markers`
- `ObjectIterator<BlockMapMarkersResource.BlockMapMarkerData> objectIterator`
- `Vector3i position`
- `BlockMapMarkersResource resource`
- `Transform transform`

#### Methods / Constructors

- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `getMarkers()`
- **ctor** `getPosition()`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **method** `new MarkerProvider()`
- **ctor** `next()`
- **method** `new Transform()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(World world, GameplayConfig gameplayConfig, WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

