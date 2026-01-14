# server/core/modules/entity/BlockEntitySystems$BlockEntityTrackerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/BlockEntitySystems$BlockEntityTrackerSystem.java`

## Types

### class `BlockEntityTrackerSystem`

```java
public class BlockEntityTrackerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `BlockEntity blockEntity`
- `BlockEntity> blockEntityComponentType`
- `boolean blockIdOutdated`
- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `int index`
- `String key`
- `Query<EntityStore> query`  
  _final_
- `boolean scaleOutdated`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visible`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `public BlockEntityTrackerSystem(ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`
- **method** `new ComponentUpdate()`
- **ctor** `consumeBlockIdNetworkOutdated()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `getBlockTypeKey()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.blockEntityComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getIndex(key)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getScale()`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(blockIdOutdated || scaleOutdated)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nonnull BlockEntity entity, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, float entityScale)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

