# server/core/modules/interaction/interaction/config/SimpleInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/SimpleInteraction.java`

## Types

### class `SimpleInteraction`

```java
public class SimpleInteraction extends Interaction /* */
```

#### Fields

- `BuilderCodec<SimpleInteraction> CODEC`  
  _final_
- `Label endLabel`
- `String failed`  
  _protected_
- `int FAILED_LABEL_INDEX`  
  _final_
- `Interaction failedInteraction`
- `Label failedLabel`
- `return false`
- `String next`  
  _protected_
- `Interaction nextInteraction`
- `com.hypixel.hytale.protocol.SimpleInteraction p`
- `StringTag TAG_FAILED`  
  _final_
- `StringTag TAG_NEXT`  
  _final_
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `addOperation(this)`
- **ctor** `addOperation(this, new Label[] { failedLabel })`
- **ctor** `build()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getInteractionIdOrUnknown(this.next)`
- **ctor** `getInteractionIdOrUnknown(this.failed)`
- **ctor** `getInteractionOrUnknown(this.next)`
- **ctor** `getInteractionOrUnknown(this.failed)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(this.next == null && this.failed == null)`
- **ctor** `if(this.next != null)`
- **ctor** `if(this.failed != null)`
- **ctor** `jump(endLabel)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `of("Next")`
- **ctor** `of("Failed")`
- **ctor** `resolveLabel(failedLabel)`
- **ctor** `resolveLabel(endLabel)`
- **method** `protected SimpleInteraction()`
- **method** `public SimpleInteraction(String id)`
- **ctor** `SimpleInteraction()`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `super(id)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

