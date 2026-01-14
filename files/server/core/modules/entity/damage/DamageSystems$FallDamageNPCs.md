# server/core/modules/entity/damage/DamageSystems$FallDamageNPCs.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/damage/DamageSystems$FallDamageNPCs.java`

## Types

### class `FallDamageNPCs`

```java
public class FallDamageNPCs extends EntityTickingSystem<EntityStore> /* */
```

#### Fields

- `float CURVE_MODIFIER`  
  _final_
- `float CURVE_MULTIPLIER`  
  _final_
- `Damage damage`
- `int damageInt`
- `double damagePercentage`
- `LivingEntity entity`
- `EntityStatMap entityStatMapComponent`
- `double healthModifier`
- `EntityStatValue healthStatValue`
- `float maxHealth`
- `double MIN_DAMAGE`  
  _final_
- `float minFallSpeedToEngageRoll`
- `MovementConfig movementConfig`
- `int movementConfigIndex`
- `MovementStates movementStates`
- `MovementStatesComponent movementStatesComponent`
- `Velocity velocityComponent`
- `World world`
- `World world`
- `double yVelocity`

#### Methods / Constructors

- **method** `new Damage(Damage.NULL_SOURCE, DamageCause.FALL, damageInt)`
- **ctor** `executeDamage(index, archetypeChunk, commandBuffer, damage)`
- **ctor** `floor(healthModifier * damagePercentage)`
- **ctor** `getAsset(movementConfigIndex)`
- **ctor** `getEntity(index, archetypeChunk)`
- **ctor** `getGatherDamageGroup()`
- **method** `SystemGroup<EntityStore> getGroup()`  
  _public_
- **ctor** `getMax()`
- **ctor** `getMinFallSpeedToEngageRoll()`
- **ctor** `getMovementConfigIndex()`
- **ctor** `getMovementStates()`
- **method** `Query<EntityStore> getQuery()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `if(yVelocity > minFallSpeedToEngageRoll && !movementStates.inFluid)`
- **ctor** `if(movementStates.rolling)`
- **ctor** `if(damageInt > 0)`
- **method** `boolean isParallel(int archetypeChunkSize, int taskCount)`  
  _public_
- **ctor** `maybeUseParallel(archetypeChunkSize, taskCount)`
- **ctor** `setCurrentFallDistance(0.0D)`
- **method** `void tick(float dt, int systemIndex, @NonNullDecl Store<EntityStore> store)`  
  _public_
- **ctor** `tick(dt, systemIndex, store)`
- **method** `void tick(float dt, int index, @Nonnull ArchetypeChunk<EntityStore> archetypeChunk, @Nonnull Store<EntityStore> store, @Nonnull CommandBuffer<EntityStore> commandBuffer)`  
  _public_

