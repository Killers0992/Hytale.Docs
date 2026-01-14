# server/core/entity/knockback/KnockbackSystems$ApplyKnockback.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/knockback/KnockbackSystems$ApplyKnockback.java`

## Types

### class `ApplyKnockback`

```java
public class ApplyKnockback extends EntityTickingSystem<EntityStore> /* */ implements IVelocityModifyingSystem /* */ implements IVelocityModifyingSystem /* */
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

