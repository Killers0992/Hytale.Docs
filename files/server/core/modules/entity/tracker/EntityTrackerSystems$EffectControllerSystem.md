# server/core/modules/entity/tracker/EntityTrackerSystems$EffectControllerSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/EntityTrackerSystems$EffectControllerSystem.java`

## Types

### class `EffectControllerSystem`

```java
public class EffectControllerSystem extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EffectControllerComponent effectControllerComponent`
- `EffectControllerComponent> effectControllerComponentType`
- `Ref<EntityStore> entityRef`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `new ComponentUpdate()`
- **ctor** `consumeChanges()`
- **ctor** `createInitUpdates()`
- **method** `public EffectControllerSystem(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> visibleComponentType, @Nonnull ComponentType<EntityStore, EffectControllerComponent> effectControllerComponentType)`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.effectControllerComponentType)`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueFullUpdate(entityRef, effectControllerComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueFullUpdate(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(entityRef, effectControllerComponent, visibleComponent.visibleTo, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull EffectControllerComponent effectControllerComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> exclude)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

