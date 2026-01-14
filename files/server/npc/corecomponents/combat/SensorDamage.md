# server/npc/corecomponents/combat/SensorDamage.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/npc/corecomponents/combat/SensorDamage.java`

## Types

### class `SensorDamage`

```java
public class SensorDamage extends SensorBase
```

#### Fields

- `Ref<EntityStore> attackerRef`
- `boolean combatDamage`  
  _final_
- `CombatSupport combatSupport`
- `DamageData damageData`
- `int[] damageGroups`
- `boolean drowningDamage`  
  _final_
- `boolean environmentDamage`  
  _final_
- `return false`
- `return false`
- `boolean friendlyDamage`  
  _final_
- `NPCEntity npcComponent`
- `boolean otherDamage`  
  _final_
- `EntityPositionProvider positionProvider`  
  _final_
- `int targetSlot`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `new EntityPositionProvider()`
- **ctor** `getAnyAttacker()`
- **ctor** `getCombatSupport()`
- **ctor** `getDamageData()`
- **ctor** `getDisableDamageGroups()`
- **ctor** `getMostDamagingAttacker()`
- **method** `InfoProvider getSensorInfo()`  
  _public_
- **ctor** `getTargetSlot(support)`
- **ctor** `if(this.combatDamage)`
- **ctor** `if(attackerRef == null)`
- **ctor** `if(attackerRef != null)`
- **ctor** `if(this.friendlyDamage)`
- **ctor** `if(this.targetSlot >= 0)`
- **ctor** `isCombatDamage()`
- **ctor** `isDrowningDamage()`
- **ctor** `isEnvironmentDamage()`
- **ctor** `isFriendlyDamage()`
- **ctor** `isOtherDamage()`
- **method** `boolean matches(@Nonnull Ref<EntityStore> ref, @Nonnull Role role, double dt, @Nonnull Store<EntityStore> store)`  
  _public_
- **method** `public SensorDamage(@Nonnull BuilderSensorDamage builder, @Nonnull BuilderSupport support)`
- **ctor** `setMarkedEntity(this.targetSlot, attackerRef)`

