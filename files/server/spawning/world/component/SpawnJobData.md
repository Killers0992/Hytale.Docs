# server/spawning/world/component/SpawnJobData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/component/SpawnJobData.java`

## Types

### class `SpawnJobData`

```java
public class SpawnJobData implements Component<ChunkStore> /* */
```

#### Fields

- `int budgetUsed`  
  _private_
- `Environment environment`  
  _private_
- `int environmentIndex`  
  _private_
- `FlockAsset flockAsset`  
  _private_
- `int flockSize`  
  _private_
- `boolean ignoreFullyPopulated`  
  _private_
- `int jobId`  
  _final_
- `int jobIdCounter`  
  _static_
- `Object2IntMap<SpawnRejection> rejectionMap`  
  _final_
- `int roleIndex`  
  _private_
- `int spansSuccess`  
  _private_
- `int spansTried`  
  _private_
- `SpawnWrapper<?> spawnConfig`  
  _private_
- `int spawnConfigIndex`  
  _private_
- `boolean spawnFrozen`  
  _private_
- `SpawningContext spawningContext`  
  _final_
- `SuppressionSpanHelper suppressionSpanHelper`  
  _final_
- `boolean terminated`  
  _private_
- `int totalBudgetUsed`  
  _private_
- `int totalColumnsBlocked`  
  _private_
- `int totalColumnsTested`  
  _private_

#### Methods / Constructors

- **method** `void adjustBudgetUsed(int amount)`  
  _public_
- **method** `Component<ChunkStore> clone()`  
  _public_
- **method** `int getBudgetUsed()`  
  _public_
- **method** `SpawnJobData> getComponentType()`
- **method** `Environment getEnvironment()`  
  _public_
- **method** `int getEnvironmentIndex()`  
  _public_
- **method** `FlockAsset getFlockAsset()`  
  _public_
- **method** `int getFlockSize()`  
  _public_
- **method** `int getJobId()`  
  _public_
- **method** `Object2IntMap<SpawnRejection> getRejectionMap()`  
  _public_
- **method** `int getRoleIndex()`  
  _public_
- **method** `int getSpansSuccess()`  
  _public_
- **method** `int getSpansTried()`  
  _public_
- **method** `SpawnWrapper<?> getSpawnConfig()`  
  _public_
- **method** `int getSpawnConfigIndex()`  
  _public_
- **ctor** `getSpawnIndex()`
- **method** `SpawningContext getSpawningContext()`  
  _public_
- **ctor** `getSpawnJobDataComponentType()`
- **method** `SuppressionSpanHelper getSuppressionSpanHelper()`  
  _public_
- **method** `int getTotalBudgetUsed()`  
  _public_
- **method** `int getTotalColumnsBlocked()`  
  _public_
- **method** `int getTotalColumnsTested()`  
  _public_
- **method** `void incrementSpansSuccess()`  
  _public_
- **method** `void incrementSpansTried()`  
  _public_
- **method** `void incrementTotalColumnsBlocked()`  
  _public_
- **method** `void incrementTotalColumnsTested()`  
  _public_
- **method** `void init(int roleIndex, Environment environment, int environmentIndex, @Nonnull SpawnWrapper<?> spawnConfig, FlockAsset flockDefinition, int flockSize)`  
  _public_
- **method** `boolean isIgnoreFullyPopulated()`  
  _public_
- **method** `boolean isSpawnFrozen()`  
  _public_
- **method** `boolean isTerminated()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `void setBudgetUsed(int budgetUsed)`  
  _public_
- **method** `void setIgnoreFullyPopulated(boolean ignoreFullyPopulated)`  
  _public_
- **method** `void setSpawnFrozen(boolean spawnFrozen)`  
  _public_
- **method** `new SpawningContext()`
- **method** `new SuppressionSpanHelper()`
- **method** `void terminate()`  
  _public_
- **method** `new UnsupportedOperationException("Not implemented!")`

