# server/core/modules/entity/tracker/EntityTrackerSystems$ClearEntityViewers.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$ClearEntityViewers.java`

## Types

### class `ClearEntityViewers`

```java
public class ClearEntityViewers extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer viewer`

#### Methods / Constructors

- **ctor** `clear()`
- **method** `public ClearEntityViewers(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

