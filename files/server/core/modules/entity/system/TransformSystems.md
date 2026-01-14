# server/core/modules/entity/system/TransformSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/TransformSystems.java`

## Types

### class `TransformSystems`

```java
public class TransformSystems
```

#### Fields

- `Vector3f bodyRotation`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `HeadRotation> headRotationComponentType`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Direction sentBodyOrientation`
- `Direction sentLookOrientation`
- `Position sentPosition`
- `ModelTransform sentTransform`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `TransformComponent> transformComponentType`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **ctor** `assign(sentPosition, position)`
- **ctor** `assign(sentLookOrientation, headRotation)`
- **ctor** `assign(sentBodyOrientation, bodyRotation)`
- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.headRotationComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `getSentTransform()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ModelTransform sentTransform, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, boolean newlyVisible)`  
  _static_
- **ctor** `setChunkLocation(null, null)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `EntityTrackerUpdate`

```java
static class EntityTrackerUpdate extends EntityTickingSystem<EntityStore>
```

#### Fields

- `Vector3f bodyRotation`
- `Vector3f headRotation`
- `HeadRotation headRotationComponent`
- `HeadRotation> headRotationComponentType`
- `Vector3d position`
- `Query<EntityStore> query`  
  _final_
- `Direction sentBodyOrientation`
- `Direction sentLookOrientation`
- `Position sentPosition`
- `ModelTransform sentTransform`
- `TransformComponent transformComponent`
- `TransformComponent> transformComponentType`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **ctor** `assign(sentPosition, position)`
- **ctor** `assign(sentLookOrientation, headRotation)`
- **ctor** `assign(sentBodyOrientation, bodyRotation)`
- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.transformComponentType)`
- **ctor** `getComponent(index, this.headRotationComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPosition()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getRotation()`
- **ctor** `getSentTransform()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ModelTransform sentTransform, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, boolean newlyVisible)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `OnRemove`

```java
static class OnRemove extends HolderSystem<EntityStore> /* */
```

#### Fields

- `TransformComponent> transformComponentType`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdd(@Nonnull Holder<EntityStore> holder, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void onEntityRemoved(@Nonnull Holder<EntityStore> holder, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store)`  
  _public_
- **ctor** `setChunkLocation(null, null)`

