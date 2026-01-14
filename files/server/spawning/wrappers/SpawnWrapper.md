# server/spawning/wrappers/SpawnWrapper.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/wrappers/SpawnWrapper.java`

## Types

### class `SpawnWrapper`

```java
abstract class SpawnWrapper extends NPCSpawn> /* */
```

#### Fields

- `BlockChunk blockChunk`
- `double[] dayTimeRange`
- `double[] dayTimeRange`
- `NPCSpawn.DespawnParameters despawnParams`
- `return false`
- `Set<String> invalidNPCs`  
  _final_
- `LightRangePredicate lightRangePredicate`  
  _final_
- `int[] moonPhaseRange`
- `int[] moonPhaseRange`
- `String name`
- `NPCPlugin npcModule`
- `int roleIndex`
- `Int2ObjectMap<RoleSpawnParameters> roles`  
  _protected_
- `Int2ObjectOpenHashMap<RoleSpawnParameters> roles`
- `T spawn`  
  _final_
- `int spawnBlockSet`
- `int spawnIndex`  
  _final_
- `SpawningPlugin spawningModule`
- `Store<EntityStore> store`
- `boolean withinTimeRange`
- `boolean withinTimeRange`
- `World world`
- `WorldTimeResource worldTimeResource`
- `WorldTimeResource worldTimeResource`

#### Methods / Constructors

- **ctor** `add(name)`
- **ctor** `addRoles()`
- **method** `void addRoles()`  
  _private_
- **ctor** `contains(name)`
- **ctor** `for(LightType lightType : LightType.VALUES)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getBlockChunk()`
- **ctor** `getDayTimeRange()`
- **ctor** `getDayTimeRange()`
- **ctor** `getDespawnParameters()`
- **ctor** `getId()`
- **ctor** `getIndex(name)`
- **method** `LightRangePredicate getLightRangePredicate()`  
  _public_
- **ctor** `getMoonPhaseRange()`
- **ctor** `getMoonPhaseRange()`
- **method** `Int2ObjectMap<RoleSpawnParameters> getRoles()`  
  _public_
- **method** `T getSpawn()`  
  _public_
- **method** `IntSet getSpawnBlockSet(int roleIndex)`  
  _public_
- **ctor** `getSpawnBlockSetIndex()`
- **method** `int getSpawnFluidTag(int roleIndex)`  
  _public_
- **ctor** `getSpawnFluidTagIndex()`
- **method** `int getSpawnIndex()`  
  _public_
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **method** `boolean hasInvalidNPC(String name)`  
  _public_
- **ctor** `if(roleIndex < 0)`
- **method** `new Int2ObjectOpenHashMap()`
- **ctor** `isDayTimeWithinRange(dayTimeRange[0], dayTimeRange[1])`
- **ctor** `isDayTimeWithinRange(dayTimeRange[0], dayTimeRange[1])`
- **method** `new LightRangePredicate()`
- **ctor** `put(roleIndex, roleEntry)`
- **method** `boolean shouldDespawn(@Nonnull World world, @Nonnull WorldTimeResource timeManager)`  
  _public_
- **method** `boolean spawnParametersMatch(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `public SpawnWrapper(int spawnIndex, @Nonnull T spawn)`
- **ctor** `trim()`
- **method** `boolean withinLightRange(@Nonnull SpawningContext spawningContext)`  
  _public_

