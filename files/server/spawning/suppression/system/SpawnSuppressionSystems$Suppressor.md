# server/spawning/suppression/system/SpawnSuppressionSystems$Suppressor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/SpawnSuppressionSystems$Suppressor.java`

## Types

### class `Suppressor`

```java
public class Suppressor extends RefSystem<EntityStore> /* */
```

#### Fields

- `Archetype<EntityStore> archetype`
- `ChunkStore chunkComponentStore`
- `ChunkSuppressionEntry chunkEntry`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`
- `ChunkSuppressionQueue chunkSuppressionQueue`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `int chunkX`
- `int chunkZ`
- `HytaleLogger.Api context`
- `SpawnSuppressorEntry entry`
- `SpawnSuppressorEntry entry`
- `boolean fromExternal`
- `int i`
- `SpawnMarkerEntity marker`
- `Ref<EntityStore> markerRef`
- `int maxChunkX`
- `int maxChunkZ`
- `int minChunkX`
- `int minChunkZ`
- `ChunkSuppressionEntry oldEntry`
- `List<ChunkSuppressionEntry.SuppressionSpan> oldSpans`
- `Vector3d position`
- `SpawnSuppressorEntry prev`
- `Query<EntityStore> query`  
  _final_
- `double radius`
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `EntityStore>> spawnMarkerSpatialResourceType`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `SpawnSuppressionComponent> spawnSuppressorComponentType`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `ObjectArrayList<ChunkSuppressionEntry.SuppressionSpan> suppressedSpans`
- `SpawnSuppression suppression`
- `SpawnSuppressionController suppressionController`
- `SpawnSuppressionController suppressionController`
- `String suppressionId`
- `SpawnSuppressionComponent suppressor`
- `TransformComponent transform`
- `TransformComponent> transformComponentType`
- `UUID uuid`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `add(span)`
- **ctor** `at(Level.FINEST)`
- **ctor** `for(int chunkX = minChunkX; chunkX <= maxChunkX; chunkX++)`
- **ctor** `for(int chunkZ = minChunkZ; chunkZ <= maxChunkZ; chunkZ++)`
- **ctor** `for(ChunkSuppressionEntry.SuppressionSpan span : oldSpans)`
- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `get(chunkIndex)`
- **ctor** `get(i)`
- **ctor** `getArchetype(reference)`
- **ctor** `getAsset(suppressionId)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkSuppressionMap()`
- **ctor** `getComponent(reference, this.spawnSuppressorComponentType)`
- **ctor** `getComponent(reference, this.transformComponentType)`
- **ctor** `getComponent(reference, this.uuidComponentType)`
- **ctor** `getComponent(reference, this.uuidComponentType)`
- **ctor** `getComponent(markerRef, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRadius()`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.chunkSuppressionQueueResourceType)`
- **ctor** `getResource(this.spawnMarkerSpatialResourceType)`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getStore()`
- **ctor** `getSuppressionId()`
- **ctor** `getSuppressionSpans()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `if(prev != null)`
- **ctor** `if(suppression == null)`
- **ctor** `if(chunkReference != null)`
- **ctor** `if(chunkEntry == null)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `log("Spawn suppression config '%s' does not exist", suppressionId)`
- **ctor** `log("Queuing removal of suppression from chunk index %s, %s", chunkIndex, suppressionId)`
- **method** `new ObjectArrayList()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> reference, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `put(uuid, entry)`
- **ctor** `put(chunkIndex, chunkEntry)`
- **ctor** `queueForAdd(chunkReference, chunkEntry)`
- **ctor** `queueForRemove(chunkReference)`
- **ctor** `releaseSuppression(uuid)`
- **ctor** `remove(uuid)`
- **ctor** `remove(chunkIndex)`
- **method** `public Suppressor(ComponentType<EntityStore, SpawnSuppressionComponent> spawnSuppressorComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType, ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spawnMarkerSpatialResourceType)`

