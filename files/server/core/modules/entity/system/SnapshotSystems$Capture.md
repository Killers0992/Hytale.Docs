# server/core/modules/entity/system/SnapshotSystems$Capture.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/SnapshotSystems$Capture.java`

## Types

### class `Capture`

```java
public class Capture extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `SnapshotBuffer buffer`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `Query<EntityStore> query`  
  _final_
- `TransformComponent transform`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

