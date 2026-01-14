# server/core/modules/entity/item/ItemSystems$TrackerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/item/ItemSystems$TrackerSystem.java`

## Types

### class `TrackerSystem`

```java
public class TrackerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `ItemComponent itemComponent`
- `ItemStack itemStack`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getItemStack()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getScale()`
- **ctor** `if(entityScaleComponent != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ItemComponent item, float entityScale, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public TrackerSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType)`

