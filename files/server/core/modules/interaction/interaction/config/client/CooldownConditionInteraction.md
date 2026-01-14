# server/core/modules/interaction/interaction/config/client/CooldownConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/CooldownConditionInteraction.java`

## Types

### class `CooldownConditionInteraction`

```java
public class CooldownConditionInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<CooldownConditionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String cooldown`  
  _private_
- `CooldownHandler.Cooldown cooldown`
- `com.hypixel.hytale.protocol.CooldownConditionInteraction p`
- `Player playerComponent`
- `Ref<EntityStore> ref`
- `InteractionSyncData state`

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean checkCooldown(@Nonnull CooldownHandler cooldownHandler, @Nonnull String cooldownId)`  
  _protected_
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `CooldownConditionInteraction()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getCooldown(cooldownId)`
- **ctor** `getEntity()`
- **ctor** `getState()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

