# server/core/modules/interaction/interaction/CooldownHandler.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/CooldownHandler.java`

## Types

### class `CooldownHandler`

```java
final class CooldownHandler implements Tickable /* */
```

#### Fields

- `int chargeCount`  
  _private_
- `float[] charges`  
  _private_
- `float chargeTimeMax`
- `float chargeTimeMax`
- `float chargeTimer`  
  _private_
- `Cooldown cooldown`
- `Cooldown cooldown`
- `float cooldownMax`  
  _private_
- `Cooldown> cooldowns`
- `return false`
- `return false`
- `boolean interruptRecharge`  
  _final_
- `float remainingCooldown`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `clamp(this.chargeCount + amount, 0, this.charges.length)`
- **ctor** `clamp(this.remainingCooldown + time, 0.0F, this.cooldownMax)`
- **ctor** `clamp(this.chargeTimer + time, 0.0F, chargeTimeMax)`
- **method** `public Cooldown(float cooldownMax, @Nonnull float[] charges, boolean interruptRecharge)`
- **ctor** `deductCharge()`
- **method** `void deductCharge()`  
  _public_
- **ctor** `get(id)`
- **ctor** `get(id)`
- **method** `float[] getCharges()`  
  _public_
- **ctor** `getCooldown(id, maxTime, chargeTimes, true, interruptRecharge)`
- **method** `Cooldown getCooldown(@Nonnull String id, float maxTime, @Nonnull float[] chargeTimes, boolean force, boolean interruptRecharge)`  
  _public_
- **method** `Cooldown getCooldown(@Nonnull String id)`  
  _public_
- **method** `float getCooldown()`  
  _public_
- **method** `boolean hasCooldown(boolean deduct)`  
  _public_
- **method** `boolean hasMaxCharges()`  
  _public_
- **ctor** `if(cooldown != null)`
- **ctor** `if(this.remainingCooldown > cooldownMax)`
- **ctor** `if(this.chargeCount > charges.length)`
- **ctor** `if(this.remainingCooldown <= 0.0F && this.chargeCount > 0)`
- **ctor** `if(deduct)`
- **ctor** `if(this.chargeCount > 0)`
- **ctor** `if(this.interruptRecharge)`
- **ctor** `if(this.chargeTimer >= chargeTimeMax)`
- **ctor** `if(interrupt && amount != 0)`
- **method** `void increaseChargeTime(float time)`  
  _public_
- **method** `void increaseTime(float time)`  
  _public_
- **method** `boolean interruptRecharge()`  
  _public_
- **method** `boolean isOnCooldown(@Nonnull RootInteraction root, @Nonnull String id, float maxTime, @Nonnull float[] chargeTimes, boolean interruptRecharge)`  
  _public_
- **method** `void replenishCharge(int amount, boolean interrupt)`  
  _public_
- **ctor** `resetCharges()`
- **ctor** `resetCharges()`
- **method** `void resetCharges()`  
  _public_
- **method** `void resetCooldown(@Nonnull String id, float maxTime, @Nonnull float[] chargeTimes, boolean interruptRecharge)`  
  _public_
- **ctor** `resetCooldown()`
- **method** `void resetCooldown()`  
  _public_
- **ctor** `resetCooldown()`
- **ctor** `return(this.chargeCount >= this.charges.length)`
- **ctor** `setCharges(charges)`
- **method** `void setCharges(@Nonnull float[] charges)`  
  _public_
- **ctor** `setCooldownMax(cooldownMax)`
- **method** `void setCooldownMax(float cooldownMax)`  
  _public_
- **method** `void tick(float dt)`  
  _public_
- **method** `boolean tick(float dt)`  
  _public_

### class `Cooldown`

```java
static class Cooldown
```

#### Fields

- `int chargeCount`  
  _private_
- `float[] charges`  
  _private_
- `float chargeTimeMax`
- `float chargeTimeMax`
- `float chargeTimer`  
  _private_
- `float cooldownMax`  
  _private_
- `return false`
- `boolean interruptRecharge`  
  _final_
- `float remainingCooldown`  
  _private_
- `return true`

#### Methods / Constructors

- **ctor** `clamp(this.chargeCount + amount, 0, this.charges.length)`
- **ctor** `clamp(this.remainingCooldown + time, 0.0F, this.cooldownMax)`
- **ctor** `clamp(this.chargeTimer + time, 0.0F, chargeTimeMax)`
- **method** `public Cooldown(float cooldownMax, @Nonnull float[] charges, boolean interruptRecharge)`
- **ctor** `deductCharge()`
- **method** `void deductCharge()`  
  _public_
- **method** `float[] getCharges()`  
  _public_
- **method** `float getCooldown()`  
  _public_
- **method** `boolean hasCooldown(boolean deduct)`  
  _public_
- **method** `boolean hasMaxCharges()`  
  _public_
- **ctor** `if(this.remainingCooldown > cooldownMax)`
- **ctor** `if(this.chargeCount > charges.length)`
- **ctor** `if(this.remainingCooldown <= 0.0F && this.chargeCount > 0)`
- **ctor** `if(deduct)`
- **ctor** `if(this.chargeCount > 0)`
- **ctor** `if(this.interruptRecharge)`
- **ctor** `if(this.chargeTimer >= chargeTimeMax)`
- **ctor** `if(interrupt && amount != 0)`
- **method** `void increaseChargeTime(float time)`  
  _public_
- **method** `void increaseTime(float time)`  
  _public_
- **method** `boolean interruptRecharge()`  
  _public_
- **method** `void replenishCharge(int amount, boolean interrupt)`  
  _public_
- **ctor** `resetCharges()`
- **method** `void resetCharges()`  
  _public_
- **method** `void resetCooldown()`  
  _public_
- **ctor** `resetCooldown()`
- **ctor** `return(this.chargeCount >= this.charges.length)`
- **ctor** `setCharges(charges)`
- **method** `void setCharges(@Nonnull float[] charges)`  
  _public_
- **ctor** `setCooldownMax(cooldownMax)`
- **method** `void setCooldownMax(float cooldownMax)`  
  _public_
- **method** `boolean tick(float dt)`  
  _public_

