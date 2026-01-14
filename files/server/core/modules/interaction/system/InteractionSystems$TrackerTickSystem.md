# server/core/modules/interaction/system/InteractionSystems$TrackerTickSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/system/InteractionSystems$TrackerTickSystem.java`

## Types

### class `TrackerTickSystem`

```java
public class TrackerTickSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `ComponentUpdate componentUpdate`
- `Object2IntOpenHashMap<InteractionType> interactions`
- `Interactions interactionsComponent`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `EntityTrackerSystems.Visible> visibleComponentType`
- `EntityTrackerSystems.Visible visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInteractionHint()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `queueUpdate(ref, componentUpdate)`
- **ctor** `queueUpdatesFor(ref, visibleComponentType.visibleTo, interactionsComponent)`
- **ctor** `queueUpdatesFor(ref, visibleComponentType.newlyVisibleTo, interactionsComponent)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull Interactions component)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

