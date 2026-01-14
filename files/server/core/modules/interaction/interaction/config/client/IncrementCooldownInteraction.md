# server/core/modules/interaction/interaction/config/client/IncrementCooldownInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/IncrementCooldownInteraction.java`

## Types

### class `IncrementCooldownInteraction`

```java
public class IncrementCooldownInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `int charge`  
  _private_
- `float chargeTime`  
  _private_
- `BuilderCodec<IncrementCooldownInteraction> CODEC`  
  _final_
- `String cooldown`  
  _private_
- `CooldownHandler.Cooldown cooldown`
- `String cooldownId`
- `float cooldownTime`  
  _private_
- `boolean interruptRecharge`  
  _private_
- `com.hypixel.hytale.protocol.IncrementCooldownInteraction p`
- `InteractionCooldown rootCooldown`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCooldown()`
- **ctor** `getCooldown(cooldownId)`
- **ctor** `if(rootCooldown != null)`
- **ctor** `if(cooldown == null)`
- **ctor** `if(this.cooldownTime != 0.0F)`
- **ctor** `if(this.charge != 0)`
- **ctor** `if(this.chargeTime != 0.0F)`
- **ctor** `increaseChargeTime(this.chargeTime)`
- **ctor** `increaseTime(this.cooldownTime)`
- **ctor** `IncrementCooldownInteraction()`
- **ctor** `processCooldown(cooldownHandler, cooldownId)`
- **method** `void processCooldown(@Nonnull CooldownHandler cooldownHandler, @Nonnull String cooldownId)`  
  _protected_
- **ctor** `replenishCharge(this.charge, this.interruptRecharge)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

