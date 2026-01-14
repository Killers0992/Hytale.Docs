# server/core/modules/entity/player/PlayerChunkTrackerSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerChunkTrackerSystems.java`

## Types

### class `PlayerChunkTrackerSystems`

```java
public class PlayerChunkTrackerSystems
```

#### Fields

- `ChunkTracker> CHUNK_TRACKER_COMPONENT_TYPE`
- `ChunkTracker> CHUNK_TRACKER_COMPONENT_TYPE`
- `ChunkTracker chunkTrackerComponent`
- `ChunkTracker chunkTrackerComponent`
- `return false`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `getComponent(CHUNK_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponent(index, CHUNK_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setReadyForChunks(true)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(ref, dt, commandBuffer)`

### class `AddSystem`

```java
static class AddSystem extends HolderSystem<EntityStore> /* */
```

#### Fields

- `ChunkTracker> CHUNK_TRACKER_COMPONENT_TYPE`
- `ChunkTracker chunkTrackerComponent`

#### Methods / Constructors

- **ctor** `getComponent(CHUNK_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setReadyForChunks(true)`

### class `UpdateSystem`

```java
static class UpdateSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `ChunkTracker> CHUNK_TRACKER_COMPONENT_TYPE`
- `ChunkTracker chunkTrackerComponent`
- `return false`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `getComponent(index, CHUNK_TRACKER_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tick(ref, dt, commandBuffer)`

