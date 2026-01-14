# server/core/modules/entity/damage/DamageSystems$HackKnockbackValues.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageSystems$HackKnockbackValues.java`

## Types

### class `HackKnockbackValues`

```java
public class HackKnockbackValues extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `KnockbackComponent knockbackComponent`
- `float PLAYER_KNOCKBACK_SCALE`  
  _static_
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Vector3d vector`

#### Methods / Constructors

- **ctor** `getFilterDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getVelocity()`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `setVelocity(vector)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

