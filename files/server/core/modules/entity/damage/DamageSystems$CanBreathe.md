# server/core/modules/entity/damage/DamageSystems$CanBreathe.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageSystems$CanBreathe.java`

## Types

### class `CanBreathe`

```java
public class CanBreathe extends DelayedEntitySystem<EntityStore> /* */
```

#### Fields

- `Damage damage`
- `float DAMAGE_AMOUNT_DROWNING`  
  _final_
- `float DAMAGE_AMOUNT_SUFFOCATION`  
  _final_
- `LivingEntity entity`
- `return false`
- `int fluidId`
- `BlockMaterial material`
- `ModelComponent> MODEL_COMPONENT_TYPE`
- `EntityStatValue oxygenStatValue`
- `long packed`
- `Query<EntityStore> QUERY`  
  _final_
- `return QUERY`
- `Ref<EntityStore> ref`
- `EntityStatMap statMapComponent`

#### Methods / Constructors

- **method** `public CanBreathe()`
- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.DROWNING, 10.0F)`
- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.SUFFOCATION, 20.0F)`
- **ctor** `executeDamage(index, archetypeChunk, commandBuffer, damage)`
- **ctor** `getComponentType()`
- **ctor** `getEntity(index, archetypeChunk)`
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getReferenceTo(index)`
- **ctor** `if(oxygenStatValue != null)`
- **ctor** `if(fluidId != 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `super(1.0F)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_
- **ctor** `unpackRight(packed)`

