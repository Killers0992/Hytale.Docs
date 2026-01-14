# server/npc/util/DamageData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/util/DamageData.java`

## Types

### class `DamageData`

```java
public class DamageData
```

#### Fields

- `Ref<EntityStore> attacker`
- `return attacker`
- `double d`
- `Object2DoubleMap<DamageCause> damageByCause`  
  _final_
- `double damageByEntity`
- `DamageData damageData`
- `return damageData`
- `Object2DoubleMap<Ref<EntityStore>> damageInflicted`  
  _final_
- `Object2DoubleMap<Ref<EntityStore>> damageSuffered`  
  _final_
- `return kill`
- `Vector3d> kills`
- `double maxDamageInflicted`  
  _private_
- `double maxDamageSuffered`  
  _private_
- `Ref<EntityStore> mostDamagedVictim`  
  _private_
- `Ref<EntityStore> mostPersistentAttacker`  
  _private_
- `return null`
- `return null`
- `return null`
- `return null`
- `ObjectIterator<Ref<EntityStore>> objectIterator`
- `Player playerComponent`
- `PlayerSettings playerSettingsComponent`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `DamageData clone()`  
  _public_
- **ctor** `containsKey(entity)`
- **ctor** `containsKey(cause)`
- **method** `public DamageData()`
- **method** `new DamageData()`
- **ctor** `get(entity)`
- **method** `Ref<EntityStore> getAnyAttacker()`  
  _public_
- **method** `Ref<EntityStore> getAnyKilled()`  
  _public_
- **method** `double getDamage(DamageCause cause)`  
  _public_
- **ctor** `getDouble(cause)`
- **method** `Vector3d getKillPosition(Ref<EntityStore> entity)`  
  _public_
- **method** `double getMaxDamageInflicted()`  
  _public_
- **method** `double getMaxDamageSuffered()`  
  _public_
- **method** `Ref<EntityStore> getMostDamagedVictim()`  
  _public_
- **method** `Ref<EntityStore> getMostDamagingAttacker()`  
  _public_
- **ctor** `getRef()`
- **ctor** `hasNext()`
- **method** `boolean hasSufferedDamage(DamageCause cause)`  
  _public_
- **method** `boolean haveKill()`  
  _public_
- **method** `boolean haveKilled(Ref<EntityStore> entity)`  
  _public_
- **ctor** `if(d > this.maxDamageInflicted)`
- **ctor** `if(damageByEntity > this.maxDamageSuffered)`
- **ctor** `isEmpty()`
- **ctor** `iterator()`
- **ctor** `mergeDouble(target, amount, Double::sum)`
- **ctor** `next()`
- **method** `new Object2DoubleOpenHashMap()`
- **method** `new Object2DoubleOpenHashMap()`
- **method** `new Object2DoubleOpenHashMap()`
- **method** `void onInflictedDamage(Ref<EntityStore> target, double amount)`  
  _public_
- **method** `void onKill(@Nonnull Ref<EntityStore> victim, @Nonnull Vector3d position)`  
  _public_
- **method** `void onSufferedDamage(@Nonnull CommandBuffer<EntityStore> commandBuffer, @Nonnull Damage damage)`  
  _public_
- **ctor** `put(victim, position)`
- **ctor** `putAll(this.kills)`
- **ctor** `reset()`
- **method** `void reset()`  
  _public_
- **method** `String toString()`  
  _public_

