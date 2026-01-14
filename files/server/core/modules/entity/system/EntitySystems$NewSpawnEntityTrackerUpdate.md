# server/core/modules/entity/system/EntitySystems$NewSpawnEntityTrackerUpdate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/system/EntitySystems$NewSpawnEntityTrackerUpdate.java`

## Types

### class `NewSpawnEntityTrackerUpdate`

```java
public class NewSpawnEntityTrackerUpdate extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `NewSpawnComponent newSpawnComponent`
- `NewSpawnComponent> newSpawnComponentType`
- `Query<EntityStore> query`  
  _final_
- `Ref<EntityStore> ref`
- `ComponentUpdate update`
- `EntityTrackerSystems.Visible visibleComponent`
- `EntityTrackerSystems.Visible> visibleComponentType`

#### Methods / Constructors

- **method** `new ComponentUpdate()`
- **ctor** `getComponent(index, this.visibleComponentType)`
- **ctor** `getComponent(index, this.newSpawnComponentType)`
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
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

