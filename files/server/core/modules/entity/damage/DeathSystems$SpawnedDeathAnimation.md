# server/core/modules/entity/damage/DeathSystems$SpawnedDeathAnimation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DeathSystems$SpawnedDeathAnimation.java`

## Types

### class `SpawnedDeathAnimation`

```java
public class SpawnedDeathAnimation extends RefSystem<EntityStore> /* */
```

#### Fields

- `DeathComponent deathComponent`
- `ModelComponent modelComponent`
- `MovementStatesComponent movementStatesComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`

#### Methods / Constructors

- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

