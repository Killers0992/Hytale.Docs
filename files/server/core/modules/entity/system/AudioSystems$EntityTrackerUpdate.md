# server/core/modules/entity/system/AudioSystems$EntityTrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/AudioSystems$EntityTrackerUpdate.java`

## Types

### class `EntityTrackerUpdate`

```java
public class EntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `AudioComponent audioComponent`
- `AudioComponent> audioComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.audioComponentType)`
- **ctor** `getComponentType()`
- **ctor** `getComponentType()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getSoundEventIds()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `queueUpdate(ref, update)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.visibleTo)`
- **ctor** `queueUpdatesFor(ref, audioComponent, visibleComponent.newlyVisibleTo)`
- **method** `void queueUpdatesFor(@Nonnull Ref<EntityStore> ref, @Nonnull AudioComponent audioComponent, @Nonnull Map<Ref<EntityStore>, EntityTrackerSystems.EntityViewer> visibleTo)`  
  _static_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

