# server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyHideFromEntity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/tracker/LegacyEntityTrackerSystems$LegacyHideFromEntity.java`

## Types

### class `LegacyHideFromEntity`

```java
public class LegacyHideFromEntity extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `Set<Dependency<EntityStore>> dependencies`  
  _final_
- `Entity entity`
- `EntityTrackerSystems.EntityViewer entityViewerComponent`
- `EntityTrackerSystems.EntityViewer> entityViewerComponentType`
- `Iterator<Ref<EntityStore>> iterator`
- `PlayerSettings> playerSettingsComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `PlayerSettings settings`
- `Ref<EntityStore> viewerRef`

#### Methods / Constructors

- **method** `boolean canHideEntities(Entity entity, @Nonnull PlayerSettings settings)`  
  _static_
- **ctor** `defaults()`
- **ctor** `for(Iterator<Ref<EntityStore>> iterator = entityViewerComponent.visible.iterator()`
- **ctor** `getComponent(index, this.playerSettingsComponentType)`
- **ctor** `getComponent(index, this.entityViewerComponentType)`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getPlayerSettingsComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `hasNext()`
- **ctor** `if(settings == null)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **method** `public LegacyHideFromEntity(ComponentType<EntityStore, EntityTrackerSystems.EntityViewer> entityViewerComponentType)`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `next()`
- **ctor** `remove()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

