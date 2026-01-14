# builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems$TickingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems$TickingSystem.java`

## Types

### class `TickingSystem`

```java
public class TickingSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Objective activeObjective`
- `Set<UUID> activePlayerUUIDs`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Ref<EntityStore> entityReference`
- `int environmentIndex`
- `return false`
- `int i`
- `Iterator<UUID> iterator`
- `HytaleLogger logger`
- `HytaleLogger logger`
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveDataStore objectiveDataStore`
- `String objectiveId`
- `ObjectiveLocationMarkerAsset objectiveLocationMarkerAsset`
- `ObjectiveLocationMarker objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponentType`
- `ObjectivePlugin objectiveModule`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `PlayerRef playerRef`
- `PlayerRef playerRef`
- `PlayerRef playerRefComponent`
- `PlayerRef> playerRefComponentType`
- `Ref<EntityStore> playerReference`
- `ObjectList<Ref<EntityStore>> playerReferences`
- `< playersInAreaSize`
- `PlayerRef[] playersInEntryArea`
- `int playersInEntryAreaSize`
- `HashSet<UUID> playersInExitArea`
- `EntityStore>> playerSpatialComponent`
- `TransformComponent playerTransformComponent`
- `UUID playerUUID`
- `UUIDComponent playerUuidComponent`
- `Set<UUID> playerUUIDs`
- `WeatherTracker playerWeatherTrackerComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `String taskId`
- `TrackOrUpdateObjective trackPacket`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `return true`
- `Universe universe`
- `UUID uuid`
- `UUID uuid`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentType`
- `WeatherTracker> weatherTrackerComponentType`
- `World world`
- `World world`

#### Methods / Constructors

- **ctor** `add(playerUUID)`
- **ctor** `for(ObjectListIterator<Ref<EntityStore>> objectListIterator = playerReferences.iterator()`
- **ctor** `for(ObjectiveLocationTriggerCondition triggerCondition : entity.triggerConditions)`
- **ctor** `for(int i = 0; i < playersInAreaSize; i++)`
- **ctor** `get()`
- **ctor** `get()`
- **ctor** `getActiveObjective()`
- **ctor** `getActivePlayerUUIDs()`
- **ctor** `getAsset(entity.objectiveLocationMarkerId)`
- **ctor** `getComponent(index, this.objectiveLocationMarkerComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.uuidComponentType)`
- **ctor** `getComponent(playerReference, this.playerRefComponentType)`
- **ctor** `getComponent(playerReference, this.uuidComponentType)`
- **ctor** `getComponent(playerReference, this.transformComponentType)`
- **ctor** `getComponent(playerReference, this.weatherTrackerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEnvironmentId()`
- **ctor** `getLogger()`
- **ctor** `getLogger()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveId()`
- **ctor** `getObjectiveUUID()`
- **ctor** `getPlayer(uuid)`
- **ctor** `getPlayerUUIDs()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getTaskId()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(activeObjective == null)`
- **ctor** `if(entity.triggerConditions != null && entity.triggerConditions.length > 0)`
- **ctor** `if(objectiveLocationMarkerAsset == null)`
- **ctor** `if(objective == null)`
- **ctor** `if(trackPacket == null)`
- **ctor** `if(task instanceof UseEntityObjectiveTask)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isPlayerInSpecificEnvironment(@Nonnull ObjectiveLocationMarker entity, @Nonnull WeatherTracker weatherTracker, @Nonnull TransformComponent transform, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `iterator()`
- **ctor** `log("Could not find ObjectiveLocationMarker '%s'. Entity removed!", entity.objectiveLocationMarkerId)`
- **ctor** `log("Objective failed to setup for ObjectiveLocationMarker '%s'. Entity removed!", entity.objectiveLocationMarkerId)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `of(new ComponentType[] { objectiveLocationMarkerComponentType, this.transformComponentType, this.uuidComponentType })`
- **ctor** `remove()`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntityTaskForPlayer(entity.activeObjectiveUUID, taskId, playerUUID)`
- **ctor** `setActiveObjective(objective)`
- **ctor** `setupMarker(store, objectiveLocationMarkerComponent, entityReference, position, uuid, commandBuffer)`
- **method** `void setupMarker(@Nonnull Store<EntityStore> store, @Nonnull ObjectiveLocationMarker entity, @Nonnull Ref<EntityStore> entityReference, @Nonnull Vector3d position, @Nonnull UUID uuid, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, ObjectiveLocationMarker> objectiveLocationMarkerComponentType, @Nonnull ComponentType<EntityStore, PlayerRef> playerRefComponentType, @Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `untrackEntityObjectiveForPlayer(entity, uuid)`
- **method** `void untrackEntityObjectiveForPlayer(@Nonnull ObjectiveLocationMarker entity, @Nonnull UUID playerUUID)`  
  _static_
- **ctor** `updateEnvironment(transform, componentAccessor)`
- **ctor** `updateIncomingPlayers(playersInEntryArea, playersInEntryAreaSize, objectiveLocationMarkerComponent, playerUUIDs, activePlayerUUIDs, objectiveId)`
- **method** `void updateIncomingPlayers(@Nonnull PlayerRef[] playersInArea, int playersInAreaSize, @Nonnull ObjectiveLocationMarker entity, @Nonnull Set<UUID> playerUUIDs, @Nonnull Set<UUID> activePlayerUUIDs, @Nonnull String objectiveId)`  
  _static_
- **ctor** `updateOutgoingPlayers(playersInExitArea, objectiveLocationMarkerComponent, activePlayerUUIDs, objectiveId)`
- **method** `void updateOutgoingPlayers(@Nonnull Set<UUID> playersInArea, @Nonnull ObjectiveLocationMarker entity, @Nullable Set<UUID> activePlayerUUIDs, @Nonnull String objectiveId)`  
  _static_

