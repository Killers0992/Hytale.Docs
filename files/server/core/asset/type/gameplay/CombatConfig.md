# server/core/asset/type/gameplay/CombatConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/CombatConfig.java`

## Types

### class `CombatConfig`

```java
public class CombatConfig
```

#### Fields

- `BuilderCodec<CombatConfig> CODEC`  
  _final_
- `boolean disableNpcIncomingDamage`  
  _protected_
- `boolean disablePlayerIncomingDamage`  
  _protected_
- `boolean displayCombatText`  
  _protected_
- `boolean displayHealthBars`  
  _protected_
- `Duration outOfCombatDelay`  
  _protected_
- `String staminaBrokenEffectId`  
  _protected_
- `int staminaBrokenEffectIndex`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CombatConfig()`
- **ctor** `getIndex(this.staminaBrokenEffectId)`
- **method** `Duration getOutOfCombatDelay()`  
  _public_
- **method** `int getStaminaBrokenEffectIndex()`  
  _public_
- **method** `boolean isDisplayCombatText()`  
  _public_
- **method** `boolean isDisplayHealthBars()`  
  _public_
- **method** `boolean isNpcIncomingDamageDisabled()`  
  _public_
- **method** `boolean isPlayerIncomingDamageDisabled()`  
  _public_
- **ctor** `ofMillis(5000L)`

