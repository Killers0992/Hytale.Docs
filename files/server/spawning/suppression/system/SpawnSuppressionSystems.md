# server/spawning/suppression/system/SpawnSuppressionSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/SpawnSuppressionSystems.java`

## Types

### class `SpawnSuppressionSystems`

```java
public class SpawnSuppressionSystems
```

#### Fields

- `Archetype<EntityStore> archetype`
- `ChunkStore chunkComponentStore`
- `ChunkStore chunkComponentStore`
- `ChunkSuppressionEntry chunkEntry`
- `ChunkSuppressionEntry chunkEntry`
- `long chunkIndex`
- `long chunkIndex`
- `Ref<ChunkStore> chunkReference`
- `Ref<ChunkStore> chunkReference`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `Store<ChunkStore> chunkStore`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`
- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`
- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`
- `ChunkSuppressionQueue chunkSuppressionQueue`
- `ChunkSuppressionQueue chunkSuppressionQueue`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `int chunkX`
- `int chunkX`
- `int chunkZ`
- `int chunkZ`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `SpawnSuppressorEntry entry`
- `SpawnSuppressorEntry entry`
- `EventRegistry eventRegistry`  
  _final_
- `boolean fromExternal`
- `int i`
- `int i`
- `IntOpenHashSet intOpenHashSet`
- `long key`
- `SpawnSuppression> loadedAssets`
- `LongIterator<Long> longIterator`
- `SpawnMarkerEntity marker`
- `SpawnMarkerEntity marker`
- `Ref<EntityStore> markerRef`
- `Ref<EntityStore> markerRef`
- `int maxChunkX`
- `int maxChunkX`
- `int maxChunkZ`
- `int maxChunkZ`
- `int maxY`
- `int minChunkX`
- `int minChunkX`
- `int minChunkZ`
- `int minChunkZ`
- `int minY`
- `ObjectArrayList<ChunkSuppressionEntry.SuppressionSpan> objectArrayList`
- `ChunkSuppressionEntry oldEntry`
- `ChunkSuppressionEntry oldEntry`
- `List<ChunkSuppressionEntry.SuppressionSpan> oldSpans`
- `Vector3d position`
- `Vector3d position`
- `SpawnSuppressorEntry prev`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `double radius`
- `double radius`
- `Set<String> removedAssets`
- `SpawnSuppressionController resource`
- `ObjectList<Ref<EntityStore>> results`
- `ObjectList<Ref<EntityStore>> results`
- `IntSet set`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `EntityStore>> spawnMarkerSpatialResourceType`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `SpawnSuppressionComponent> spawnSuppressorComponentType`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `int[] suppressedGroups`
- `IntSet suppressedRoles`
- `ObjectArrayList<ChunkSuppressionEntry.SuppressionSpan> suppressedSpans`
- `SpawnSuppression suppression`
- `SpawnSuppression suppression`
- `SpawnSuppressionController suppressionController`
- `SpawnSuppressionController suppressionController`
- `String suppressionId`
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
- **ctor** `at(Level.FINEST)`
- **ctor** `clear()`
- **ctor** `floor(position.y - radius)`
- **ctor** `floor(position.y + radius)`
- **ctor** `for(int chunkX = minChunkX; chunkX <= maxChunkX; chunkX++)`
- **ctor** `for(int chunkZ = minChunkZ; chunkZ <= maxChunkZ; chunkZ++)`
- **ctor** `for(ChunkSuppressionEntry.SuppressionSpan span : oldSpans)`
- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `for(int suppressedGroup : suppressedGroups)`
- **ctor** `for(int chunkX = minChunkX; chunkX <= maxChunkX; chunkX++)`
- **ctor** `for(int chunkZ = minChunkZ; chunkZ <= maxChunkZ; chunkZ++)`
- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `get(chunkIndex)`
- **ctor** `get(i)`
- **ctor** `get(chunkIndex)`
- **ctor** `get(i)`
- **ctor** `getArchetype(reference)`
- **ctor** `getAsset(suppressionId)`
- **ctor** `getAsset(suppressionId)`
- **ctor** `getChunkReference(key)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getChunkSuppressionMap()`
- **ctor** `getChunkSuppressionMap()`
- **ctor** `getChunkSuppressionMap()`
- **ctor** `getComponent(reference, this.spawnSuppressorComponentType)`
- **ctor** `getComponent(reference, this.transformComponentType)`
- **ctor** `getComponent(reference, this.uuidComponentType)`
- **ctor** `getComponent(reference, this.uuidComponentType)`
- **ctor** `getComponent(markerRef, this.spawnMarkerEntityComponentType)`
- **ctor** `getComponent(markerRef, spawnMarkerEntityComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getLoadedAssets()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPreClearMarkersGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRadius()`
- **ctor** `getRadius()`
- **ctor** `getRemovedAssets()`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getResource(this.chunkSuppressionQueueResourceType)`
- **ctor** `getResource(this.spawnMarkerSpatialResourceType)`
- **ctor** `getResource(chunkSuppressionQueueResourceType)`
- **ctor** `getSet(suppressedGroup)`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getSuppressedGroupIds()`
- **ctor** `getSuppressionId()`
- **ctor** `getSuppressionId()`
- **ctor** `getSuppressionSpans()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `hasNext()`
- **ctor** `if(prev != null)`
- **ctor** `if(suppression == null)`
- **ctor** `if(chunkReference != null)`
- **ctor** `if(chunkEntry == null)`
- **ctor** `if(suppression == null)`
- **ctor** `if(suppressedGroups != null && suppressedGroups.length > 0)`
- **ctor** `if(oldEntry != null)`
- **ctor** `if(chunkReference != null)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `new IntOpenHashSet()`
- **ctor** `iterator()`
- **method** `public Load(ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType, ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType, ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType)`
- **ctor** `log("Spawn suppression config '%s' does not exist", suppressionId)`
- **ctor** `log("Queuing removal of suppression from chunk index %s, %s", chunkIndex, suppressionId)`
- **ctor** `log("Suppressing spawns with id '%s' from suppressor %s", suppressionId, uuid)`
- **ctor** `log("Spawn suppression config '%s' does not exist", suppressionId)`
- **ctor** `log("Suppressing chunk index %s with id '%s'", chunkIndex, suppressionId)`
- **ctor** `log("Queueing annotation of chunk index %s with id '%s'", chunkIndex, suppressionId)`
- **ctor** `longValue()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> reference, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> reference, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSpawnSuppressionsLoaded(@Nonnull LoadedAssetsEvent<String, SpawnSuppression, IndexedAssetMap<String, SpawnSuppression>> event)`  
  _private_
- **method** `void onSpawnSuppressionsRemoved(@Nonnull RemovedAssetsEvent<String, SpawnSuppression, IndexedAssetMap<String, SpawnSuppression>> event)`  
  _private_
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemUnregistered()`  
  _public_
- **ctor** `put(uuid, entry)`
- **ctor** `put(chunkIndex, chunkEntry)`
- **ctor** `put(chunkIndex, chunkEntry)`
- **ctor** `queueForAdd(chunkReference, chunkEntry)`
- **ctor** `queueForAdd(chunkReference, chunkEntry)`
- **ctor** `queueForRemove(chunkReference)`
- **method** `void rebuildSuppressionMap(@Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull SpawnSuppressionController suppressionController)`  
  _private_
- **ctor** `register(LoadedAssetsEvent.class, SpawnSuppression.class, this::onSpawnSuppressionsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, SpawnSuppression.class, this::onSpawnSuppressionsRemoved)`
- **ctor** `releaseSuppression(uuid)`
- **ctor** `remove(uuid)`
- **ctor** `remove(chunkIndex)`
- **ctor** `shutdown()`
- **ctor** `suppress(uuid)`
- **method** `public Suppressor(ComponentType<EntityStore, SpawnSuppressionComponent> spawnSuppressorComponentType, ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType, ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> spawnMarkerSpatialResourceType)`
- **method** `void suppressSpawns(@Nonnull ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType, @Nonnull ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, UUID uuid, @Nonnull SpawnSuppressorEntry entry, @Nonnull SpawnSuppressionController suppressionController, @Nonnull Store<EntityStore> store, @Nonnull ChunkStore chunkComponentStore)`  
  _static_
- **ctor** `tryRemoveComponent(chunkReference, this.chunkSuppressionEntryComponentType)`

### class `Load`

```java
static class Load extends StoreSystem<EntityStore>
```

#### Fields

- `ChunkStore chunkComponentStore`
- `Ref<ChunkStore> chunkReference`
- `Store<ChunkStore> chunkStore`
- `ChunkSuppressionEntry> chunkSuppressionEntryComponentType`
- `Long2ObjectConcurrentHashMap<ChunkSuppressionEntry> chunkSuppressionMap`
- `ChunkSuppressionQueue> chunkSuppressionQueueResourceType`
- `EventRegistry eventRegistry`  
  _final_
- `long key`
- `SpawnSuppression> loadedAssets`
- `LongIterator<Long> longIterator`
- `Set<String> removedAssets`
- `SpawnSuppressionController resource`
- `SpawnMarkerEntity> spawnMarkerEntityComponentType`
- `SpawnSuppressionController> spawnSuppressionControllerResourceType`
- `SpawnSuppressorEntry> spawnSuppressorMap`
- `SpawnSuppressorEntry> spawnSuppressorMap`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `getChunkReference(key)`
- **ctor** `getChunkStore()`
- **ctor** `getChunkSuppressionMap()`
- **ctor** `getLoadedAssets()`
- **ctor** `getRemovedAssets()`
- **ctor** `getResource(this.spawnSuppressionControllerResourceType)`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getSpawnSuppressorMap()`
- **ctor** `getStore()`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **method** `public Load(ResourceType<EntityStore, SpawnSuppressionController> spawnSuppressionControllerResourceType, ComponentType<EntityStore, SpawnMarkerEntity> spawnMarkerEntityComponentType, ResourceType<ChunkStore, ChunkSuppressionQueue> chunkSuppressionQueueResourceType, ComponentType<ChunkStore, ChunkSuppressionEntry> chunkSuppressionEntryComponentType)`
- **ctor** `longValue()`
- **method** `void onSpawnSuppressionsLoaded(@Nonnull LoadedAssetsEvent<String, SpawnSuppression, IndexedAssetMap<String, SpawnSuppression>> event)`  
  _private_
- **method** `void onSpawnSuppressionsRemoved(@Nonnull RemovedAssetsEvent<String, SpawnSuppression, IndexedAssetMap<String, SpawnSuppression>> event)`  
  _private_
- **method** `void onSystemAddedToStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onSystemUnregistered()`  
  _public_
- **method** `void rebuildSuppressionMap(@Nonnull World world, @Nonnull Store<EntityStore> store, @Nonnull SpawnSuppressionController suppressionController)`  
  _private_
- **ctor** `register(LoadedAssetsEvent.class, SpawnSuppression.class, this::onSpawnSuppressionsLoaded)`
- **ctor** `register(RemovedAssetsEvent.class, SpawnSuppression.class, this::onSpawnSuppressionsRemoved)`
- **ctor** `shutdown()`
- **ctor** `tryRemoveComponent(chunkReference, this.chunkSuppressionEntryComponentType)`

### class `Suppressor`

```java
static class Suppressor extends RefSystem<EntityStore>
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

### class `EnsureNetworkSendable`

```java
static class EnsureNetworkSendable extends HolderSystem<EntityStore>
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

