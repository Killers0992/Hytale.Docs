# server/core/modules/interaction/interaction/config/none/simple/ApplyEffectInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/simple/ApplyEffectInteraction.java`

## Types

### class `ApplyEffectInteraction`

```java
public class ApplyEffectInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<ApplyEffectInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `EffectControllerComponent effectControllerComponent`
- `String effectId`  
  _private_
- `EntityEffect entityEffect`
- `InteractionTarget entityTarget`  
  _private_
- `com.hypixel.hytale.protocol.ApplyEffectInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `ApplyEffectInteraction()`
- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getAsset(this.effectId)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(context, ref)`
- **ctor** `getIndex(this.effectId)`
- **ctor** `if(entityEffect == null)`
- **ctor** `if(effectControllerComponent != null)`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `toProtocol()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

