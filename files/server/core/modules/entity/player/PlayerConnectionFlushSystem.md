# server/core/modules/entity/player/PlayerConnectionFlushSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerConnectionFlushSystem.java`

## Types

### class `PlayerConnectionFlushSystem`

```java
public class PlayerConnectionFlushSystem extends EntityTickingSystem<EntityStore> implements RunWhenPausedSystem<EntityStore>
```

#### Fields

- `PlayerRef> componentType`
- `Set<Dependency<EntityStore>> DEPENDENCIES`  
  _final_
- `return DEPENDENCIES`

#### Methods / Constructors

- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `if(Constants.FORCE_NETWORK_FLUSH)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public PlayerConnectionFlushSystem(ComponentType<EntityStore, PlayerRef> componentType)`
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tryFlush()`

