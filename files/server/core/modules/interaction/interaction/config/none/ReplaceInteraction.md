# server/core/modules/interaction/interaction/config/none/ReplaceInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/ReplaceInteraction.java`

## Types

### class `ReplaceInteraction`

```java
public class ReplaceInteraction extends Interaction /* */
```

#### Fields

- `BuilderCodec<ReplaceInteraction> CODEC`  
  _final_
- `boolean defaultOk`  
  _protected_
- `String defaultValue`  
  _protected_
- `return false`
- `return false`
- `String interactionIds`
- `String next`
- `RootInteraction nextInteraction`
- `com.hypixel.hytale.protocol.ReplaceInteraction p`
- `StringTag TAG_DEFAULT`  
  _final_
- `StringTag TAG_VARS`  
  _final_
- `return true`
- `return true`
- `String variable`  
  _protected_
- `String> vars`
- `String> vars`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `doReplace(context, true)`
- **ctor** `doReplace(context, false)`
- **method** `void doReplace(@Nonnull InteractionContext context, boolean log)`  
  _private_
- **ctor** `execute(nextInteraction)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(this.variable)`
- **ctor** `get(this.variable)`
- **ctor** `getInteractionVars()`
- **ctor** `getInteractionVars()`
- **ctor** `getRootInteractionIdOrUnknown(this.defaultValue)`
- **ctor** `getRootInteractionOrUnknown(next)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(next == null)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `of("Default")`
- **ctor** `of("Vars")`
- **ctor** `ReplaceInteraction()`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

