# server/spawning/world/WorldEnvironmentSpawnData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/world/WorldEnvironmentSpawnData.java`

## Types

### class `WorldEnvironmentSpawnData`

```java
public class WorldEnvironmentSpawnData
```

#### Fields

- `int actualNPCs`  
  _private_
- `Set<Ref<ChunkStore>> chunkRefSet`  
  _final_
- `double density`  
  _private_
- `Int2ObjectMap.Entry<RoleSpawnParameters> entry`
- `int environmentIndex`  
  _final_
- `double expectedNPCs`  
  _private_
- `boolean fullyPopulated`  
  _private_
- `double K_COLUMNS`  
  _final_
- `Int2ObjectMap<RoleSpawnParameters> npcs`
- `Int2ObjectMap<WorldNPCSpawnStat> npcStatMap`  
  _final_
- `ObjectIterator<Int2ObjectMap.Entry<RoleSpawnParameters>> objectIterator`
- `ObjectIterator<WorldNPCSpawnStat> objectIterator`
- `ObjectIterator<WorldNPCSpawnStat> objectIterator`
- `ObjectIterator<WorldNPCSpawnStat> objectIterator`
- `int segmentCount`  
  _private_
- `double segmentsPerWeightUnit`
- `WorldNPCSpawnStat stat`
- `WorldNPCSpawnStat stat`
- `WorldNPCSpawnStat stat`
- `WorldNPCSpawnStat stat`
- `WorldNPCSpawnStat stat`
- `WorldNPCSpawnStat stat`
- `double sumOfWeights`  
  _private_
- `boolean unspawnable`  
  _private_
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `add(ref)`
- **method** `void addChunk(@Nonnull Ref<ChunkStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void addNPC(int roleIndex, @Nonnull WorldSpawnWrapper spawnWrapper, @Nonnull RoleSpawnParameters spawnParams, @Nonnull World world, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `adjustActual(npcCount)`
- **ctor** `adjustActual(-npcCount)`
- **method** `void adjustSegmentCount(int delta)`  
  _public_
- **ctor** `clear()`
- **method** `void clearNPCs()`  
  _public_
- **ctor** `CountOnly(roleNameIndex)`
- **ctor** `for(Ref<ChunkStore> chunkRef : this.chunkRefSet)`
- **ctor** `forEach(consumer::accept)`
- **method** `void forEachNpcStat(@Nonnull IntObjectConsumer<WorldNPCSpawnStat> consumer)`  
  _public_
- **ctor** `get(roleIndex)`
- **ctor** `get(roleNameIndex)`
- **ctor** `get(roleNameIndex)`
- **ctor** `getActual()`
- **method** `int getActualNPCs()`  
  _public_
- **method** `Set<Ref<ChunkStore>> getChunkRefSet()`  
  _public_
- **method** `int getEnvironmentIndex()`  
  _public_
- **method** `double getExpectedNPCs()`  
  _public_
- **method** `Int2ObjectMap<WorldNPCSpawnStat> getNpcStatMap()`  
  _public_
- **ctor** `getRoles()`
- **method** `int getSegmentCount()`  
  _public_
- **ctor** `getWeight(moonPhase)`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **method** `boolean hasNPCs()`  
  _public_
- **ctor** `if(stat == null)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isEmpty()`  
  _public_
- **ctor** `isEmpty()`
- **method** `boolean isFullyPopulated()`  
  _public_
- **method** `boolean isUnspawnable()`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `WorldNPCSpawnStat pickRandomSpawnNPCStat(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `put(roleNameIndex, stat)`
- **method** `void recalculateWeight(int moonPhase)`  
  _public_
- **ctor** `remove(roleIndex)`
- **ctor** `remove(ref)`
- **method** `void removeChunk(@Nonnull Ref<ChunkStore> ref, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `void removeNPC(int roleIndex, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `requireNonNull(consumer)`
- **ctor** `resetUnspawnable()`
- **method** `void resetUnspawnable()`  
  _public_
- **ctor** `resetUnspawnable()`
- **ctor** `resetUnspawnable()`
- **method** `void setDensity(double density, @Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void setFullyPopulated(boolean fullyPopulated)`  
  _public_
- **method** `void setUnspawnable(boolean unspawnable)`  
  _public_
- **method** `double spawnWeight()`  
  _public_
- **method** `void trackDespawn(int roleNameIndex, int npcCount)`  
  _public_
- **method** `void trackSpawn(int roleNameIndex, int npcCount)`  
  _public_
- **ctor** `updateDensity(density)`
- **ctor** `updateExpectedNPCs(moonPhase)`
- **method** `void updateExpectedNPCs(int moonPhase)`  
  _public_
- **method** `void updateNPCs(WorldSpawnWrapper spawnWrapper, World world)`  
  _public_
- **method** `void updateSpawnStats(int roleIndex, int spansTried, int spansSuccess, int budgetUsed, @Nonnull Object2IntMap<SpawnRejection> rejections, boolean success)`  
  _public_
- **ctor** `updateSpawnStats(spansTried, spansSuccess, budgetUsed, rejections, success)`
- **method** `public WorldEnvironmentSpawnData(int environmentIndex, double density)`
- **method** `public WorldEnvironmentSpawnData(int index)`

