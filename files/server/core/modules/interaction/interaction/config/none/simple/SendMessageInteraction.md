# server/core/modules/interaction/interaction/config/none/simple/SendMessageInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/simple/SendMessageInteraction.java`

## Types

### class `SendMessageInteraction`

```java
public class SendMessageInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<SendMessageInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Entity entity`
- `String key`  
  _private_
- `String message`  
  _private_
- `IMessageReceiver messageReceiver`
- `Ref<EntityStore> ref`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getOwningEntity()`
- **ctor** `if(entity instanceof IMessageReceiver)`
- **ctor** `if(this.key != null)`
- **method** `public SendMessageInteraction(@Nonnull String id, @Nonnull String message)`
- **method** `public SendMessageInteraction()`
- **ctor** `super(id)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

