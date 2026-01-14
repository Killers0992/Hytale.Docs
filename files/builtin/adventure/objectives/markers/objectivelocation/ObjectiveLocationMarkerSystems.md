# builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/objectives/markers/objectivelocation/ObjectiveLocationMarkerSystems.java`

## Types

### class `ObjectiveLocationMarkerSystems`

```java
public class ObjectiveLocationMarkerSystems
```

#### Fields

- `Objective activeObjective`
- `Objective activeObjective`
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
- `ObjectiveLocationMarkerAsset markerAsset`
- `Model model`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `Objective objective`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveDataStore objectiveDataStore`
- `String objectiveId`
- `ObjectiveLocationMarkerAsset objectiveLocationMarkerAsset`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponentType`
- `ObjectivePlugin objectiveModule`
- `ObjectListIterator<Ref<EntityStore>> objectListIterator`
- `ObjectiveLocationMarker objectLocationMarkerComponent`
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
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Vector3f rotation`
- `EntityStore> spatialResource`
- `EntityStore> spatialResource`
- `String taskId`
- `TrackOrUpdateObjective trackPacket`
- `TransformComponent transformComponent`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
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
- **ctor** `getActiveObjective()`
- **ctor** `getActivePlayerUUIDs()`
- **ctor** `getAsset(objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `getAsset(entity.objectiveLocationMarkerId)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(ref, this.modelComponentType)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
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
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getEnvironmentId()`
- **ctor** `getLogger()`
- **ctor** `getLogger()`
- **ctor** `getModel()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveDataStore()`
- **ctor** `getObjectiveId()`
- **ctor** `getObjectiveUUID()`
- **ctor** `getPlayer(uuid)`
- **ctor** `getPlayerUUIDs()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getRotation()`
- **ctor** `getTaskId()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `getUuid()`
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(markerAsset == null)`
- **ctor** `if(objectiveLocationMarkerComponent.activeObjectiveUUID != null)`
- **ctor** `if(activeObjective == null)`
- **ctor** `if(activeObjective == null)`
- **ctor** `if(entity.triggerConditions != null && entity.triggerConditions.length > 0)`
- **ctor** `if(objectiveLocationMarkerAsset == null)`
- **ctor** `if(objective == null)`
- **ctor** `if(trackPacket == null)`
- **ctor** `if(task instanceof UseEntityObjectiveTask)`
- **method** `public InitSystem(@Nonnull ComponentType<EntityStore, ObjectiveLocationMarker> objectiveLocationMarkerComponent)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isPlayerInSpecificEnvironment(@Nonnull ObjectiveLocationMarker entity, @Nonnull WeatherTracker weatherTracker, @Nonnull TransformComponent transform, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `iterator()`
- **ctor** `loadObjective(objectiveLocationMarkerComponent.activeObjectiveUUID, store)`
- **ctor** `log("Failed to find ObjectiveLocationMarker '%s'. Entity removed!", objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `log("Failed to load Objective with UUID '%s'. Entity removed!", objectiveLocationMarkerComponent.activeObjectiveUUID)`
- **ctor** `log("Could not find ObjectiveLocationMarker '%s'. Entity removed!", entity.objectiveLocationMarkerId)`
- **ctor** `log("Objective failed to setup for ObjectiveLocationMarker '%s'. Entity removed!", entity.objectiveLocationMarkerId)`
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `of(new ComponentType[] { objectiveLocationMarkerComponentType, this.transformComponentType, this.uuidComponentType })`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `remove()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntity(entityReference, RemoveReason.REMOVE)`
- **ctor** `removeEntityTaskForPlayer(entity.activeObjectiveUUID, taskId, playerUUID)`
- **ctor** `setActiveObjective(activeObjective)`
- **ctor** `setActiveObjective(objective)`
- **ctor** `setupMarker(store, objectiveLocationMarkerComponent, entityReference, position, uuid, commandBuffer)`
- **method** `void setupMarker(@Nonnull Store<EntityStore> store, @Nonnull ObjectiveLocationMarker entity, @Nonnull Ref<EntityStore> entityReference, @Nonnull Vector3d position, @Nonnull UUID uuid, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _private_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickingSystem(@Nonnull ComponentType<EntityStore, ObjectiveLocationMarker> objectiveLocationMarkerComponentType, @Nonnull ComponentType<EntityStore, PlayerRef> playerRefComponentType, @Nonnull ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `unloadObjective(objectLocationMarkerComponent.activeObjectiveUUID)`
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

### class `InitSystem`

```java
static class InitSystem extends RefSystem<EntityStore> /* */
```

#### Fields

- `Objective activeObjective`
- `Objective activeObjective`
- `ObjectiveLocationMarkerAsset markerAsset`
- `Model model`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `ObjectiveDataStore objectiveDataStore`
- `ObjectiveLocationMarker> objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectiveLocationMarkerComponent`
- `ObjectiveLocationMarker objectLocationMarkerComponent`
- `Query<EntityStore> query`  
  _final_
- `Vector3f rotation`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getActiveObjective()`
- **ctor** `getAsset(objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
- **ctor** `getComponent(ref, this.transformComponentType)`
- **ctor** `getComponent(ref, this.modelComponentType)`
- **ctor** `getComponent(ref, this.objectiveLocationMarkerComponent)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getModel()`
- **ctor** `getObjectiveDataStore()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `if(markerAsset == null)`
- **ctor** `if(objectiveLocationMarkerComponent.activeObjectiveUUID != null)`
- **ctor** `if(activeObjective == null)`
- **method** `public InitSystem(@Nonnull ComponentType<EntityStore, ObjectiveLocationMarker> objectiveLocationMarkerComponent)`
- **ctor** `loadObjective(objectiveLocationMarkerComponent.activeObjectiveUUID, store)`
- **ctor** `log("Failed to find ObjectiveLocationMarker '%s'. Entity removed!", objectiveLocationMarkerComponent.objectiveLocationMarkerId)`
- **ctor** `log("Failed to load Objective with UUID '%s'. Entity removed!", objectiveLocationMarkerComponent.activeObjectiveUUID)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setActiveObjective(activeObjective)`
- **ctor** `unloadObjective(objectLocationMarkerComponent.activeObjectiveUUID)`

### class `EnsureNetworkSendableSystem`

```java
static class EnsureNetworkSendableSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_

### class `TickingSystem`

```java
static class TickingSystem extends EntityTickingSystem<EntityStore> /* */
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

