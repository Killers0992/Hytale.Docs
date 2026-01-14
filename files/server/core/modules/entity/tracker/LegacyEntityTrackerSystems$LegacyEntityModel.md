# server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyEntityModel.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyEntityModel.java`

## Types

### class `LegacyEntityModel`

```java
public class LegacyEntityModel extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `float entityScale`
- `EntityScaleComponent entityScaleComponent`
- `ModelComponent modelComponent`
- `ModelComponent> modelComponentType`
- `boolean modelOutdated`
- `Query<EntityStore> query`  
  _final_
- `boolean scaleOutdated`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `consumeNetworkOutdated()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.modelComponentType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getScale()`
- **ctor** `if(entityScaleComponent != null)`
- **ctor** `if(modelOutdated || scaleOutdated)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyEntityModel(ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(Ref<EntityStore> ref, @Nullable ModelComponent model, float entityScale, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

