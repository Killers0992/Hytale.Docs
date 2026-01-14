# server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyLODCull.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyLODCull.java`

## Types

### class `LegacyLODCull`

```java
public class LegacyLODCull extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BoundingBox boundingBoxComponent`
- `BoundingBox> boundingBoxComponentType`
- `EntityTrackerSystems.EntityViewer> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `double distanceSq`
- `double ENTITY_LOD_RATIO`  
  _static_
- `double ENTITY_LOD_RATIO_DEFAULT`  
  _final_
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `Iterator<Ref<EntityStore>> iterator`
- `double maximumThickness`
- `TransformComponent otherTransformComponent`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **ctor** `distanceSquaredTo(position)`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(ref, this.boundingBoxComponentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getMaximumThickness()`
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(maximumThickness < ENTITY_LOD_RATIO * distanceSq)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyLODCull(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

