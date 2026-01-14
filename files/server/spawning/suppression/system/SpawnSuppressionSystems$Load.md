# server/spawning/suppression/system/SpawnSuppressionSystems$Load.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/suppression/system/SpawnSuppressionSystems$Load.java`

## Types

### class `Load`

```java
public class Load extends StoreSystem<EntityStore> /* */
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

