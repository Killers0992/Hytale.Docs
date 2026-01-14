# server/core/modules/entitystats/asset/condition/OutOfCombatCondition.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entitystats/asset/condition/OutOfCombatCondition.java`

## Types

### class `OutOfCombatCondition`

```java
public class OutOfCombatCondition extends Condition /* */
```

#### Fields

- `BuilderCodec<OutOfCombatCondition> CODEC`  
  _final_
- `CombatConfig combatConfig`
- `DamageDataComponent damageDataComponent`
- `Duration delay`  
  _protected_
- `Duration delayToUse`
- `Instant lastCombatAction`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean eval0(@Nonnull ComponentAccessor<EntityStore> componentAccessor, @Nonnull Ref<EntityStore> ref, @Nonnull Instant currentTime)`  
  _public_
- **ctor** `getCombatConfig()`
- **ctor** `getLastCombatAction()`
- **ctor** `getOutOfCombatDelay()`
- **ctor** `getWorld()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

