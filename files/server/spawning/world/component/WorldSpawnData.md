# server/spawning/world/component/WorldSpawnData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/component/WorldSpawnData.java`

## Types

### class `WorldSpawnData`

```java
public class WorldSpawnData implements Resource<EntityStore> /* */
```

#### Fields

- `int activeSpawnJobs`  
  _private_
- `int actualNPCs`  
  _private_
- `int chunkCount`  
  _private_
- `long chunkIndex`  
  _final_
- `Environment env`
- `int environmentIndex`  
  _final_
- `EnvironmentSpawnParameters envSpawnParameters`
- `double expectedNPCs`  
  _private_
- `double expectedNPCsInEmptyEnvironments`  
  _private_
- `return false`
- `return false`
- `return false`
- `HytaleLogger LOGGER`  
  _final_
- `int moonPhase`
- `WorldEnvironmentSpawnData newWorldEnvironmentSpawnData`
- `return newWorldEnvironmentSpawnData`
- `return newWorldEnvironmentSpawnData`
- `return null`
- `ObjectIterator<WorldEnvironmentSpawnData> objectIterator`
- `ObjectIterator<WorldEnvironmentSpawnData> objectIterator`
- `int segmentCount`  
  _private_
- `SpiralIterator spiralIterator`  
  _final_
- `WorldEnvironmentSpawnData stats`
- `WorldEnvironmentSpawnData stats`
- `WorldEnvironmentSpawnData stats`
- `WorldEnvironmentSpawnData stats`
- `int totalSpawnJobBudgetUsed`  
  _private_
- `int totalSpawnJobsCompleted`  
  _private_
- `int trackedCountFromJobs`  
  _private_
- `return true`
- `return true`
- `boolean unspawnable`  
  _private_
- `ArrayDeque<UnspawnableEntry> unspawnableProcessingQueue`  
  _final_
- `Int2ObjectMap<WorldEnvironmentSpawnData> worldEnvironmentSpawnData`  
  _final_
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **method** `void addCompletedSpawnJob(int budgetUsed)`  
  _public_
- **method** `void adjustActiveSpawnJobs(int amount, int trackedCount)`  
  _public_
- **method** `void adjustChunkCount(int amount)`  
  _public_
- **method** `void adjustSegmentCount(int amount)`  
  _public_
- **method** `double averageSegmentCount()`  
  _public_
- **method** `Resource<EntityStore> clone()`  
  _public_
- **ctor** `computeIfAbsent(environmentIndex, envIndex -> { /* */ WorldEnvironmentSpawnData newWorldEnvironmentSpawnData = new WorldEnvironmentSpawnData(envIndex)`
- **ctor** `forEach(consumer)`
- **method** `void forEachEnvironmentSpawnData(Consumer<WorldEnvironmentSpawnData> consumer)`  
  _public_
- **ctor** `forEnclosingClass()`
- **ctor** `get(environmentIndex)`
- **ctor** `get(environmentIndex)`
- **method** `int getActiveSpawnJobs()`  
  _public_
- **method** `int getActualNPCs()`  
  _public_
- **ctor** `getActualNPCs()`
- **ctor** `getAsset(envIndex)`
- **method** `int getChunkCount()`  
  _public_
- **method** `long getChunkIndex()`  
  _public_
- **method** `int getEnvironmentIndex()`  
  _public_
- **method** `double getExpectedNPCs()`  
  _public_
- **ctor** `getExpectedNPCs()`
- **ctor** `getExpectedNPCs()`
- **method** `double getExpectedNPCsInEmptyEnvironments()`  
  _public_
- **ctor** `getMoonPhase()`
- **method** `WorldEnvironmentSpawnData getOrCreateWorldEnvironmentSpawnData(int environmentIndex, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getOrCreateWorldEnvironmentSpawnData(environmentIndex, world, componentAccessor)`
- **method** `WorldSpawnData> getResourceType()`
- **method** `SpiralIterator getSpiralIterator()`  
  _public_
- **method** `int getTotalSpawnJobBudgetUsed()`  
  _public_
- **method** `int getTotalSpawnJobsCompleted()`  
  _public_
- **method** `int getTrackedCountFromJobs()`  
  _public_
- **method** `WorldEnvironmentSpawnData getWorldEnvironmentSpawnData(int environmentIndex)`  
  _public_
- **method** `int[] getWorldEnvironmentSpawnDataIndexes()`  
  _public_
- **ctor** `getWorldEnvironmentSpawnParameters(envIndex)`
- **ctor** `getWorldSpawnDataResourceType()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `boolean hasUnprocessedUnspawnableChunks()`  
  _public_
- **ctor** `if(envSpawnParameters == null)`
- **ctor** `if(stats == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `isEmpty()`
- **method** `boolean isUnspawnable()`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `UnspawnableEntry nextUnspawnableChunk()`  
  _public_
- **ctor** `poll()`
- **method** `void queueUnspawnableChunk(int environmentIndex, long chunkIndex)`  
  _public_
- **ctor** `recalculateWeight(moonPhase)`
- **method** `void recalculateWorldCount()`  
  _public_
- **ctor** `resetUnspawnable()`
- **method** `void setUnspawnable(boolean unspawnable)`  
  _public_
- **method** `new SpiralIterator()`
- **ctor** `toIntArray()`
- **ctor** `trackDespawn(roleIndex, npcCount)`
- **method** `boolean trackNPC(int environmentIndex, int roleIndex, int npcCount, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `trackSpawn(roleIndex, npcCount)`
- **method** `public UnspawnableEntry(int environmentIndex, long chunkIndex)`
- **method** `new UnsupportedOperationException("Not implemented!")`
- **method** `boolean untrackNPC(int environmentIndex, int roleIndex, int npcCount)`  
  _public_
- **ctor** `updateNPCs(config, world)`
- **method** `void updateSpawnability()`  
  _public_

### class `UnspawnableEntry`

```java
static class UnspawnableEntry
```

#### Fields

- `long chunkIndex`  
  _final_
- `int environmentIndex`  
  _final_

#### Methods / Constructors

- **method** `long getChunkIndex()`  
  _public_
- **method** `int getEnvironmentIndex()`  
  _public_
- **method** `public UnspawnableEntry(int environmentIndex, long chunkIndex)`

