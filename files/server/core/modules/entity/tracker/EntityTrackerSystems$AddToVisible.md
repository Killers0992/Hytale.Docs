# server/core/modules/entity/tracker/EntityTrackerSystems$AddToVisible.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$AddToVisible.java`

## Types

### class `AddToVisible`

```java
public class AddToVisible extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `EntityTrackerSystems.EntityViewer viewer`
- `Ref<EntityStore> viewerRef`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `public AddToVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType, ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`
- **ctor** `addViewerParallel(viewerRef, viewer)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

