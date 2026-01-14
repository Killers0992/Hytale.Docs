# server/spawning/world/WorldNPCSpawnStat.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/WorldNPCSpawnStat.java`

## Types

### class `WorldNPCSpawnStat`

```java
public class WorldNPCSpawnStat
```

#### Fields

- `int actual`  
  _private_
- `BuilderInfo builderInfo`
- `WeakReference<BuilderInfo> builderInfoReference`  
  _private_
- `double expected`  
  _private_
- `int failedJobCount`  
  _private_
- `int failedJobTotalBudget`  
  _private_
- `return false`
- `return false`
- `return false`
- `FlockAsset flockDefinition`
- `int minSpawnSize`  
  _private_
- `NPCPlugin npcModule`
- `Object2IntMap<SpawnRejection> rejections`  
  _final_
- `int roleIndex`  
  _final_
- `double slotsLeft`
- `int spansSuccess`  
  _private_
- `int spansTried`  
  _private_
- `RoleSpawnParameters spawnParams`  
  _final_
- `WorldSpawnWrapper spawnWrapper`  
  _final_
- `int successfulJobCount`  
  _private_
- `int successfulJobTotalBudget`  
  _private_
- `return true`
- `boolean unspawnable`  
  _private_
- `double weight`  
  _final_
- `World world`  
  _final_

#### Methods / Constructors

- **method** `void adjustActual(int count)`  
  _public_
- **method** `public CountOnly(int roleIndex)`
- **ctor** `for(SpawnRejection rejection : SpawnRejection.VALUES)`
- **ctor** `get()`
- **ctor** `get()`
- **method** `int getActual()`  
  _public_
- **method** `int getAvailableSlots()`  
  _public_
- **method** `int getAvailableSlots()`  
  _public_
- **method** `double getExpected()`  
  _public_
- **method** `int getFailedJobCount()`  
  _public_
- **method** `int getFailedJobTotalBudget()`  
  _public_
- **ctor** `getFlockDefinition()`
- **ctor** `getInt(rejection)`
- **ctor** `getMinFlockSize()`
- **method** `double getMissingCount(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `double getMissingCount(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getMoonPhaseWeightModifier(moonPhase)`
- **method** `int getRejectionCount(SpawnRejection rejection)`  
  _public_
- **ctor** `getRoleBuilderInfo(this.roleIndex)`
- **method** `int getRoleIndex()`  
  _public_
- **method** `int getSpansSuccess()`  
  _public_
- **method** `int getSpansTried()`  
  _public_
- **method** `RoleSpawnParameters getSpawnParams()`  
  _public_
- **method** `WorldSpawnWrapper getSpawnWrapper()`  
  _public_
- **method** `int getSuccessfulJobCount()`  
  _public_
- **method** `int getSuccessfulJobTotalBudget()`  
  _public_
- **ctor** `getWeight()`
- **method** `double getWeight(int moonPhase)`  
  _public_
- **method** `double getWeight(int moonPhase)`  
  _public_
- **ctor** `if(success)`
- **ctor** `if(builderInfo == null)`
- **ctor** `if(flockDefinition == null)`
- **method** `boolean isSpawnable()`  
  _private_
- **method** `boolean isUnspawnable()`  
  _public_
- **ctor** `max(this.expected - this.actual, 0.0D)`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `recomputeSpawnSize()`
- **method** `void recomputeSpawnSize()`  
  _private_
- **method** `void resetUnspawnable()`  
  _public_
- **method** `void setExpected(double expected)`  
  _public_
- **method** `void setUnspawnable(boolean unspawnable)`  
  _public_
- **ctor** `super(roleIndex)`
- **ctor** `testAndValidateRole(builderInfo)`
- **method** `void updateSpawnStats(int spansTried, int spansSuccess, int budgetUsed, @Nonnull Object2IntMap<SpawnRejection> rejections, boolean success)`  
  _public_
- **method** `public WorldNPCSpawnStat(int roleIndex, WorldSpawnWrapper spawnWrapper, @Nonnull RoleSpawnParameters spawnParams, World world)`
- **method** `private WorldNPCSpawnStat(int roleIndex)`

### class `CountOnly`

```java
static class CountOnly extends WorldNPCSpawnStat
```

#### Methods / Constructors

- **method** `public CountOnly(int roleIndex)`
- **method** `int getAvailableSlots()`  
  _public_
- **method** `double getMissingCount(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `double getWeight(int moonPhase)`  
  _public_
- **ctor** `super(roleIndex)`

