# server/core/modules/entity/player/PlayerSystems$ProcessPlayerInput.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/PlayerSystems$ProcessPlayerInput.java`

## Types

### class `ProcessPlayerInput`

```java
public class ProcessPlayerInput extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `List<PlayerInput.InputUpdate> movementUpdateQueue`
- `PlayerInput playerInputComponent`
- `Query<EntityStore> query`  
  _final_

#### Methods / Constructors

- **ctor** `apply(commandBuffer, archetypeChunk, index)`
- **ctor** `clear()`
- **ctor** `for(PlayerInput.InputUpdate entry : movementUpdateQueue)`
- **ctor** `getMovementUpdateQueue()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

