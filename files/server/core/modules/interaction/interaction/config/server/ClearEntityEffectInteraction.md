# server/core/modules/interaction/interaction/config/server/ClearEntityEffectInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/server/ClearEntityEffectInteraction.java`

## Types

### class `ClearEntityEffectInteraction`

```java
public class ClearEntityEffectInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<ClearEntityEffectInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `EffectControllerComponent effectControllerComponent`
- `EntityEffect entityEffect`
- `String entityEffectId`  
  _protected_
- `InteractionTarget entityTarget`  
  _private_
- `com.hypixel.hytale.protocol.ClearEntityEffectInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `ClearEntityEffectInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getAsset(this.entityEffectId)`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(context, ref)`
- **ctor** `getIndex(this.entityEffectId)`
- **ctor** `if(entityEffect == null)`
- **ctor** `if(effectControllerComponent != null)`
- **ctor** `toProtocol()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

