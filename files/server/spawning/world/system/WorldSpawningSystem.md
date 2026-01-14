# server/spawning/world/system/WorldSpawningSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/system/WorldSpawningSystem.java`

## Types

### class `WorldSpawningSystem`

```java
public class WorldSpawningSystem extends TickingSystem<ChunkStore>
```

#### Fields

- `int activeJobs`
- `int availableSlots`
- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `ChunkEnvironmentSpawnData chunkEnvironmentSpawnData`
- `Ref<ChunkStore> chunkRef`
- `Ref<ChunkStore> chunkRef`
- `Set<Ref<ChunkStore>> chunkRefSet`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData chunkSpawnDataComponent`
- `ChunkSpawnData> chunkSpawnDataComponentType`
- `ChunkSpawnedNPCData chunkSpawnedNPCDataComponent`
- `ChunkSpawnedNPCData chunkSpawnedNPCDataComponent`
- `ChunkSpawnedNPCData chunkSpawnedNPCDataComponent`
- `ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType`
- `HytaleLogger.Api context`
- `HytaleLogger.Api context`
- `Store<EntityStore> entityStore`
- `WorldSpawnData.UnspawnableEntry entry`
- `SpawnJob env`
- `String environment`
- `Environment environment`
- `Environment environmentAsset`
- `int environmentIndex`
- `int environmentIndex`
- `ChunkEnvironmentSpawnData environmentSpawnData`
- `double expectedNPCs`
- `return false`
- `return false`
- `return false`
- `HytaleLogger.Api finestContext`
- `FlockAsset flockDefinition`
- `int flockSize`
- `boolean fullyPopulated`
- `GameplayConfig gameplayConfig`
- `int i`
- `Spawnjob id`
- `int keyReference`
- `return keyReference`
- `HytaleLogger LOGGER`  
  _final_
- `int maxActiveJobs`
- `WorldNPCSpawnStat npcSpawnStat`
- `WorldNPCSpawnStat npcStat`
- `return null`
- `ObjectIterator<WorldNPCSpawnStat> objectIterator`
- `boolean onCooldown`
- `return onCooldown`
- `int roleIndex`
- `int roleIndex`
- `String roleName`
- `int segmentCount`
- `long SPAWN_COOLDOWN_NANOS`  
  _final_
- `boolean spawnable`
- `ChunkSpawnData spawnChunkDataComponent`
- `double spawnCount`
- `SpawnJobData spawnJobDataComponent`
- `SpawnJobData> spawnJobDataComponentType`
- `return true`
- `boolean unspawnable`
- `boolean wasFullyPopulated`
- `double weight`
- `double weightSum`
- `World world`
- `World world`
- `WorldChunk worldChunkComponent`
- `WorldChunk worldChunkComponent`
- `WorldChunk> worldChunkComponentType`
- `WorldEnvironmentSpawnData worldEnvironmentSpawnData`
- `WorldEnvironmentSpawnData worldEnvironmentSpawnData`
- `WorldSpawnData worldSpawnData`
- `WorldSpawnData worldSpawnDataResource`
- `WorldSpawnData> worldSpawnDataResourceType`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `addComponent(chunkRef, this.spawnJobDataComponentType)`
- **ctor** `adjustActiveSpawnJobs(1, flockSize)`
- **ctor** `adjustSegmentCount(segmentCount)`
- **ctor** `adjustSegmentCount(segmentCount)`
- **ctor** `at(Level.FINEST)`
- **ctor** `at(Level.FINER)`
- **ctor** `at(Level.FINEST)`
- **method** `boolean createRandomSpawnJob(@Nonnull WorldSpawnData worldData, @Nonnull Store<ChunkStore> chunkStore, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `for(int keyReference : environmentKeySet)`
- **ctor** `for(int i = 0; i < environmentKeySet.length; i++)`
- **ctor** `for(Ref<ChunkStore> chunkRef : chunkRefSet)`
- **ctor** `for(Ref<ChunkStore> chunkRef : chunkRefSet)`
- **ctor** `forEnclosingClass()`
- **ctor** `getActiveSpawnJobs()`
- **ctor** `getActiveSpawnJobs()`
- **ctor** `getAndConsumeNextEnvironmentIndex(worldData, environmentDataKeySet)`
- **method** `int getAndConsumeNextEnvironmentIndex(@Nonnull WorldSpawnData worldSpawnData, @Nonnull int[] environmentKeySet)`  
  _static_
- **method** `boolean getAndUpdateSpawnCooldown(@Nonnull ChunkSpawnData chunkSpawnData)`  
  _static_
- **ctor** `getAsset(environmentIndex)`
- **ctor** `getAsset(environmentIndex)`
- **ctor** `getAvailableSlots()`
- **ctor** `getChunkRefSet()`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.worldChunkComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.worldChunkComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnDataComponentType)`
- **ctor** `getComponent(chunkRef, this.chunkSpawnedNPCDataComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getEnvironmentIndex()`
- **ctor** `getEnvironmentIndex()`
- **ctor** `getEnvironmentSpawnCount(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **ctor** `getEnvironmentSpawnData(environmentIndex)`
- **ctor** `getExpectedNPCs()`
- **ctor** `getFlockDefinition()`
- **ctor** `getGameplayConfig()`
- **ctor** `getId()`
- **ctor** `getMaxActiveJobs()`
- **ctor** `getResource(this.worldSpawnDataResourceType)`
- **ctor** `getRoleIndex()`
- **ctor** `getRoleIndex()`
- **ctor** `getSegmentCount()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldEnvironmentSpawnData(environmentIndex)`
- **ctor** `getWorldEnvironmentSpawnData(environmentIndex)`
- **ctor** `getWorldEnvironmentSpawnDataIndexes()`
- **ctor** `hasNext()`
- **ctor** `if(environmentAsset != null)`
- **ctor** `if(chunkRef == null)`
- **ctor** `if(keyReference != Integer.MIN_VALUE)`
- **ctor** `if(weightSum == 0.0D)`
- **ctor** `if(keyReference != Integer.MIN_VALUE)`
- **ctor** `if(weightSum <= 0.0D)`
- **ctor** `if(wasFullyPopulated)`
- **ctor** `if(!spawnable)`
- **ctor** `isFullyPopulated()`
- **ctor** `isOnSpawnCooldown()`
- **ctor** `iterator()`
- **ctor** `markProcessedAsUnspawnable()`
- **ctor** `next()`
- **ctor** `nextDouble()`
- **ctor** `nextUnspawnableChunk()`
- **ctor** `pickRandomChunk(worldEnvironmentSpawnData, npcSpawnStat, worldData, chunkStore)`
- **method** `Ref<ChunkStore> pickRandomChunk(@Nonnull WorldEnvironmentSpawnData spawnData, @Nonnull WorldNPCSpawnStat stat, @Nonnull WorldSpawnData worldSpawnData, @Nonnull Store<ChunkStore> store)`  
  _private_
- **ctor** `pickRandomSpawnNPCStat(componentAccessor)`
- **ctor** `recalculateWorldCount()`
- **ctor** `saveIteratorPosition()`
- **ctor** `setFullyPopulated(fullyPopulated)`
- **ctor** `setIgnoreFullyPopulated(true)`
- **ctor** `setLastSpawn(0L)`
- **ctor** `setUnspawnable(true)`
- **ctor** `setUnspawnable(unspawnable)`
- **ctor** `spawnWeight()`
- **ctor** `spawnWeight()`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `toNanos()`
- **ctor** `trackNPC(environmentIndex, roleIndex, flockSize, world, componentAccessor)`
- **ctor** `updateSpawnability()`
- **ctor** `while(npcSpawnStat == null)`
- **method** `public WorldSpawningSystem(@Nonnull ResourceType<EntityStore, WorldSpawnData> worldSpawnDataResourceType, @Nonnull ComponentType<ChunkStore, ChunkSpawnData> chunkSpawnDataComponentType, @Nonnull ComponentType<ChunkStore, ChunkSpawnedNPCData> chunkSpawnedNPCDataComponentType, @Nonnull ComponentType<ChunkStore, SpawnJobData> spawnJobDataComponentType)`

