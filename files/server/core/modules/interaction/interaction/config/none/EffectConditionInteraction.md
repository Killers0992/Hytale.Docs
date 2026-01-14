# server/core/modules/interaction/interaction/config/none/EffectConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/EffectConditionInteraction.java`

## Types

### class `EffectConditionInteraction`

```java
public class EffectConditionInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `Int2ObjectMap<ActiveEntityEffect> activeEffects`
- `BuilderCodec<EffectConditionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `EffectControllerComponent effectControllerComponent`
- `EntityEffect> entityEffectAssetMap`
- `String[] entityEffectIds`  
  _protected_
- `int[] entityEffectIndexes`  
  _protected_
- `int[] entityEffectIndexes`
- `return entityEffectIndexes`
- `InteractionTarget entityTarget`  
  _private_
- `int i`
- `int i`
- `Match match`  
  _protected_
- `com.hypixel.hytale.protocol.EffectConditionInteraction p`
- `Ref<EntityStore> ref`
- `Ref<EntityStore> targetRef`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `EffectConditionInteraction()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `for(int i = 0; i < this.entityEffectIndexes.length; i++)`
- **ctor** `for(int i = 0; i < entityEffectIds.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getActiveEffects()`
- **ctor** `getAssetMap()`
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(context, ref)`
- **ctor** `getIndex(entityEffectIds[i])`
- **ctor** `if(effectControllerComponent == null)`
- **method** `int[] resolveEntityEffects(@Nullable String[] entityEffectIds)`  
  _static_
- **ctor** `switch(this.match)`
- **ctor** `toProtocol()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

