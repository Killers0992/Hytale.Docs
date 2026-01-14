# server/npc/role/support/PositionCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/role/support/PositionCache.java`

## Types

### class `PositionCache`

```java
public class PositionCache
```

#### Fields

- `BlockType> assetMap`
- `boolean blocking`
- `return blocking`
- `Int2ObjectMap<IntSet> blockSets`
- `BoundingBox> BOUNDING_BOX_COMPONENT_TYPE`
- `Box boundingBox`
- `BoundingBox boundingBoxComponent`
- `BoundingBox boundingBoxComponent`
- `boolean cached`
- `boolean cached`
- `float cacheTTL`  
  _private_
- `WorldChunk chunk`  
  _public_
- `boolean couldBreathe`  
  _private_
- `int count`
- `int count`
- `Vector3d dir`  
  _final_
- `double dist2`
- `double dotProduct`
- `List<Ref<EntityStore>> droppedItems`  
  _final_
- `int droppedItemsSize`
- `< droppedItemsSize`
- `double dx`
- `double dy`
- `double dz`
- `List<Consumer<Role>> externalRegistrations`  
  _final_
- `float eyeHeight`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `Object2ByteMap<Ref<EntityStore>> friendlyFireCache`  
  _final_
- `String FUNCTION_CAN_BE_ONLY_CALLED_WHILE_CONFIGURING_POSITION_CACHE`  
  _final_
- `return hasLineOfSight`
- `boolean hasLineOfSight`
- `return hasLineOfSight`
- `int index`
- `Object2ByteMap<Ref<EntityStore>> inverseLineOfSightCache`  
  _final_
- `ComponentAccessor<EntityStore>> IS_VALID_NPC`
- `ComponentAccessor<EntityStore>> IS_VALID_PLAYER`
- `boolean isBenchmarking`  
  _private_
- `boolean isConfiguring`  
  _private_
- `ItemComponent> ITEM_COMPONENT_TYPE`
- `ItemComponent itemComponent`
- `Ref<EntityStore> itemEntityRef`
- `return itemEntityRef`
- `TransformComponent itemEntityTransformComponent`
- `Object2ByteMap<Ref<EntityStore>> lineOfSightCache`  
  _final_
- `LineOfSightBuffer lineOfSightComputeBuffer`  
  _final_
- `LineOfSightEntityBuffer lineOfSightEntityComputeBuffer`  
  _final_
- `float LOS_CACHE_TTL_MAX_SECONDS`  
  _final_
- `float LOS_CACHE_TTL_MIN_SECONDS`  
  _final_
- `double maxDroppedItemDistance`  
  _private_
- `int maxSpawnBeaconDistance`  
  _private_
- `double maxSpawnMarkerDistance`  
  _private_
- `double MIN_LOS_BLOCKING_DISTANCE_SQUARED`  
  _final_
- `Vector2d minMax`  
  _final_
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `ModelComponent modelComponent`
- `EntityList npcs`  
  _protected_
- `return null`
- `return null`
- `int opaqueBlockSet`  
  _private_
- `IntSet opaqueSet`  
  _public_
- `IntSet opaqueSet`
- `double ox`
- `Player playerComponent`
- `EntityList players`  
  _protected_
- `PlayerSettings playerSettingsComponent`
- `Vector3d pos`  
  _final_
- `Vector3d position`
- `Vector3d position`
- `Vector3d position`
- `float POSITION_CACHE_TTL_SECONDS`  
  _final_
- `float positionCacheNextUpdate`  
  _private_
- `double px`
- `double py`
- `double pz`
- `boolean result`  
  _public_
- `Role role`  
  _final_
- `RoleStats roleStats`
- `RoleStats roleStats`
- `RoleStats roleStats`
- `RoleStats roleStats`
- `RoleStats roleStats`
- `RoleStats roleStats`
- `RoleStats roleStats`
- `List<Ref<EntityStore>> spawnBeacons`  
  _final_
- `List<Ref<EntityStore>> spawnMarkers`  
  _final_
- `double squaredDistance`
- `double squaredLength`
- `long start`
- `double sx`
- `double sy`
- `double sz`
- `ModelComponent targetModelComponent`
- `Vector3d targetPosition`
- `TransformComponent targetTransformComponent`
- `TransformComponent targetTransformComponent`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `return true`
- `return true`
- `double tx`
- `double ty`
- `double tz`
- `int value`
- `int value`
- `int value`
- `int value`
- `int value`
- `int value`
- `World world`  
  _public_
- `World world`

#### Methods / Constructors

- **ctor** `add(registration)`
- **method** `void addExternalPositionCacheRegistration(Consumer<Role> registration)`  
  _public_
- **ctor** `assign(sx, sy, sz)`
- **ctor** `assign(tx - sx, ty - sy, tz - sz)`
- **ctor** `ceil(v)`
- **ctor** `ceil(v)`
- **ctor** `ceil(v)`
- **ctor** `ceil(v)`
- **ctor** `ceil(v)`
- **ctor** `ceil(v)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clear(double tickTime)`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clearLineOfSightCache()`
- **ctor** `clearLineOfSightCache(tickTime)`
- **method** `void clearLineOfSightCache(double tickTime)`  
  _private_
- **ctor** `clearLineOfSightCache()`
- **method** `void clearLineOfSightCache()`  
  _private_
- **method** `void clearRefs()`  
  _public_
- **ctor** `clearRefs()`
- **ctor** `containsKey(targetRef)`
- **ctor** `containsKey(targetRef)`
- **ctor** `containsKey(targetRef)`
- **method** `boolean couldBreatheCached()`  
  _public_
- **ctor** `countEntitiesInRange(minRange, maxRange, maxCount + 1, filter, s, role, componentAccessor)`
- **ctor** `countEntitiesInRange(minRange, maxRange, maxCount - count + 1, filter, s, role, componentAccessor)`
- **method** `int countEntitiesInRange(double minRange, double maxRange, boolean findPlayers, @Nonnull QuadPredicate<S, Ref<EntityStore>, T, ComponentAccessor<EntityStore>> filter, S s, T t, ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `countEntitiesInRange(minRange, maxRange, 2147483647, filter, s, t, componentAccessor)`
- **ctor** `countEntitiesInRange(minRange, maxRange, 2147483647, filter, s, t, componentAccessor)`
- **ctor** `distanceSquaredTo(position)`
- **ctor** `dotProduct(dir.x, dir.y, dir.z, dx, dy, dz)`
- **ctor** `dotProduct(dx, dy, dz)`
- **method** `new EntityList(null, IS_VALID_PLAYER)`
- **method** `new EntityList(null, IS_VALID_NPC)`
- **method** `void finalizeConfiguration()`  
  _public_
- **ctor** `finalizeConfiguration()`
- **ctor** `finalizeConfiguration()`
- **ctor** `for(int index = 0; index < droppedItemsSize; index++)`
- **ctor** `forEachEntity(consumer, t, u, v, d, componentAccessor)`
- **ctor** `forEachEntityAvoidance(ignoredEntitiesForAvoidance, consumer, t, commandBuffer)`
- **ctor** `forEachEntityAvoidance(ignoredEntitiesForAvoidance, consumer, t, commandBuffer)`
- **ctor** `forEachEntityAvoidance(ignoredEntitiesForAvoidance, consumer, t, u, commandBuffer)`
- **ctor** `forEachEntityAvoidance(ignoredEntitiesForAvoidance, consumer, t, u, commandBuffer)`
- **method** `void forEachEntityInAvoidanceRange(@Nonnull Set<Ref<EntityStore>> ignoredEntitiesForAvoidance, @Nonnull TriConsumer<Ref<EntityStore>, T, CommandBuffer<EntityStore>> consumer, T t, CommandBuffer<EntityStore> commandBuffer)`
- **method** `void forEachEntityInAvoidanceRange(@Nonnull Set<Ref<EntityStore>> ignoredEntitiesForAvoidance, @Nonnull QuadConsumer<Ref<EntityStore>, T, U, CommandBuffer<EntityStore>> consumer, T t, U u, CommandBuffer<EntityStore> commandBuffer)`
- **ctor** `forEachEntityUnordered(maxDistance, predicate, consumer, t, u, v, r, componentAccessor)`
- **method** `void forEachNPCUnordered(double maxDistance, @Nonnull QuadPredicate<Ref<EntityStore>, T, U, ComponentAccessor<EntityStore>> predicate, @Nonnull QuadConsumer<Ref<EntityStore>, T, V, R> consumer, T t, U u, V v, R r, ComponentAccessor<EntityStore> componentAccessor)`
- **method** `void forEachPlayer(@Nonnull DoubleQuadObjectConsumer<Ref<EntityStore>, T, U, V> consumer, T t, U u, V v, double d, ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `get(index)`
- **ctor** `getAssetMap()`
- **ctor** `getBlockSets()`
- **ctor** `getBoundingBox()`
- **method** `Ref<EntityStore> getClosestDroppedItemInRange(@Nonnull Ref<EntityStore> ref, double minRange, double maxRange, @Nonnull QuadPredicate<S, Ref<EntityStore>, Role, ComponentAccessor<EntityStore>> filter, Role role, S s, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `getClosestEntityInRange(minRange, maxRange, filter, componentAccessor)`
- **ctor** `getClosestEntityInRange(minRange, maxRange, filter, componentAccessor)`
- **ctor** `getClosestEntityInRange(ignoredEntityReference, minRange, maxRange, filter, role, s, t, componentAccessor)`
- **method** `Ref<EntityStore> getClosestNPCInRange(double minRange, double maxRange, @Nonnull Predicate<Ref<EntityStore>> filter, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `Ref<EntityStore> getClosestPlayerInRange(double minRange, double maxRange, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `return getClosestPlayerInRange(minRange, maxRange, p -> true, componentAccessor)`
- **method** `Ref<EntityStore> getClosestPlayerInRange(double minRange, double maxRange, @Nonnull Predicate<Ref<EntityStore>> filter, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(itemEntityRef, ITEM_COMPONENT_TYPE)`
- **ctor** `getComponent(itemEntityRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, MODEL_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(targetRef, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, BOUNDING_BOX_COMPONENT_TYPE)`
- **ctor** `getComponent(ref, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `List<Ref<EntityStore>> getDroppedItemList()`  
  _public_
- **method** `List<Consumer<Role>> getExternalRegistrations()`  
  _public_
- **method** `double getMaxDroppedItemDistance()`  
  _public_
- **method** `int getMaxSpawnBeaconDistance()`  
  _public_
- **method** `double getMaxSpawnMarkerDistance()`  
  _public_
- **method** `EntityList getNpcs()`  
  _public_
- **method** `EntityList getPlayers()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **method** `Role getRole()`  
  _public_
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **ctor** `getRoleStats()`
- **method** `List<Ref<EntityStore>> getSpawnBeaconList()`  
  _public_
- **method** `List<Ref<EntityStore>> getSpawnMarkerList()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getX()`
- **ctor** `getY()`
- **ctor** `getY()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **ctor** `getZ()`
- **method** `boolean hasInverseLineOfSight(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean hasLineOfSight(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean hasLineOfSightInternal(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _private_
- **ctor** `hasLineOfSightInternal(ref, targetRef, componentAccessor)`
- **ctor** `hasLineOfSightInternal(ref, targetRef, componentAccessor)`
- **ctor** `hasLineOfSightInternal(targetRef, ref, componentAccessor)`
- **ctor** `if(roleStats != null)`
- **ctor** `if(useProjectedDistance)`
- **ctor** `if(itemComponent != null)`
- **ctor** `if(findPlayers)`
- **ctor** `if(findPlayers)`
- **ctor** `if(this.maxDroppedItemDistance < value)`
- **ctor** `if(this.maxSpawnMarkerDistance < value)`
- **ctor** `if(this.maxSpawnBeaconDistance < value)`
- **ctor** `if(targetModelComponent != null)`
- **ctor** `if(boundingBoxComponent != null)`
- **ctor** `if(cached)`
- **ctor** `if(this.isBenchmarking)`
- **ctor** `if(cached)`
- **ctor** `if(cached)`
- **ctor** `if(this.cacheTTL <= 0.0F)`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `new IllegalStateException("function can be only called while configuring PositionCache")`
- **method** `boolean isBenchmarking()`  
  _public_
- **method** `boolean isEntityCountInRange(double minRange, double maxRange, int minCount, int maxCount, boolean findPlayers, Role role, @Nonnull QuadPredicate<S, Ref<EntityStore>, Role, ComponentAccessor<EntityStore>> filter, S s, ComponentAccessor<EntityStore> componentAccessor)`
- **method** `boolean isFriendlyBlockingLineOfSight(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `new LineOfSightBuffer()`
- **method** `new LineOfSightEntityBuffer()`
- **method** `private LineOfSightEntityBuffer()`
- **ctor** `nanoTime()`
- **method** `new Object2ByteOpenHashMap()`
- **method** `new Object2ByteOpenHashMap()`
- **method** `new Object2ByteOpenHashMap()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList()`
- **method** `public PositionCache(@Nonnull Role role)`
- **ctor** `processEntitiesInRange(ref, this.npcs, minRange, maxRange, useProjectedDistance, ignoredEntityReference, role, filter, s, t, componentAccessor)`
- **ctor** `processEntitiesInRange(ref, this.players, minRange, maxRange, useProjectedDistance, ignoredEntityReference, role, filter, s, t, componentAccessor)`
- **method** `void processEntitiesInRange(@Nonnull Ref<EntityStore> ref, @Nonnull EntityList entities, double minRange, double maxRange, boolean useProjectedDistance, Ref<EntityStore> ignoredEntityReference, @Nonnull Role role, @Nonnull QuadPredicate<S, Ref<EntityStore>, Role, T> filter, S s, T t, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **method** `void processNPCsInRange(@Nonnull Ref<EntityStore> ref, double minRange, double maxRange, boolean useProjectedDistance, Ref<EntityStore> ignoredEntityReference, @Nonnull Role role, @Nonnull QuadPredicate<S, Ref<EntityStore>, Role, T> filter, S s, T t, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **method** `void processPlayersInRange(@Nonnull Ref<EntityStore> ref, double minRange, double maxRange, boolean useProjectedDistance, Ref<EntityStore> ignoredEntityReference, @Nonnull Role role, @Nonnull QuadPredicate<S, Ref<EntityStore>, Role, T> filter, S s, T t, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **ctor** `put(targetRef, hasLineOfSight ? 1 : 0)`
- **ctor** `put(targetRef, hasLineOfSight ? 1 : 0)`
- **ctor** `put(targetRef, blocking ? 1 : 0)`
- **ctor** `randomRange(0.0F, 0.2F)`
- **ctor** `randomRange(0.09F, 0.11F)`
- **method** `boolean rayIsIntersectingEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Vector3d pos, @Nonnull Vector3d dir, @Nonnull Vector2d minMax, double length2, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `requireDistanceAvoidance(value)`
- **ctor** `requireDistanceAvoidance(value)`
- **ctor** `requireDistanceSorted(value)`
- **ctor** `requireDistanceSorted(value)`
- **ctor** `requireDistanceUnsorted(value)`
- **ctor** `requireDistanceUnsorted(value)`
- **method** `void requireDroppedItemDistance(double value)`  
  _public_
- **method** `void requireEntityDistanceAvoidance(double v)`  
  _public_
- **method** `void requireEntityDistanceSorted(double v)`  
  _public_
- **method** `void requireEntityDistanceUnsorted(double v)`  
  _public_
- **ctor** `requireNonNull(world, "World can't be null in isLOS")`
- **method** `void requirePlayerDistanceAvoidance(double v)`  
  _public_
- **method** `void requirePlayerDistanceSorted(double v)`  
  _public_
- **method** `void requirePlayerDistanceUnsorted(double v)`  
  _public_
- **method** `void requireSpawnBeaconDistance(int value)`  
  _public_
- **method** `void requireSpawnMarkerDistance(double value)`  
  _public_
- **method** `void reset(boolean isConfiguring)`  
  _public_
- **ctor** `reset()`
- **ctor** `reset()`
- **method** `void resetPositionCacheNextUpdate()`  
  _public_
- **ctor** `return(count >= minCount && count <= maxCount)`
- **method** `void setBenchmarking(boolean benchmarking)`  
  _public_
- **method** `void setCouldBreathe(boolean couldBreathe)`  
  _public_
- **method** `void setOpaqueBlockSet(int blockSet)`  
  _public_
- **ctor** `size()`
- **ctor** `squaredLength()`
- **ctor** `test(sx, sy, sz, tx + ox, ty + oy, tz + oz, t, componentAccessor)`
- **method** `boolean test(double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, T param1T, @Nonnull ComponentAccessor<EntityStore> param1ComponentAccessor)`
- **method** `boolean testLineOfSightEntity(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull LineOfSightEntityBuffer buffer, @Nonnull ComponentAccessor<EntityStore> componentAccessor, double length2)`  
  _private_
- **method** `boolean testLineOfSightRays(@Nonnull Ref<EntityStore> ref, @Nonnull Ref<EntityStore> targetRef, @Nonnull RayPredicate<T> predicate, @Nonnull T t, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`
- **method** `boolean tickPositionCacheNextUpdate(float dt)`  
  _public_
- **ctor** `trackRange(true, RoleStats.RangeType.SORTED, value)`
- **ctor** `trackRange(true, RoleStats.RangeType.UNSORTED, value)`
- **ctor** `trackRange(true, RoleStats.RangeType.AVOIDANCE, value)`
- **ctor** `trackRange(false, RoleStats.RangeType.SORTED, value)`
- **ctor** `trackRange(false, RoleStats.RangeType.UNSORTED, value)`
- **ctor** `trackRange(false, RoleStats.RangeType.AVOIDANCE, value)`
- **method** `new Vector2d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

### class `LineOfSightBuffer`

```java
static class LineOfSightBuffer
```

#### Fields

- `BlockType> assetMap`
- `WorldChunk chunk`  
  _public_
- `IntSet opaqueSet`  
  _public_
- `boolean result`  
  _public_
- `World world`  
  _public_

#### Methods / Constructors

- **method** `void clearRefs()`  
  _public_

### class `LineOfSightEntityBuffer`

```java
static class LineOfSightEntityBuffer
```

#### Fields

- `Vector3d dir`  
  _final_
- `Vector2d minMax`  
  _final_
- `Vector3d pos`  
  _final_

#### Methods / Constructors

- **method** `private LineOfSightEntityBuffer()`
- **method** `new Vector2d()`
- **method** `new Vector3d()`
- **method** `new Vector3d()`

### interface `RayPredicate`

```java
static interface RayPredicate
```

#### Methods / Constructors

- **method** `boolean test(double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, T param1T, @Nonnull ComponentAccessor<EntityStore> param1ComponentAccessor)`

