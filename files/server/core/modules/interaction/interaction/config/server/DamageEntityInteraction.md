# server/core/modules/interaction/interaction/config/server/DamageEntityInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/DamageEntityInteraction.java`

## Types

### class `DamageEntityInteraction`

```java
public class DamageEntityInteraction extends Interaction /* */
```

#### Fields

- `float amount`  
  _protected_
- `float angleBetween`
- `float angleBetweenRotation`
- `int ANGLED_LABEL_OFFSET`  
  _final_
- `AngledDamage[] angledDamage`  
  _protected_
- `AngledDamage angledDamage`
- `float angleDistanceRad`  
  _protected_
- `float angleRad`  
  _protected_
- `int ARMOR_RESISTANCE_FLAT_MODIFIER`  
  _final_
- `int ARMOR_RESISTANCE_MULTIPLIER_MODIFIER`  
  _final_
- `ItemContainer armorContainer`
- `StaticModifier[]> armorDamageEnhancementMap`
- `StaticModifier[] armorDamageEnhancementValue`
- `float[] armorDamageModifiers`
- `Vector3f attackerDirection`
- `HeadRotation attackerHeadRotationComponent`
- `Player attackerPlayerComponent`
- `Vector3d attackerPos`
- `EntitySnapshot attackerSnapshot`
- `String blocked`  
  _protected_
- `boolean blocked`
- `int BLOCKED_LABEL_INDEX`  
  _final_
- `BuilderCodec<DamageEntityInteraction> CODEC`  
  _final_
- `BuilderCodec<TargetedDamage> CODEC`  
  _final_
- `BuilderCodec<AngledDamage> CODEC`  
  _final_
- `BuilderCodec<EntityStatOnHit> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `CommandBuffer<EntityStore> commandBuffer`
- `Object2FloatMap<DamageCause> damage`
- `DamageCalculator damageCalculator`  
  _protected_
- `DamageCalculator damageCalculator`
- `DamageCalculator damageCalculator`  
  _protected_
- `DamageCause damageCause`
- `StaticModifier[] damageClassModifier`
- `DamageEffects damageEffects`  
  _protected_
- `DamageEffects damageEffects`
- `DamageEffects damageEffects`  
  _protected_
- `DamageEffects damageEffectsPacket`
- `float damageValue`
- `float DEFAULT_MULTIPLIER_PER_EXTRA_ENTITY_HIT`  
  _final_
- `float[] DEFAULT_MULTIPLIERS_PER_ENTITIES_HIT`  
  _final_
- `EffectControllerComponent effectControllerComponent`
- `Label endLabel`
- `Entity entity`
- `String entityStatId`  
  _protected_
- `int entityStatIndex`  
  _private_
- `EntityStatOnHit[] entityStatsOnHit`  
  _protected_
- `TargetedDamage entry`
- `TargetedDamage entry`
- `String failed`  
  _protected_
- `boolean failed`
- `int FAILED_LABEL_INDEX`  
  _final_
- `return false`
- `return false`
- `Damage firstDamage`
- `Vector4d hit`
- `float hitAngleDeg`
- `float hitAngleRad`
- `String hitDetail`
- `Damage[] hits`
- `int i`
- `int i`
- `int i`
- `int i`
- `short i`
- `int index`
- `int index`  
  _protected_
- `Inventory inventory`
- `Item item`
- `ItemStack itemInHand`
- `ItemStack itemStack`
- `String k`
- `String[] keys`
- `Knockback knockback`
- `KnockbackComponent knockbackComponent`
- `float knockbackEnhancementModifier`
- `Float> knockbackEnhancements`
- `double[] knockbackMultiplier`
- `Label[] labels`
- `LivingEntity livingEntity`
- `DynamicMetaStore<Interaction> metaStore`
- `float multiplier`
- `float multiplierPerExtraEntityHit`  
  _protected_
- `float[] multipliersPerEntitiesHit`  
  _protected_
- `String next`  
  _protected_
- `String next`
- `String next`
- `String next`  
  _protected_
- `MetaKey<Integer> NEXT_INDEX`  
  _final_
- `int nextLabel`
- `ObjectIterator<DamageCause> objectIterator`
- `int offset`
- `com.hypixel.hytale.protocol.DamageEntityInteraction p`
- `MetaKey<Damage[]> QUEUED_DAMAGE`  
  _final_
- `Ref<EntityStore> ref`
- `DamageCalculatorSystems.DamageSequence seq`
- `MetaKey<DamageCalculatorSystems.Sequence> SEQUENTIAL_HITS`  
  _final_
- `DamageCalculatorSystems.Sequence sequentialHits`
- `String[] sortedTargetDamageKeys`  
  _protected_
- `Damage.EntitySource source`
- `int SUCCESS_LABEL_INDEX`  
  _final_
- `TargetedDamage> targetedDamage`
- `TargetEntityEffect> targetEntityEffects`
- `Vector3d targetPos`
- `Ref<EntityStore> targetRef`
- `EntitySnapshot targetSnapshot`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `addStatValue(EntityStatMap.Predictable.SELF, this.entityStatIndex, multiplier * this.amount)`
- **ctor** `addToDamage(firstDamage)`
- **ctor** `atan2(attackerPos.x - targetPos.x, attackerPos.z - targetPos.z)`
- **ctor** `atan2(attackerPos.x - hit.x, attackerPos.z - hit.z)`
- **method** `void attemptEntityDamage0(@Nonnull Damage.Source source, @Nonnull InteractionContext context, @Nonnull Ref<EntityStore> attackerRef, @Nonnull Ref<EntityStore> targetRef, @Nullable Vector4d hit)`  
  _private_
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `void calculateKnockbackAndArmorModifiers(@Nonnull DamageClass damageClass, @Nonnull Object2FloatMap<DamageCause> damage, @Nonnull Ref<EntityStore> targetRef, @Nonnull Ref<EntityStore> attackerRef, float[] armorDamageModifiers, double[] knockbackMultiplier, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createLabel()`
- **ctor** `createLabel()`
- **ctor** `createLabel()`
- **ctor** `createLabel()`
- **ctor** `createLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `DamageEntityInteraction()`
- **ctor** `DamageSequence(sequentialHits, damageCalculator)`
- **ctor** `emptyMap()`
- **ctor** `EntitySource(ref)`
- **method** `public EntityStatOnHit()`
- **ctor** `EntityStatOnHit(this.entityStatIndex, this.amount, this.multipliersPerEntitiesHit, this.multiplierPerExtraEntityHit)`
- **ctor** `floatValue()`
- **ctor** `for(int i = 0; i < keys.length; i++)`
- **ctor** `for(Damage queue : queuedDamage)`
- **ctor** `for(AngledDamage damage : this.angledDamage)`
- **ctor** `for(String k : this.sortedTargetDamageKeys)`
- **ctor** `for(int i = 0; i < this.angledDamage.length; i++)`
- **ctor** `for(int i = 0; i < this.entityStatsOnHit.length; i++)`
- **ctor** `for(int i = 0; i < this.angledDamage.length; i++)`
- **ctor** `for(Damage damageEvent : hits)`
- **ctor** `for(i = 0; i < armorContainer.getCapacity()`
- **ctor** `for(StaticModifier staticModifier : armorDamageEnhancementValue)`
- **ctor** `for(StaticModifier modifier : damageClassModifier)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(k)`
- **ctor** `get(hitDetail)`
- **ctor** `get(damageCause)`
- **ctor** `get(damageClass)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getArmor()`
- **ctor** `getCommandBuffer()`
- **ctor** `getCommandBuffer()`
- **ctor** `getDamageEnhancementValues()`
- **ctor** `getEntity(attackerRef, componentAccessor)`
- **ctor** `getIfPresentMetaObject(HIT_DETAIL)`
- **ctor** `getIndex(entityStatOnHitInteraction.entityStatId)`
- **ctor** `getInteractionIdOrUnknown(this.next)`
- **ctor** `getInteractionIdOrUnknown(this.failed)`
- **ctor** `getInteractionIdOrUnknown(this.blocked)`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `getKnockback()`
- **ctor** `getKnockbackEnhancements()`
- **ctor** `getMetaObject(Interaction.HIT_LOCATION)`
- **ctor** `getMetaObject(SelectInteraction.SELECT_META_STORE)`
- **ctor** `getMetaObject(SEQUENTIAL_HITS)`
- **ctor** `getOwningEntity()`
- **ctor** `getPosition()`
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **ctor** `getTargetEntity()`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `hasNext()`
- **ctor** `if(SelectInteraction.SHOW_VISUAL_DEBUG && hit != null)`
- **ctor** `if(failed)`
- **method** `else if(blocked)`
- **ctor** `if(this.angledDamage != null)`
- **ctor** `if(this.angledDamage != null)`
- **ctor** `if(this.entityStatsOnHit != null)`
- **ctor** `if(this.angledDamage != null)`
- **ctor** `if(hitDetail != null)`
- **ctor** `if(entry != null)`
- **ctor** `if(attackerHeadRotationComponent != null)`
- **ctor** `if(knockbackComponent == null)`
- **ctor** `if(hits.length > 0)`
- **ctor** `if(damageEffects != null)`
- **ctor** `if(hit != null)`
- **ctor** `if(effectControllerComponent != null)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(inventory == null)`
- **ctor** `if(armorDamageEnhancementMap != null)`
- **ctor** `if(armorDamageEnhancementValue != null)`
- **ctor** `if(hits == 0)`
- **ctor** `if(hits <= this.multipliersPerEntitiesHit.length)`
- **ctor** `intValue()`
- **ctor** `iterator()`
- **ctor** `jump(endLabel)`
- **ctor** `jump(endLabel)`
- **ctor** `jump(endLabel)`
- **ctor** `jump(endLabel)`
- **ctor** `jump(endLabel)`
- **method** `new KnockbackComponent()`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `next()`
- **method** `new Object2ObjectOpenHashMap()`
- **method** `boolean processDamage(@Nonnull InteractionContext context, @Nullable Damage[] queuedDamage)`  
  _private_
- **ctor** `processDamage(context, hits)`
- **method** `void processEntityStatsOnHit(int hits, @Nonnull EntityStatMap statMap)`  
  _public_
- **ctor** `putMetaObject(DamageCalculatorSystems.DAMAGE_SEQUENCE, seq)`
- **ctor** `putMetaObject(Damage.KNOCKBACK_COMPONENT, knockbackComponent)`
- **ctor** `putMetaObject(Damage.HIT_LOCATION, hit)`
- **ctor** `putMetaObject(QUEUED_DAMAGE, hits)`
- **ctor** `registerMetaObject()`
- **ctor** `registerMetaObject()`
- **ctor** `resolveLabel(endLabel)`
- **ctor** `setEntityStatOnHit(this.entityStatsOnHit)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `toAngledDamagePacket()`
- **method** `com.hypixel.hytale.protocol.AngledDamage toAngledDamagePacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `com.hypixel.hytale.protocol.EntityStatOnHit toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `com.hypixel.hytale.protocol.TargetedDamage toTargetedDamagePacket()`  
  _public_
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

### Class `damageClass`

```java
Class damageClass
```

#### Fields

- `ItemContainer armorContainer`
- `StaticModifier[]> armorDamageEnhancementMap`
- `StaticModifier[] armorDamageEnhancementValue`
- `DamageCause damageCause`
- `StaticModifier[] damageClassModifier`
- `EffectControllerComponent effectControllerComponent`
- `Entity entity`
- `short i`
- `Inventory inventory`
- `Item item`
- `ItemStack itemStack`
- `float knockbackEnhancementModifier`
- `Float> knockbackEnhancements`
- `LivingEntity livingEntity`
- `ObjectIterator<DamageCause> objectIterator`

#### Methods / Constructors

- **ctor** `floatValue()`
- **ctor** `for(i = 0; i < armorContainer.getCapacity()`
- **ctor** `for(StaticModifier staticModifier : armorDamageEnhancementValue)`
- **ctor** `for(StaticModifier modifier : damageClassModifier)`
- **ctor** `get(damageCause)`
- **ctor** `get(damageClass)`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getAmount()`
- **ctor** `getArmor()`
- **ctor** `getDamageEnhancementValues()`
- **ctor** `getEntity(attackerRef, componentAccessor)`
- **ctor** `getInventory()`
- **ctor** `getItem()`
- **ctor** `getItemStack(i)`
- **ctor** `getKnockbackEnhancements()`
- **ctor** `hasNext()`
- **ctor** `if(effectControllerComponent != null)`
- **ctor** `if(entity instanceof LivingEntity)`
- **ctor** `if(inventory == null)`
- **ctor** `if(armorDamageEnhancementMap != null)`
- **ctor** `if(armorDamageEnhancementValue != null)`
- **ctor** `iterator()`
- **ctor** `next()`

### class `TargetedDamage`

```java
static class TargetedDamage
```

#### Fields

- `BuilderCodec<TargetedDamage> CODEC`  
  _final_
- `DamageCalculator damageCalculator`  
  _protected_
- `DamageEffects damageEffects`  
  _protected_
- `int index`  
  _protected_
- `String next`  
  _protected_
- `TargetEntityEffect> targetEntityEffects`

#### Methods / Constructors

- **ctor** `build()`
- **method** `String toString()`  
  _public_
- **method** `com.hypixel.hytale.protocol.TargetedDamage toTargetedDamagePacket()`  
  _public_

### class `AngledDamage`

```java
static class AngledDamage extends TargetedDamage /* */
```

#### Fields

- `float angleDistanceRad`  
  _protected_
- `float angleRad`  
  _protected_
- `BuilderCodec<AngledDamage> CODEC`  
  _final_
- `DamageEffects damageEffectsPacket`

#### Methods / Constructors

- **ctor** `build()`
- **method** `com.hypixel.hytale.protocol.AngledDamage toAngledDamagePacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `EntityStatOnHit`

```java
static class EntityStatOnHit implements NetworkSerializable<com.hypixel.hytale.protocol.EntityStatOnHit> /* */
```

#### Fields

- `float amount`  
  _protected_
- `BuilderCodec<EntityStatOnHit> CODEC`  
  _final_
- `float DEFAULT_MULTIPLIER_PER_EXTRA_ENTITY_HIT`  
  _final_
- `float[] DEFAULT_MULTIPLIERS_PER_ENTITIES_HIT`  
  _final_
- `String entityStatId`  
  _protected_
- `int entityStatIndex`  
  _private_
- `float multiplier`
- `float multiplierPerExtraEntityHit`  
  _protected_
- `float[] multipliersPerEntitiesHit`  
  _protected_

#### Methods / Constructors

- **ctor** `addStatValue(EntityStatMap.Predictable.SELF, this.entityStatIndex, multiplier * this.amount)`
- **ctor** `build()`
- **method** `public EntityStatOnHit()`
- **ctor** `EntityStatOnHit(this.entityStatIndex, this.amount, this.multipliersPerEntitiesHit, this.multiplierPerExtraEntityHit)`
- **ctor** `getIndex(entityStatOnHitInteraction.entityStatId)`
- **ctor** `if(hits == 0)`
- **ctor** `if(hits <= this.multipliersPerEntitiesHit.length)`
- **method** `void processEntityStatsOnHit(int hits, @Nonnull EntityStatMap statMap)`  
  _public_
- **method** `com.hypixel.hytale.protocol.EntityStatOnHit toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

