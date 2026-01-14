# server/core/modules/entity/tracker/EntityTrackerSystems$EnsureVisibleComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$EnsureVisibleComponent.java`

## Types

### class `EnsureVisibleComponent`

```java
public class EnsureVisibleComponent extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **ctor** `ensureComponent(ref, this.visibleComponentType)`
- **method** `public EnsureVisibleComponent(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

