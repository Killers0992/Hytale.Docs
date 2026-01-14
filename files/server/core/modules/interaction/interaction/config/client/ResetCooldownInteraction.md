# server/core/modules/interaction/interaction/config/client/ResetCooldownInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ResetCooldownInteraction.java`

## Types

### class `ResetCooldownInteraction`

```java
public class ResetCooldownInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `InteractionChain chain`
- `float[] charges`
- `float[] charges`
- `BuilderCodec<ResetCooldownInteraction> CODEC`  
  _final_
- `InteractionCooldown cooldown`  
  _private_
- `CooldownHandler.Cooldown cooldown`
- `String cooldownId`
- `float cooldownTime`
- `boolean interruptRecharge`
- `boolean interruptRecharge`
- `com.hypixel.hytale.protocol.ResetCooldownInteraction p`
- `CooldownHandler.Cooldown possibleCooldown`
- `InteractionCooldown rootCooldown`
- `RootInteraction rootInteraction`
- `float time`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getChain()`
- **ctor** `getCharges()`
- **ctor** `getCooldown()`
- **ctor** `getCooldown(cooldownId)`
- **ctor** `getCooldown()`
- **ctor** `getCooldown(cooldownId, time, charges, true, interruptRecharge)`
- **ctor** `getId()`
- **ctor** `getInitialRootInteraction()`
- **ctor** `if(this.cooldown != null)`
- **ctor** `if(cooldownId == null)`
- **ctor** `if(rootCooldown != null)`
- **ctor** `if(rootCooldown.cooldown > 0.0F)`
- **ctor** `if(rootCooldown.interruptRecharge)`
- **ctor** `if(rootCooldown.chargeTimes != null && rootCooldown.chargeTimes.length > 0)`
- **ctor** `if(cooldownId == null)`
- **ctor** `if(possibleCooldown != null)`
- **ctor** `if(cooldownTime > 0.0F)`
- **ctor** `if(chargeTimes != null && chargeTimes.length > 0)`
- **ctor** `if(interruptRecharge0)`
- **ctor** `if(cooldown != null)`
- **ctor** `interruptRecharge()`
- **ctor** `resetCharges()`
- **ctor** `resetCooldown(context, cooldownHandler, cooldownId, cooldownTime, charges, interruptRecharge)`
- **method** `void resetCooldown(@Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler, @Nullable String cooldownId, float cooldownTime, @Nullable float[] chargeTimes, boolean interruptRecharge0)`  
  _static_
- **ctor** `resetCooldown()`
- **ctor** `ResetCooldownInteraction()`
- **ctor** `setCharges(charges)`
- **ctor** `setCooldownMax(time)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

