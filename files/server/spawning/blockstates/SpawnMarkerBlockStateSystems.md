# server/spawning/blockstates/SpawnMarkerBlockStateSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/blockstates/SpawnMarkerBlockStateSystems.java`

## Types

### class `SpawnMarkerBlockStateSystems`

```java
public class SpawnMarkerBlockStateSystems
```

#### Fields

- `WorldChunk chunk`
- `SpawnMarkerBlockState> componentType`
- `SpawnMarkerBlockState> componentType`
- `SpawnMarkerBlockReference> componentType`
- `StateData data`
- `Store<EntityStore> entityStore`
- `return false`
- `return false`
- `Holder<EntityStore> holder`
- `HytaleLogger LOGGER`  
  _final_
- `Ref<EntityStore> marker`
- `SpawnMarkerBlockReference marker`
- `SpawnMarker marker`
- `Vector3d markerPos`
- `Ref<EntityStore> markerRef`
- `PersistentRef markerReference`
- `Model model`
- `Vector3i offset`
- `PersistentRef persistentRef`
- `Vector3i pos`
- `Vector3i pos`
- `Query<EntityStore> query`  
  _final_
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `SpawnMarkerEntity spawnMarker`
- `SpawnMarkerBlockState state`
- `SpawnMarkerBlockState state`
- `BlockState state`
- `SpawnMarkerBlockState.Data stateData`
- `UUIDComponent uuidComponent`
- `World world`

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `add(0.5D, 0.0D, 0.5D)`
- **ctor** `addEntity(holder, AddReason.SPAWN)`
- **method** `public AddOrRemove(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`
- **method** `void createMarker(@Nonnull Ref<ChunkStore> ref, @Nonnull SpawnMarkerBlockState state, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _static_
- **ctor** `forEnclosingClass()`
- **ctor** `getBlockPosition()`
- **ctor** `getBlockPosition()`
- **ctor** `getComponent(ref, this.componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getMarkerOffset()`
- **ctor** `getModel(marker)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getSpawnMarkerReference()`
- **ctor** `getState(pos.x, pos.y, pos.z)`
- **ctor** `getState()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(reason == RemoveReason.REMOVE)`
- **ctor** `if(marker != null)`
- **ctor** `if(chunk != null)`
- **ctor** `if(data instanceof SpawnMarkerBlockState.Data)`
- **ctor** `if(marker == null)`
- **ctor** `if(offset != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Creating new spawn marker due to desync with entity: %s", ref)`
- **ctor** `log("Removing block spawn marker due to blockstate mismatch: %s", ref)`
- **ctor** `log("Removing block spawn marker due to origin chunk being unloaded: %s", ref)`
- **ctor** `newHolder()`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `new PersistentRef()`
- **ctor** `refreshMarkerLostTimeout()`
- **ctor** `refreshOriginLostTimeout()`
- **ctor** `removeEntity(marker, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `setSpawnMarker(marker)`
- **ctor** `setSpawnMarkerReference(persistentRef)`
- **method** `public SpawnMarkerAddedFromExternal(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`
- **method** `new SpawnMarkerEntity()`
- **method** `public SpawnMarkerTickHeartbeat(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TickHeartbeat(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`
- **ctor** `toVector3d()`

### class `AddOrRemove`

```java
static class AddOrRemove extends RefSystem<ChunkStore> /* */
```

#### Fields

- `SpawnMarkerBlockState> componentType`
- `Store<EntityStore> entityStore`
- `Ref<EntityStore> marker`
- `PersistentRef markerReference`
- `SpawnMarkerBlockState state`
- `World world`

#### Methods / Constructors

- **method** `public AddOrRemove(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`
- **ctor** `getComponent(ref, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getSpawnMarkerReference()`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `if(reason == RemoveReason.REMOVE)`
- **ctor** `if(marker != null)`
- **method** `void onEntityAdded(@Nonnull Ref<ChunkStore> ref, @Nonnull AddReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<ChunkStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(marker, RemoveReason.REMOVE)`

### class `TickHeartbeat`

```java
static class TickHeartbeat extends EntityTickingSystem<ChunkStore> /* */
```

#### Fields

- `SpawnMarkerBlockState> componentType`
- `return false`
- `Ref<ChunkStore> ref`
- `Ref<ChunkStore> ref`
- `SpawnMarkerBlockState state`

#### Methods / Constructors

- **ctor** `getComponent(index, this.componentType)`
- **method** `Query<ChunkStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Creating new spawn marker due to desync with entity: %s", ref)`
- **ctor** `refreshMarkerLostTimeout()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<ChunkStore> archetypeChunk, @Nonnull Store<ChunkStore> store, @Nonnull CommandBuffer<ChunkStore> commandBuffer)`  
  _public_
- **method** `public TickHeartbeat(ComponentType<ChunkStore, SpawnMarkerBlockState> componentType)`

### class `SpawnMarkerAddedFromExternal`

```java
static class SpawnMarkerAddedFromExternal extends RefSystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `public SpawnMarkerAddedFromExternal(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`

### class `SpawnMarkerTickHeartbeat`

```java
static class SpawnMarkerTickHeartbeat extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `WorldChunk chunk`
- `SpawnMarkerBlockReference> componentType`
- `return false`
- `SpawnMarkerBlockReference marker`
- `Vector3i pos`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `BlockState state`

#### Methods / Constructors

- **ctor** `getBlockPosition()`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `getState(pos.x, pos.y, pos.z)`
- **ctor** `if(chunk != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Removing block spawn marker due to blockstate mismatch: %s", ref)`
- **ctor** `log("Removing block spawn marker due to origin chunk being unloaded: %s", ref)`
- **ctor** `refreshOriginLostTimeout()`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **ctor** `removeEntity(ref, RemoveReason.REMOVE)`
- **method** `public SpawnMarkerTickHeartbeat(ComponentType<EntityStore, SpawnMarkerBlockReference> componentType)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

