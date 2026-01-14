# server/npc/systems/PositionCacheSystems$UpdateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/systems/PositionCacheSystems$UpdateSystem.java`

## Types

### class `UpdateSystem`

```java
public class UpdateSystem extends SteppableTickingSystem /* */
```

#### Fields

- `ThreadLocal<BucketItemPool<Ref<EntityStore>>> BUCKET_POOL_THREAD_LOCAL`  
  _final_
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `return false`
- `int fluidId`
- `long getTime`
- `long getTime`
- `EntityStore>> itemSpatialResource`
- `List<Ref<EntityStore>> list`
- `List<Ref<EntityStore>> list`
- `List<Ref<EntityStore>> list`
- `BlockMaterial material`
- `double maxDroppedItemDistance`
- `int maxSpawnBeaconDistance`
- `double maxSpawnMarkerDistance`
- `ModelComponent> modelComponentType`
- `NPCEntity npcComponent`
- `NPCEntity> npcComponentType`
- `EntityList npcEntities`
- `EntityStore>> npcSpatialResource`
- `ObjectList objectList`
- `long packed`
- `EntityList players`
- `EntityStore>> playerSpatialResource`
- `Vector3d position`
- `PositionCache positionCache`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `Role role`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `long startTime`
- `long startTime`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `add(result, position, commandBuffer)`
- **ctor** `addEntities(ref, position, players, spatialResource, commandBuffer)`
- **ctor** `addEntities(ref, position, players, spatialResource, commandBuffer)`
- **ctor** `addEntities(ref, position, npcEntities, spatialResource, commandBuffer)`
- **ctor** `addEntities(ref, position, npcEntities, spatialResource, commandBuffer)`
- **method** `void addEntities(@Nonnull Ref<EntityStore> self, @Nonnull Vector3d position, @Nonnull EntityList entityList, @Nonnull SpatialResource<Ref<EntityStore>, EntityStore> spatialResource, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `getComponent(index, this.npcComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getDroppedItemList()`
- **ctor** `getItemSpatialResourceType()`
- **ctor** `getMaxDroppedItemDistance()`
- **ctor** `getMaxSpawnBeaconDistance()`
- **ctor** `getMaxSpawnMarkerDistance()`
- **ctor** `getNpcs()`
- **ctor** `getPlayers()`
- **ctor** `getPlayerSpatialResourceType()`
- **ctor** `getPosition()`
- **ctor** `getPositionCache()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.playerSpatialResource)`
- **ctor** `getResource(this.npcSpatialResource)`
- **ctor** `getResource(this.itemSpatialResource)`
- **ctor** `getRole()`
- **ctor** `getSpawnBeaconList()`
- **ctor** `getSpawnMarkerList()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `if(maxDroppedItemDistance > 0.0D)`
- **ctor** `if(maxSpawnMarkerDistance > 0.0D)`
- **ctor** `if(maxSpawnBeaconDistance > 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `nanoTime()`
- **ctor** `resetPositionCacheNextUpdate()`
- **method** `void steppedTick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `unpackRight(packed)`
- **method** `public UpdateSystem(@Nonnull ComponentType<EntityStore, NPCEntity> npcComponentType, @Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> npcSpatialResource)`
- **ctor** `withInitial(BucketItemPool::new)`

