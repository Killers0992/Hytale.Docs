# server/core/modules/entitystats/EntityStatsSystems$EntityTrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/EntityStatsSystems$EntityTrackerUpdate.java`

## Types

### class `EntityTrackerUpdate`

```java
public class EntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityStatMap> componentType`
- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `EntityTrackerSystems.EntityViewer selfEntityViewer`
- `EntityStatMap statMap`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `ComponentUpdate update`
- `Ref<EntityStore> viewerRef`
- `EntityTrackerSystems.Visible visible`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **ctor** `consumeOtherUpdates()`
- **ctor** `consumeSelfUpdates()`
- **ctor** `createInitUpdate(false)`
- **ctor** `createInitUpdate(true)`
- **method** `public EntityTrackerUpdate(ComponentType<EntityStore, EntityStatMap> componentType)`
- **ctor** `get(ref)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getKey()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdateForNewlyVisibleSelf(Ref<EntityStore> ref, @Nonnull EntityStatMap statMap, @Nonnull EntityTrackerSystems.EntityViewer viewer)`  
  _static_
- **ctor** `queueUpdatesForNewlyVisible(ref, statMap, visible.newlyVisibleTo)`
- **method** `void queueUpdatesForNewlyVisible(@Nonnull Ref<EntityStore> ref, @Nonnull EntityStatMap statMap, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> newlyVisibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

