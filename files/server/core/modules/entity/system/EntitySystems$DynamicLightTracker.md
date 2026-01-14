# server/core/modules/entity/system/EntitySystems$DynamicLightTracker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems$DynamicLightTracker.java`

## Types

### class `DynamicLightTracker`

```java
public class DynamicLightTracker extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `EntityTrackerSystems.Visible> componentType`
- `ColorLight dynamicLight`
- `DynamicLight dynamicLightComponent`
- `DynamicLight> dynamicLightType`
- `Query<EntityStore> query`  
  _final_
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **method** `public DynamicLightTracker(@Nonnull ComponentType<EntityStore, EntityTrackerSystems.Visible> componentType)`
- **ctor** `getColorLight()`
- **ctor** `getComponent(index, this.componentType)`
- **ctor** `getComponent(index, this.dynamicLightType)`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(dynamicLight != null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueRemove(ref, ComponentUpdateType.DynamicLight)`
- **method** `void queueRemoveFor(@Nonnull Ref<EntityStore> ref, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **ctor** `queueUpdate(ref, update)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull ColorLight dynamicLight, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

