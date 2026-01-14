# server/core/modules/entity/system/ModelSystems$AnimationEntityTrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/ModelSystems$AnimationEntityTrackerUpdate.java`

## Types

### class `AnimationEntityTrackerUpdate`

```java
public class AnimationEntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `ActiveAnimationComponent activeAnimationComponent`
- `ActiveAnimationComponent> activeAnimationComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getActiveAnimations()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.activeAnimationComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(ref, activeAnimationComponent, visibleComponent.visibleTo)`
- **ctor** `queueUpdatesFor(ref, activeAnimationComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ActiveAnimationComponent animationComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

