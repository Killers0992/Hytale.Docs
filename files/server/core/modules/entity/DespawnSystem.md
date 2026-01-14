# server/core/modules/entity/DespawnSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/DespawnSystem.java`

## Types

### class `DespawnSystem`

```java
public class DespawnSystem extends EntityTickingSystem<EntityStore>
```

#### Fields

- `DespawnComponent despawn`
- `DespawnComponent> despawnComponentType`
- `Instant despawnInstant`
- `Ref<EntityStore> entityRef`
- `Query<EntityStore> query`  
  _final_
- `TimeResource timeResource`

#### Methods / Constructors

- **method** `public DespawnSystem(ComponentType<EntityStore, DespawnComponent> despawnComponentType)`
- **ctor** `getComponent(index, this.despawnComponentType)`
- **ctor** `getDespawn()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `removeEntity(entityRef, RemoveReason.REMOVE)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

