# server/core/modules/entity/tracker/EntityTrackerSystems$CollectVisible.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$CollectVisible.java`

## Types

### class `CollectVisible`

```java
public class CollectVisible extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewer`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `ObjectList<Ref<EntityStore>> results`
- `SpatialStructure<Ref<EntityStore>> spatialStructure`
- `TransformComponent transform`

#### Methods / Constructors

- **method** `public CollectVisible(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getSpatialStructure()`
- **ctor** `getThreadLocalReferenceList()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

