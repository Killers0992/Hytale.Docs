# server/core/modules/projectile/system/PredictedProjectileSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/projectile/system/PredictedProjectileSystems.java`

## Types

### class `PredictedProjectileSystems`

```java
public class PredictedProjectileSystems
```

#### Fields

- `PredictedProjectile predictedProjectileComponent`
- `PredictedProjectile> predictedProjectileComponentType`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.predictedProjectileComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUuid()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull PredictedProjectile predictedProjectile, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `EntityTrackerUpdate`

```java
static class EntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `PredictedProjectile predictedProjectileComponent`
- `PredictedProjectile> predictedProjectileComponentType`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.predictedProjectileComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getUuid()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull PredictedProjectile predictedProjectile, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

