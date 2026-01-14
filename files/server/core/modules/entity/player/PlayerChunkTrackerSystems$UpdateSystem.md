# server/core/modules/entity/player/PlayerChunkTrackerSystems$UpdateSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerChunkTrackerSystems$UpdateSystem.java`

## Types

### class `UpdateSystem`

```java
public class UpdateSystem extends EntityTickingSystem<EntityStore> /* */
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

