# server/core/modules/interaction/interaction/config/client/UseEntityInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/UseEntityInteraction.java`

## Types

### class `UseEntityInteraction`

```java
public class UseEntityInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `InteractionSyncData chainData`
- `BuilderCodec<UseEntityInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `String interaction`
- `Interactions interactionsComponent`
- `Ref<EntityStore> targetRef`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _final_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **ctor** `getInteractionId(type)`
- **ctor** `getRefFromNetworkId(chainData.entityId)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(interactionsComponent != null)`
- **ctor** `if(interaction == null)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **ctor** `UseEntityInteraction()`

