# server/core/entity/knockback/KnockbackSystems.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/knockback/KnockbackSystems.java`

## Types

### class `KnockbackSystems`

```java
public class KnockbackSystems
```

#### Fields

- `boolean DO_SERVER_PREDICTION`  
  _static_
- `KnockbackComponent knockbackComponent`
- `KnockbackComponent knockbackComponent`
- `KnockbackSimulation knockbackSimulationComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> ref`
- `Velocity velocityComponent`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `applyModifiers()`
- **ctor** `applyModifiers()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInspectDamageGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `getReferenceTo(index)`
- **ctor** `if(knockbackSimulationComponent == null && DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION && /* 163 */ knockbackSimulationComponent != null)`
- **ctor** `incrementTimer(dt)`
- **ctor** `incrementTimer(dt)`
- **ctor** `incrementTimer(dt)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `reset()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `ApplyKnockback`

```java
static class ApplyKnockback extends EntityTickingSystem<EntityStore> /* */ implements IVelocityModifyingSystem /* */ implements IVelocityModifyingSystem /* */
```

#### Fields

- `KnockbackComponent knockbackComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `applyModifiers()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `incrementTimer(dt)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

### class `ApplyPlayerKnockback`

```java
static class ApplyPlayerKnockback extends EntityTickingSystem<EntityStore> /* */ implements IVelocityModifyingSystem /* */ implements IVelocityModifyingSystem /* */
```

#### Fields

- `boolean DO_SERVER_PREDICTION`  
  _static_
- `KnockbackComponent knockbackComponent`
- `KnockbackSimulation knockbackSimulationComponent`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `Velocity velocityComponent`

#### Methods / Constructors

- **ctor** `applyModifiers()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getInspectDamageGroup()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `if(knockbackSimulationComponent == null && DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION)`
- **ctor** `if(DO_SERVER_PREDICTION && /* 163 */ knockbackSimulationComponent != null)`
- **ctor** `incrementTimer(dt)`
- **ctor** `incrementTimer(dt)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `reset()`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

