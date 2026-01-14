# server/core/asset/type/entityeffect/config/EntityEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/entityeffect/config/EntityEffect.java`

## Types

### class `EntityEffect`

```java
public class EntityEffect implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, EntityEffect>>, NetworkSerializable<EntityEffect> /* */
```

#### Fields

- `ApplicationEffects applicationEffects`  
  _protected_
- `EntityEffect cached`
- `return cached`
- `SoftReference<EntityEffect> cachedPacket`  
  _private_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `EntityEffect> CODEC`
- `DamageCalculator damageCalculator`  
  _protected_
- `float damageCalculatorCooldown`  
  _protected_
- `DamageEffects damageEffects`  
  _protected_
- `StaticModifier[]> damageResistanceValues`
- `StaticModifier[]> damageResistanceValuesRaw`
- `AssetExtraInfo.Data data`  
  _protected_
- `boolean debuff`  
  _protected_
- `float duration`  
  _protected_
- `Int2FloatMap entityStats`  
  _protected_
- `String id`  
  _protected_
- `boolean infinite`  
  _protected_
- `boolean invulnerable`  
  _protected_
- `String locale`  
  _protected_
- `String localRemovalSoundEventId`  
  _protected_
- `int localRemovalSoundEventIndex`  
  _transient_
- `String modelChange`  
  _protected_
- `ModelOverride modelOverride`  
  _protected_
- `String name`  
  _protected_
- `OverlapBehavior overlapBehavior`  
  _protected_
- `EntityEffect packet`
- `return packet`
- `StaticModifier[]> rawStatModifiers`
- `RemovalBehavior removalBehavior`  
  _protected_
- `DamageEffects statModifierEffects`  
  _protected_
- `Int2ObjectMap<StaticModifier[]> statModifiers`  
  _protected_
- `String statusEffectIcon`  
  _protected_
- `EntityEffect>> STORE`
- `return STORE`
- `Object2FloatMap<String> unknownEntityStats`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `ValueType valueType`  
  _protected_
- `String worldRemovalSoundEventId`  
  _protected_
- `int worldRemovalSoundEventIndex`  
  _transient_

#### Methods / Constructors

- **ctor** `afterDecode(entityEffect -> { entityEffect.entityStats = EntityStatsModule.resolveEntityStats(entityEffect.unknownEntityStats)`
- **ctor** `build()`
- **ctor** `convertStringKeyToDamageCause(entityEffect.damageResistanceValuesRaw)`
- **method** `public EntityEffect(@Nonnull String id)`
- **method** `new EntityEffect()`
- **method** `protected EntityEffect()`
- **ctor** `get()`
- **method** `ApplicationEffects getApplicationEffects()`  
  _public_
- **method** `EntityEffect> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `EntityEffect>> getAssetStore()`
- **ctor** `getAssetStore(EntityEffect.class)`
- **method** `DamageCalculator getDamageCalculator()`  
  _public_
- **method** `float getDamageCalculatorCooldown()`  
  _public_
- **method** `DamageEffects getDamageEffects()`  
  _public_
- **method** `StaticModifier[]> getDamageResistanceValues()`
- **method** `float getDuration()`  
  _public_
- **method** `Int2FloatMap getEntityStats()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(entityEffect.worldRemovalSoundEventId)`
- **ctor** `getIndex(entityEffect.localRemovalSoundEventId)`
- **method** `String getLocale()`  
  _public_
- **method** `String getModelChange()`  
  _public_
- **method** `ModelOverride getModelOverride()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `OverlapBehavior getOverlapBehavior()`  
  _public_
- **method** `RemovalBehavior getRemovalBehavior()`  
  _public_
- **method** `DamageEffects getStatModifierEffects()`  
  _public_
- **method** `Int2ObjectMap<StaticModifier[]> getStatModifiers()`  
  _public_
- **method** `String getStatusEffectIcon()`  
  _public_
- **method** `ValueType getValueType()`  
  _public_
- **method** `boolean isDebuff()`  
  _public_
- **method** `boolean isInfinite()`  
  _public_
- **method** `boolean isInvulnerable()`  
  _public_
- **method** `new MatchException(null, null)`
- **ctor** `resolveEntityStats(entityEffect.rawStatModifiers)`
- **ctor** `switch(this.overlapBehavior)`
- **method** `EntityEffect toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

### Enum `to`

```java
Enum to
```

#### Methods / Constructors

- **ctor** `convertStringKeyToDamageCause(entityEffect.damageResistanceValuesRaw)`
- **ctor** `getIndex(entityEffect.worldRemovalSoundEventId)`
- **ctor** `getIndex(entityEffect.localRemovalSoundEventId)`
- **ctor** `resolveEntityStats(entityEffect.unknownEntityStats)`
- **ctor** `resolveEntityStats(entityEffect.rawStatModifiers)`

