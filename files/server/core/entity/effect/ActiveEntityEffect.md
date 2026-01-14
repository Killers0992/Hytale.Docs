# server/core/entity/effect/ActiveEntityEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/effect/ActiveEntityEffect.java`

## Types

### class `ActiveEntityEffect`

```java
public class ActiveEntityEffect implements Damage.Source /* */
```

#### Fields

- `BuilderCodec<ActiveEntityEffect> CODEC`  
  _final_
- `int cycles`
- `return cycles`
- `int cyclesToRun`
- `DamageCalculator damageCalculator`
- `float damageCalculatorCooldown`
- `Message damageCauseMessage`
- `DamageEffects damageEffects`
- `DamageCalculatorSystems.DamageSequence damageSequence`
- `boolean debuff`  
  _protected_
- `float DEFAULT_DURATION`  
  _final_
- `EntityEffect entityEffect`
- `String entityEffectId`  
  _protected_
- `int entityEffectIndex`  
  _protected_
- `Int2FloatMap entityStats`
- `boolean hasBeenDamaged`  
  _private_
- `Damage[] hits`
- `boolean infinite`  
  _protected_
- `float initialDuration`  
  _protected_
- `boolean invulnerable`  
  _protected_
- `String locale`
- `Message MESSAGE_GENERAL_DAMAGE_CAUSES_UNKNOWN`  
  _final_
- `String reason`
- `Object2FloatMap<DamageCause> relativeDamage`
- `float remainingDuration`  
  _protected_
- `DamageCalculatorSystems.Sequence sequentialHits`  
  _private_
- `float sinceLastDamage`  
  _private_
- `DamageEffects statModifierEffects`
- `String statusEffectIcon`  
  _protected_
- `World world`

#### Methods / Constructors

- **method** `public ActiveEntityEffect()`
- **method** `public ActiveEntityEffect(@Nonnull String entityEffectId, int entityEffectIndex, float initialDuration, float remainingDuration, boolean infinite, boolean debuff, @Nullable String statusEffectIcon, float sinceLastDamage, boolean hasBeenDamaged, @Nonnull DamageCalculatorSystems.Sequence sequentialHits, boolean invulnerable)`
- **method** `public ActiveEntityEffect(@Nonnull String entityEffectId, int entityEffectIndex, float duration, boolean debuff, @Nullable String statusEffectIcon, boolean invulnerable)`
- **method** `public ActiveEntityEffect(@Nonnull String entityEffectId, int entityEffectIndex, boolean infinite, boolean invulnerable)`
- **ctor** `addToDamage(damageEvent)`
- **ctor** `build()`
- **ctor** `calculateCyclesToRun(entityEffect, dt)`
- **method** `int calculateCyclesToRun(@Nonnull EntityEffect entityEffect, float dt)`  
  _private_
- **ctor** `calculateDamage(this.initialDuration)`
- **ctor** `DamageSequence(this.sequentialHits, damageCalculator)`
- **ctor** `fastFloor(this.sinceLastDamage / damageCalculatorCooldown)`
- **ctor** `for(Damage damageEvent : hits)`
- **ctor** `getAsset(this.entityEffectIndex)`
- **ctor** `getDamageCalculator()`
- **ctor** `getDamageCalculatorCooldown()`
- **ctor** `getDamageEffects()`
- **method** `Message getDeathMessage(@Nonnull Damage info, @Nonnull Ref<EntityStore> targetRef, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `int getEntityEffectIndex()`  
  _public_
- **ctor** `getEntityStats()`
- **method** `float getInitialDuration()`  
  _public_
- **ctor** `getLocale()`
- **method** `float getRemainingDuration()`  
  _public_
- **ctor** `getStatModifierEffects()`
- **ctor** `getWorld()`
- **ctor** `if(damageCalculatorCooldown > 0.0F)`
- **method** `else if(!this.hasBeenDamaged)`
- **ctor** `if(cyclesToRun <= 0)`
- **ctor** `if(statModifierEffects != null)`
- **ctor** `if(damageCalculator == null)`
- **ctor** `if(cyclesToRun <= 0)`
- **ctor** `if(damageEffects != null)`
- **ctor** `if(entityEffect != null)`
- **method** `boolean isDebuff()`  
  _public_
- **method** `boolean isInfinite()`  
  _public_
- **method** `boolean isInvulnerable()`  
  _public_
- **ctor** `param("damageSource", damageCauseMessage)`
- **ctor** `putMetaObject(DamageCalculatorSystems.DAMAGE_SEQUENCE, damageSequence)`
- **ctor** `queueDamageCalculator(world, relativeDamage, ref, commandBuffer, this, null)`
- **ctor** `spawnAtEntity(commandBuffer, ref)`
- **method** `void tick(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull EntityEffect entityEffect, @Nonnull EntityStatMap entityStatMapComponent, float dt)`  
  _public_
- **ctor** `tickDamage(commandBuffer, ref, entityEffect, cyclesToRun)`
- **method** `void tickDamage(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull EntityEffect entityEffect, int cyclesToRun)`  
  _private_
- **ctor** `tickStatChanges(commandBuffer, ref, entityEffect, entityStatMapComponent, cyclesToRun)`
- **method** `void tickStatChanges(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Ref<EntityStore> ref, @Nonnull EntityEffect entityEffect, @Nonnull EntityStatMap entityStatMapComponent, int cyclesToRun)`  
  _static_
- **ctor** `toLowerCase(Locale.ROOT)`
- **method** `String toString()`  
  _public_
- **ctor** `translation("server.general.damageCauses.unknown")`
- **ctor** `translation("server.general.damageCauses." + reason)`

