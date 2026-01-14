# server/core/modules/interaction/interaction/config/none/CancelChainInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/CancelChainInteraction.java`

## Types

### class `CancelChainInteraction`

```java
public class CancelChainInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `String chainId`  
  _protected_
- `BuilderCodec<CancelChainInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `ChainingInteraction.Data dataComponent`
- `com.hypixel.hytale.protocol.CancelChainInteraction p`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `CancelChainInteraction()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `removeInt(this.chainId)`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_

