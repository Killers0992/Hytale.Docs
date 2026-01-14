# server/core/modules/entity/damage/DamageSystems$OutOfWorldDamage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageSystems$OutOfWorldDamage.java`

## Types

### class `OutOfWorldDamage`

```java
public class OutOfWorldDamage extends DelayedEntitySystem<EntityStore> /* */
```

#### Fields

- `boolean belowMinimum`
- `Damage damage`
- `double posY`
- `TransformComponent> TRANSFORM_COMPONENT_TYPE`
- `TransformComponent transformComponent`

#### Methods / Constructors

- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.OUT_OF_WORLD, belowMinimum ? 2.14748365E9F : 50.0F)`
- **ctor** `executeDamage(index, archetypeChunk, commandBuffer, damage)`
- **ctor** `getComponent(index, TRANSFORM_COMPONENT_TYPE)`
- **ctor** `getComponentType()`
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getY()`
- **ctor** `if(belowMinimum)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **method** `public OutOfWorldDamage()`
- **ctor** `super(1.0F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

