# server/spawning/world/system/WorldSpawnTrackingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/system/WorldSpawnTrackingSystem.java`

## Types

### class `WorldSpawnTrackingSystem`

```java
public class WorldSpawnTrackingSystem extends RefSystem<EntityStore>
```

#### Fields

- `HytaleLogger.Api api`
- `HytaleLogger.Api api`
- `Store<ChunkStore> chunkComponentStore`
- `Store<ChunkStore> chunkComponentStore`
- `long chunkIndex`
- `long chunkIndex`
- `Set<Ref<ChunkStore>> chunkOptions`
- `Set<Ref<ChunkStore>> chunkOptions`
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `ChunkSpawnData chunkSpawnData`
- `ChunkSpawnData chunkSpawnData`
- `ChunkSpawnData> chunkSpawnDataComponentType`
- `ChunkSpawnedNPCData chunkSpawnedNPCDataComponent`
- `ChunkSpawnedNPCData chunkSpawnedNPCDataComponent`
- `ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType`
- `ChunkStore chunkStore`
- `ChunkStore chunkStore`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `double count`
- `double count`
- `return count`
- `return count`
- `return count`
- `return count`
- `return count`
- `return count`
- `return count`
- `return count`
- `int COUNT_SPREAD_RADIUS`  
  _final_
- `Spawn env`
- `Despawn env`
- `Environment env`
- `int environmentIndex`
- `int environmentIndex`
- `double expectedNPCs`
- `double expectedNPCs`
- `return false`
- `return false`
- `boolean isTracked`
- `boolean isTracked`
- `Iterator<Ref<ChunkStore>> iterator`
- `Iterator<Ref<ChunkStore>> iterator`
- `HytaleLogger LOGGER`  
  _final_
- `NPCEntity npcComponent`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `WorldNPCSpawnStat npcSpawnStat`
- `Vector3d position`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `double remainingSpace`
- `ChunkEnvironmentSpawnData spawnData`
- `ChunkEnvironmentSpawnData spawnData`
- `double spawnedNPCs`
- `double spawnedNPCs`
- `SpiralIterator spiralIterator`
- `SpiralIterator spiralIterator`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `return true`
- `return true`
- `World world`
- `World world`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldEnvironmentSpawnData worldEnvironmentSpawnData`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData> worldSpawnDataResourceType`

#### Methods / Constructors

- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINE)`
- **ctor** `at(Level.FINER)`
- **ctor** `at(Level.FINER)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINEST)`
- **ctor** `forEnclosingClass()`
- **ctor** `get(environmentIndex)`
- **ctor** `get(environmentIndex)`
- **ctor** `getAsset(id)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getChunkRefSet()`
- **ctor** `getChunkRefSet()`
- **ctor** `getChunkStore()`
- **ctor** `getChunkStore()`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.npcComponentType)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(ref, chunkSpawnDataComponentType)`
- **ctor** `getComponent(ref, chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponent(ref, chunkSpawnDataComponentType)`
- **ctor** `getComponent(ref, chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getEnvironment()`
- **ctor** `getEnvironment()`
- **method** `String getEnvironmentName(int id)`  
  _static_
- **ctor** `getEnvironmentSpawnCount(environmentIndex)`
- **ctor** `getEnvironmentSpawnCount(environmentIndex)`
- **ctor** `getExpectedNPCs()`
- **ctor** `getExpectedNPCs()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **ctor** `getSpiralIterator()`
- **ctor** `getSpiralIterator()`
- **ctor** `getStore()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldEnvironmentSpawnData(environmentIndex)`
- **ctor** `if(chunkRef == null)`
- **ctor** `if(count > 0.0D)`
- **ctor** `if(count > 0.0D)`
- **ctor** `if(count > remainingSpace)`
- **ctor** `if(spawnedNPCs < count)`
- **ctor** `init(originX, originZ, 3)`
- **ctor** `init(originX, originZ, 3)`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `markNeedsSaving()`
- **ctor** `markNeedsSaving()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `reset()`
- **ctor** `reset()`
- **ctor** `setEnvironmentSpawnCount(environmentIndex, expectedNPCs)`
- **ctor** `setEnvironmentSpawnCount(environmentIndex, spawnedNPCs + count)`
- **ctor** `setEnvironmentSpawnCount(environmentIndex, 0.0D)`
- **ctor** `setEnvironmentSpawnCount(environmentIndex, spawnedNPCs - count)`
- **ctor** `switch(reason)`
- **ctor** `switch(reason)`
- **ctor** `trackNewNPC(chunkRef, environmentIndex, 1.0D, this.chunkSpawnDataComponentType, this.chunkSpawnedNPCDataComponentType, chunkComponentStore)`
- **ctor** `trackNewNPC(chunkRef, environmentIndex, count, this.chunkSpawnDataComponentType, this.chunkSpawnedNPCDataComponentType, chunkComponentStore)`
- **method** `double trackNewNPC(@Nonnull Ref<ChunkStore> ref, int environmentIndex, double count, @Nonnull ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, @Nonnull ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType, @Nonnull Store<ChunkStore> store)`  
  _static_
- **method** `boolean trackNPC(int environmentIndex, int roleIndex, @Nonnull WorldSpawnData worldSpawnData, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean untrackNPC(int environmentIndex, int roleIndex, @Nonnull WorldSpawnData worldSpawnData)`  
  _static_
- **ctor** `untrackRemovedNPC(chunkRef, environmentIndex, 1.0D, this.chunkSpawnDataComponentType, this.chunkSpawnedNPCDataComponentType, chunkComponentStore)`
- **ctor** `untrackRemovedNPC(chunkRef, environmentIndex, count, this.chunkSpawnDataComponentType, this.chunkSpawnedNPCDataComponentType, chunkComponentStore)`
- **method** `double untrackRemovedNPC(@Nonnull Ref<ChunkStore> ref, int environmentIndex, double count, @Nonnull ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, @Nonnull ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType, @Nonnull Store<ChunkStore> store)`  
  _static_
- **ctor** `updateSpawnTrackingState(true)`
- **ctor** `updateSpawnTrackingState(false)`
- **method** `public WorldSpawnTrackingSystem(@Nonnull ResourceType<EntityStore, WorldSpawnData> worldSpawnDataResourceType, @Nonnull ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, @Nonnull ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType)`

