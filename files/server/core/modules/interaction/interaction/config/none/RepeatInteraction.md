# server/core/modules/interaction/interaction/config/none/RepeatInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/RepeatInteraction.java`

## Types

### class `RepeatInteraction`

```java
public class RepeatInteraction extends SimpleInteraction /* */
```

#### Fields

- `InteractionChain chain`
- `InteractionChain chain`
- `BuilderCodec<RepeatInteraction> CODEC`  
  _final_
- `return false`
- `MetaKey<InteractionChain> FORKED_CHAIN`  
  _final_
- `String forkInteractions`  
  _protected_
- `DynamicMetaStore<Interaction> instanceStore`
- `DynamicMetaStore<Interaction> instanceStore`
- `com.hypixel.hytale.protocol.RepeatInteraction p`
- `MetaKey<Integer> REMAINING_REPEATS`  
  _final_
- `int repeat`  
  _protected_
- `StringTag TAG_FAILED`  
  _final_
- `StringTag TAG_FORK`  
  _final_
- `StringTag TAG_NEXT`  
  _final_
- `return true`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getInstanceStore()`
- **ctor** `getInstanceStore()`
- **ctor** `getMetaObject(FORKED_CHAIN)`
- **ctor** `getMetaObject(FORKED_CHAIN)`
- **ctor** `getRootInteractionIdOrUnknown(this.forkInteractions)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `if(firstRun && this.repeat != -1)`
- **ctor** `if(chain != null)`
- **ctor** `if(chain != null)`
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `of("Fork")`
- **ctor** `of("Next")`
- **ctor** `of("Failed")`
- **ctor** `putMetaObject(FORKED_CHAIN, chain)`
- **ctor** `registerMetaObject(i -> null)`
- **ctor** `registerMetaObject(i -> null)`
- **ctor** `RepeatInteraction()`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `simulateTick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `simulateTick0(firstRun, time, type, context, cooldownHandler)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **ctor** `tick0(firstRun, time, type, context, cooldownHandler)`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

