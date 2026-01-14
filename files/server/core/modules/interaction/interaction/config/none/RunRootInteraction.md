# server/core/modules/interaction/interaction/config/none/RunRootInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/RunRootInteraction.java`

## Types

### class `RunRootInteraction`

```java
public class RunRootInteraction extends SimpleInstantInteraction /* */
```

#### Fields

- `BuilderCodec<RunRootInteraction> CODEC`  
  _final_
- `com.hypixel.hytale.protocol.RunRootInteraction p`
- `String rootInteraction`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `void firstRun(@Nonnull InteractionType type, @Nonnull InteractionContext context, @Nonnull CooldownHandler cooldownHandler)`  
  _protected_
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getRootInteractionIdOrUnknown(this.rootInteraction)`
- **ctor** `RunRootInteraction()`

