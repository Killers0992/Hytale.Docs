# server/core/modules/entity/player/PlayerPingSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerPingSystem.java`

## Types

### class `PlayerPingSystem`

```java
public class PlayerPingSystem extends EntityTickingSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */ implements RunWhenPausedSystem<EntityStore> /* */
```

#### Fields

- `PlayerRef> PLAYER_REF_COMPONENT_TYPE`
- `PlayerRef playerRefComponent`

#### Methods / Constructors

- **ctor** `getComponent(index, PLAYER_REF_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **method** `Set<Dependency<EntityStore>> getDependencies()`  
  _public_
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `lastSet()`
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `tickPing(dt)`

