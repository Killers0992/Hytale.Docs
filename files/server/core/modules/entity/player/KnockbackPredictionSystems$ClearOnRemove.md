# server/core/modules/entity/player/KnockbackPredictionSystems$ClearOnRemove.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/player/KnockbackPredictionSystems$ClearOnRemove.java`

## Types

### class `ClearOnRemove`

```java
public class ClearOnRemove extends RefSystem<EntityStore> /* */
```

#### Fields

- `KnockbackSimulation> KNOCKBACK_SIMULATION_COMPONENT_TYPE`

#### Methods / Constructors

- **ctor** `getComponentType()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `void onEntityAdded(@Nonnull Ref<EntityStore> ref, @Nonnull AddReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void onEntityRemove(@Nonnull Ref<EntityStore> ref, @Nonnull RemoveReason reason, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `removeComponent(ref, KNOCKBACK_SIMULATION_COMPONENT_TYPE)`

