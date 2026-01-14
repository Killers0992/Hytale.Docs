# server/core/modules/entity/tracker/EntityTrackerSystems$ClearPreviouslyVisible.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$ClearPreviouslyVisible.java`

## Types

### class `ClearPreviouslyVisible`

```java
public class ClearPreviouslyVisible extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> oldVisibleTo`
- `EntityTrackerSystems.Visible visible`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **method** `public ClearPreviouslyVisible(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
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

