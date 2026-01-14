# builtin/parkour/ParkourCheckpointSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/parkour/ParkourCheckpointSystems.java`

## Types

### class `ParkourCheckpointSystems`

```java
public class ParkourCheckpointSystems
```

#### Fields

- `long completionTimeMillis`
- `long completionTimeNano`
- `int currentCheckpoint`
- `Object2IntMap<UUID> currentCheckpointByPlayerMap`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `ParkourCheckpoint entity`
- `int i`
- `int lastIndex`
- `Ref<EntityStore> otherReference`
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `int parkourCheckpointIndex`
- `ParkourPlugin parkourPlugin`
- `Player player`
- `Player> playerComponentType`
- `EntityStore>> playerSpatialComponent`
- `UUID playerUuid`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `Object2LongMap<UUID> startTimeByPlayerMap`
- `TransformComponent> transformComponentType`
- `TransformComponent> transformComponentType`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentComponentType`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getComponent(ref, this.parkourCheckpointComponentType)`
- **ctor** `getComponent(otherReference, this.uuidComponentType)`
- **ctor** `getComponent(otherReference, this.playerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCurrentCheckpointByPlayerMap()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getIndex()`
- **ctor** `getLastIndex()`
- **ctor** `getLong(playerUuid)`
- **ctor** `getOrDefault(playerUuid, -1)`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getStartTimeByPlayerMap()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `handleCheckpointUpdate(currentCheckpointByPlayerMap, startTimeByPlayerMap, player, playerUuid, parkourCheckpointIndex, lastIndex)`
- **method** `void handleCheckpointUpdate(@Nonnull Object2IntMap<UUID> currentCheckpointByPlayerMap, @Nonnull Object2LongMap<UUID> startTimeByPlayerMap, @Nonnull Player player, UUID playerUuid, int checkpointIndex, int lastIndex)`  
  _static_
- **ctor** `if(currentCheckpoint == -1)`
- **ctor** `if(checkpointIndex != 0)`
- **ctor** `if(currentCheckpoint + 1 != checkpointIndex)`
- **ctor** `if(lastIndex == checkpointIndex)`
- **method** `public Init(ComponentType<EntityStore, ParkourCheckpoint> parkourCheckpointComponentType)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `put(playerUuid, 0)`
- **ctor** `put(playerUuid, checkpointIndex)`
- **ctor** `remove(playerUuid, currentCheckpoint)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, ParkourCheckpoint> parkourCheckpointComponentType, ComponentType<EntityStore, Player> playerComponentType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `toMillis(completionTimeNano)`

### class `Init`

```java
static class Init extends RefSystem<EntityStore>
```

#### Fields

- `ParkourCheckpoint entity`
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent> transformComponentType`
- `UUIDComponent> uuidComponentComponentType`

#### Methods / Constructors

- **ctor** `getComponent(ref, this.parkourCheckpointComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `public Init(ComponentType<EntityStore, ParkourCheckpoint> parkourCheckpointComponentType)`
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `long completionTimeMillis`
- `long completionTimeNano`
- `int currentCheckpoint`
- `Object2IntMap<UUID> currentCheckpointByPlayerMap`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `int i`
- `int lastIndex`
- `Ref<EntityStore> otherReference`
- `ParkourCheckpoint> parkourCheckpointComponentType`
- `int parkourCheckpointIndex`
- `ParkourPlugin parkourPlugin`
- `Player player`
- `Player> playerComponentType`
- `EntityStore>> playerSpatialComponent`
- `UUID playerUuid`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `EntityStore> spatialResource`
- `Object2LongMap<UUID> startTimeByPlayerMap`
- `TransformComponent> transformComponentType`
- `UUIDComponent uuidComponent`
- `UUIDComponent> uuidComponentType`

#### Methods / Constructors

- **ctor** `for(int i = 0; i < results.size()`
- **ctor** `get()`
- **ctor** `get(i)`
- **ctor** `getComponent(otherReference, this.uuidComponentType)`
- **ctor** `getComponent(otherReference, this.playerComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getCurrentCheckpointByPlayerMap()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **ctor** `getIndex()`
- **ctor** `getLastIndex()`
- **ctor** `getLong(playerUuid)`
- **ctor** `getOrDefault(playerUuid, -1)`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getResource(this.playerSpatialComponent)`
- **ctor** `getStartTimeByPlayerMap()`
- **ctor** `getThreadLocalReferenceList()`
- **ctor** `getUuid()`
- **ctor** `handleCheckpointUpdate(currentCheckpointByPlayerMap, startTimeByPlayerMap, player, playerUuid, parkourCheckpointIndex, lastIndex)`
- **method** `void handleCheckpointUpdate(@Nonnull Object2IntMap<UUID> currentCheckpointByPlayerMap, @Nonnull Object2LongMap<UUID> startTimeByPlayerMap, @Nonnull Player player, UUID playerUuid, int checkpointIndex, int lastIndex)`  
  _static_
- **ctor** `if(currentCheckpoint == -1)`
- **ctor** `if(checkpointIndex != 0)`
- **ctor** `if(currentCheckpoint + 1 != checkpointIndex)`
- **ctor** `if(lastIndex == checkpointIndex)`
- **ctor** `put(playerUuid, 0)`
- **ctor** `put(playerUuid, checkpointIndex)`
- **ctor** `remove(playerUuid, currentCheckpoint)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(ComponentType<EntityStore, ParkourCheckpoint> parkourCheckpointComponentType, ComponentType<EntityStore, Player> playerComponentType, ResourceType<EntityStore, SpatialResource<Ref<EntityStore>, EntityStore>> playerSpatialComponent)`
- **ctor** `toMillis(completionTimeNano)`

### class `EnsureNetworkSendable`

```java
static class EnsureNetworkSendable extends HolderSystem<EntityStore>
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

