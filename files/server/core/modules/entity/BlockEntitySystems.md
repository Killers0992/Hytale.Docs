# server/core/modules/entity/BlockEntitySystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/BlockEntitySystems.java`

## Types

### class `BlockEntitySystems`

```java
public class BlockEntitySystems
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BlockEntity blockEntity`
- `BlockEntity blockEntityComponent`
- `BlockEntity blockEntityComponent`
- `BlockEntity> blockEntityComponentType`
- `BlockEntity> blockEntityComponentType`
- `BlockEntity> blockEntityComponentType`
- `boolean blockIdOutdated`
- `BoundingBox boundingBoxComponent`
- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `int index`
- `String key`
- `HytaleLogger LOGGER`  
  _final_
- `Query<EntityStore> query`  
  _final_
- `boolean scaleOutdated`
- `SimplePhysicsProvider simplePhysicsProvider`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `ComponentUpdate update`
- `Velocity velocityComponent`
- `EntityTrackerSystems.Visible visible`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `public BlockEntitySetupSystem(ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`
- **method** `public BlockEntityTrackerSystem(ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`
- **ctor** `catch(Throwable throwable)`
- **method** `new ComponentUpdate()`
- **ctor** `consumeBlockIdNetworkOutdated()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `createBoundingBoxComponent()`
- **ctor** `forEnclosingClass()`
- **ctor** `getBlockTypeKey()`
- **ctor** `getComponent(this.blockEntityComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.blockEntityComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.blockEntityComponentType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getIndex(key)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getScale()`
- **ctor** `if(boundingBoxComponent == null)`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(blockIdOutdated || scaleOutdated)`
- **method** `new IllegalArgumentException("Unknown key! " + key)`
- **ctor** `initPhysics(boundingBoxComponent)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `log("Bounding box could not be initialized properly, defaulting to 1x1x1 dimensions for Block Entity bounding box")`
- **ctor** `log("Exception while ticking entity. Removing entity %s", blockEntityComponent)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nonnull BlockEntity entity, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, float entityScale)`  
  _static_
- **ctor** `setMoveOutOfSolid(false)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(@Nonnull ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`

### class `BlockEntitySetupSystem`

```java
static class BlockEntitySetupSystem extends HolderSystem<EntityStore>
```

#### Fields

- `BlockEntity blockEntityComponent`
- `BlockEntity> blockEntityComponentType`
- `BoundingBox boundingBoxComponent`
- `SimplePhysicsProvider simplePhysicsProvider`

#### Methods / Constructors

- **method** `public BlockEntitySetupSystem(ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`
- **ctor** `createBoundingBoxComponent()`
- **ctor** `getComponent(this.blockEntityComponentType)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(boundingBoxComponent == null)`
- **ctor** `initPhysics(boundingBoxComponent)`
- **ctor** `log("Bounding box could not be initialized properly, defaulting to 1x1x1 dimensions for Block Entity bounding box")`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setMoveOutOfSolid(false)`

### class `BlockEntityTrackerSystem`

```java
static class BlockEntityTrackerSystem extends EntityTickingSystem<EntityStore>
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

### class `Ticking`

```java
static class Ticking extends EntityTickingSystem<EntityStore> implements DisableProcessingAssert
```

#### Fields

- `Archetype<EntityStore> archetype`  
  _final_
- `BlockEntity blockEntityComponent`
- `BlockEntity> blockEntityComponentType`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `catch(Throwable throwable)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.blockEntityComponentType)`
- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `log("Exception while ticking entity. Removing entity %s", blockEntityComponent)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `public Ticking(@Nonnull ComponentType<EntityStore, BlockEntity> blockEntityComponentType)`

