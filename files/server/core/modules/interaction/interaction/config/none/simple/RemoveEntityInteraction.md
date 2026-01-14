# server/core/modules/interaction/interaction/config/none/simple/RemoveEntityInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/simple/RemoveEntityInteraction.java`

## Types

### class `RemoveEntityInteraction`

```java
public class RemoveEntityInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<RemoveEntityInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `InteractionTarget entityTarget`  
  _private_
- `com.hypixel.hytale.protocol.RemoveEntityInteraction p`
- `Ref<EntityStore> ref`
- `Store<EntityStore> store`
- `Ref<EntityStore> targetRef`
- `World world`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getCommandBuffer()`
- **ctor** `getEntity()`
- **ctor** `getEntity(context, ref)`
- **ctor** `getStore()`
- **ctor** `getWorld()`
- **ctor** `removeEntity(targetRef, RemoveReason.REMOVE)`
- **ctor** `RemoveEntityInteraction()`
- **method** `void simulateFirstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `toProtocol()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

