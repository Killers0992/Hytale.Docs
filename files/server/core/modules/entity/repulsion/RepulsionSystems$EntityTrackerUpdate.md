# server/core/modules/entity/repulsion/RepulsionSystems$EntityTrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/repulsion/RepulsionSystems$EntityTrackerUpdate.java`

## Types

### class `EntityTrackerUpdate`

```java
public class EntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Repulsion> componentType`
- `Query<EntityStore> query`  
  _final_
- `Repulsion repulsion`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visible`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `public EntityTrackerUpdate(ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, ComponentType<EntityStore, Repulsion> componentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRepulsionConfigIndex()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nonnull Repulsion repulsion, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

