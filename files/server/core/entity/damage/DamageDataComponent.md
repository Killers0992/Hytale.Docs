# server/core/entity/damage/DamageDataComponent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/damage/DamageDataComponent.java`

## Types

### class `DamageDataComponent`

```java
public class DamageDataComponent implements Component<EntityStore> /* */
```

#### Fields

- `WieldingInteraction currentWielding`  
  _private_
- `DamageDataComponent damageDataComponent`
- `return damageDataComponent`
- `Instant lastChargeTime`  
  _private_
- `Instant lastCombatAction`  
  _private_
- `Instant lastDamageTime`  
  _private_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new DamageDataComponent()`
- **method** `DamageDataComponent> getComponentType()`
- **method** `WieldingInteraction getCurrentWielding()`  
  _public_
- **ctor** `getDamageDataComponentType()`
- **method** `Instant getLastChargeTime()`  
  _public_
- **method** `Instant getLastCombatAction()`  
  _public_
- **method** `Instant getLastDamageTime()`  
  _public_
- **method** `void setCurrentWielding(@Nullable WieldingInteraction currentWielding)`  
  _public_
- **method** `void setLastChargeTime(@Nonnull Instant lastChargeTime)`  
  _public_
- **method** `void setLastCombatAction(@Nonnull Instant lastCombatAction)`  
  _public_
- **method** `void setLastDamageTime(@Nonnull Instant lastDamageTime)`  
  _public_

