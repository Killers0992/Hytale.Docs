# server/npc/role/support/WorldSupport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/WorldSupport.java`

## Types

### class `WorldSupport`

```java
public class WorldSupport
```

#### Fields

- `Attitude attitude`
- `return attitude`
- `return attitude`
- `double ATTITUDE_CACHE_CLEAR_FREQUENCY`  
  _final_
- `Int2ObjectMap<Attitude> attitudeCache`  
  _protected_
- `int attitudeGroup`  
  _final_
- `ItemAttitudeMap attitudeMap`
- `Int2ObjectMap<AttitudeMemoryEntry> attitudeOverrideMemory`  
  _protected_
- `AttitudeView attitudeView`  
  _protected_
- `Blackboard> BLACKBOARD_RESOURCE_TYPE`
- `IntList blackboardBlockSets`
- `BlockChunk blockChunkComponent`
- `Int2ObjectMap<BlockTarget> blockSensorCachedTargets`  
  _protected_
- `String blockToPlace`  
  _protected_
- `int cachedEnvironmentId`  
  _protected_
- `Int2ObjectOpenHashMap<BlockTarget> cachedTargets`
- `int cachedWeatherIndex`  
  _protected_
- `int changeCount`  
  _protected_
- `Ref<ChunkStore> chunkRef`
- `Store<ChunkStore> chunkStore`
- `Attitude defaultNPCAttitude`  
  _final_
- `Attitude defaultPlayerAttitude`  
  _final_
- `AttitudeMemoryEntry entry`
- `AttitudeMemoryEntry entry`
- `int environmentId`
- `int environmentIdChangeCount`  
  _protected_
- `return false`
- `return false`
- `return false`
- `return false`
- `int[] groups`
- `return groups`
- `int i`
- `int i`
- `int i`
- `int index`
- `ObjectIterator<Int2ObjectMap.Entry<BlockTarget>> it`
- `int itemAttitudeGroup`  
  _final_
- `ObjectIterator<AttitudeMemoryEntry> iterator`
- `boolean newPathRequested`  
  _protected_
- `Int2ObjectMap.Entry<BlockTarget> next`
- `double nextAttitudeCacheClear`  
  _protected_
- `NPCEntity npcComponent`
- `NPCGroup> npcGroups`
- `return null`
- `return null`
- `return null`
- `NPCEntity parent`  
  _final_
- `boolean requested`
- `return requested`
- `Vector3d[] searchRayCachedPositions`  
  _protected_
- `String tagSet`
- `int targetId`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `int weatherChangeCount`  
  _protected_
- `WeatherResource weatherResource`
- `World world`

#### Methods / Constructors

- **ctor** `addBlackboardBlockTypeSets(blackboardBlockSets)`
- **ctor** `allocateSearchRayPositionSlots()`
- **ctor** `assign(Vector3d.MIN)`
- **ctor** `assign(Vector3d.MIN)`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `boolean consumeNewPathRequested()`  
  _public_
- **method** `int[] createTagSetIndexArray(@Nullable String[] tagSets)`  
  _static_
- **ctor** `fastIterator(this.blockSensorCachedTargets)`
- **ctor** `for(int i = 0; i < blackboardBlockSets.size()`
- **ctor** `for(Vector3d cachedPosition : this.searchRayCachedPositions)`
- **ctor** `for(int group : groups)`
- **ctor** `for(int i = 0; i < tagSets.length; i++)`
- **ctor** `for(int i = 0; i < this.searchRayCachedPositions.length; i++)`
- **ctor** `get(blockSet)`
- **ctor** `getAssetMap()`
- **method** `Attitude getAttitude(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getAttitude(this.parent, item)`
- **ctor** `getAttitudeGroup(support)`
- **method** `int getAttitudeGroup()`  
  _public_
- **ctor** `getAttitudeOverride()`
- **method** `String getBlockToPlace()`  
  _public_
- **ctor** `getBlockTypeBlackboardBlockSets()`
- **method** `BlockTarget getCachedBlockTarget(int blockSet)`  
  _public_
- **method** `Vector3d getCachedSearchRayPosition(int id)`  
  _public_
- **ctor** `getChunkRef()`
- **method** `int getCurrentWeatherIndex(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getDefaultNPCAttitude(support)`
- **method** `Attitude getDefaultNPCAttitude()`  
  _public_
- **ctor** `getDefaultPlayerAttitude(support)`
- **method** `Attitude getDefaultPlayerAttitude()`  
  _public_
- **method** `int getEnvironmentId(@Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getEnvironmentId(componentAccessor)`
- **ctor** `getForcedWeatherIndex()`
- **ctor** `getIndex(tagSet)`
- **method** `Attitude getItemAttitude(@Nullable ItemStack item)`  
  _public_
- **ctor** `getItemAttitudeGroup(support)`
- **method** `int getItemAttitudeGroup()`  
  _public_
- **ctor** `getItemAttitudeMap()`
- **method** `Attitude getOverriddenAttitude(Ref<EntityStore> target)`  
  _public_
- **ctor** `getPlayerGroupID()`
- **ctor** `getResourceType()`
- **ctor** `getRoleIndex()`
- **ctor** `getStore()`
- **ctor** `getWeatherIndexForEnvironment(environmentId)`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **method** `boolean hasRequestedNewPath()`  
  _public_
- **method** `boolean hasTagInGroup(int group, int tag)`  
  _static_
- **method** `return hasTagInGroup(group, targetId)`
- **ctor** `if(this.attitudeView == null)`
- **ctor** `if(this.attitudeCache != null)`
- **ctor** `if(this.environmentIdChangeCount != this.changeCount)`
- **ctor** `if(this.weatherChangeCount != this.changeCount)`
- **ctor** `if(this.cachedWeatherIndex != 0)`
- **ctor** `if(environmentId == Integer.MIN_VALUE)`
- **ctor** `if(npcComponent != null)`
- **ctor** `if(this.searchRayCachedPositions != null)`
- **method** `new IllegalArgumentException("Unknown npc group! " + tagSet)`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `new Int2ObjectOpenHashMap()`
- **method** `boolean isGroupMember(int parentRoleIndex, @Nonnull Ref<EntityStore> ref, @Nullable int[] groups, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `boolean isGroupMember(int parentRoleIndex, @Nullable Ref<EntityStore> ref, int group, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `next()`
- **method** `void overrideAttitude(Ref<EntityStore> target, Attitude attitude, double duration)`  
  _public_
- **method** `void postRoleBuilt(@Nonnull BuilderSupport support)`  
  _public_
- **ctor** `remove()`
- **method** `void requestNewPath()`  
  _public_
- **method** `void requireAttitudeCache()`  
  _public_
- **ctor** `reset(this.parent)`
- **ctor** `reset(this.parent)`
- **method** `void resetAllBlockSensors()`  
  _public_
- **ctor** `resetAllBlockSensors()`
- **method** `void resetAllCachedSearchRayPositions()`  
  _public_
- **method** `void resetBlockSensorFoundBlock(int blockSet)`  
  _public_
- **method** `void resetCachedSearchRayPosition(int id)`  
  _public_
- **ctor** `resetCachedSearchRayPosition(i)`
- **method** `void setBlockToPlace(String block)`  
  _public_
- **ctor** `tagInSet(group, tag)`
- **method** `void tick(float dt)`  
  _public_
- **ctor** `tick(dt)`
- **ctor** `trim()`
- **method** `void unloaded()`  
  _public_
- **method** `public WorldSupport(NPCEntity parent, @Nonnull BuilderRole builder, @Nonnull BuilderSupport support)`

