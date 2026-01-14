# server/core/modules/entity/system/SnapshotSystems$Resize.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/SnapshotSystems$Resize.java`

## Types

### class `Resize`

```java
public class Resize extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `SnapshotSystems.SnapshotWorldInfo info`
- `SnapshotSystems.SnapshotWorldInfo info`
- `int previousHistorySize`
- `int tickLength`
- `World world`

#### Methods / Constructors

- **ctor** `firstSet()`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getTickStepNanos()`
- **ctor** `getWorld()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `resize(info.historySize)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

