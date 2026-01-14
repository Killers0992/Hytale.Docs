# server/core/modules/entity/player/PlayerSystems$BlockPausedMovementSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSystems$BlockPausedMovementSystem.java`

## Types

### class `BlockPausedMovementSystem`

```java
public class BlockPausedMovementSystem implements RunWhenPausedSystem<EntityStore>, QuerySystem<EntityStore> /* */
```

#### Fields

- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `forEachChunk(systemIndex, BlockPausedMovementSystem::onTick)`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onTick(@Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _static_
- **method** `void tick(float dt, int systemIndex, @Nonnull Store<EntityStore> store)`  
  _public_

