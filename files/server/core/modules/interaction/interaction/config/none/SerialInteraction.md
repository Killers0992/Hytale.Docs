# server/core/modules/interaction/interaction/config/none/SerialInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/SerialInteraction.java`

## Types

### class `SerialInteraction`

```java
public class SerialInteraction extends Interaction /* */
```

#### Fields

- `BuilderCodec<SerialInteraction> CODEC`  
  _final_
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `int index`  
  _final_
- `String[] interactions`  
  _protected_
- `com.hypixel.hytale.protocol.SerialInteraction p`
- `int[] serialInteractions`
- `SerialTag that`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < this.interactions.length; i++)`
- **ctor** `for(String interaction : this.interactions)`
- **ctor** `for(int i = 0; i < this.interactions.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **method** `int getIndex()`  
  _public_
- **ctor** `getInteractionIdOrUnknown(this.interactions[i])`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `new IllegalStateException("Should not be reached")`
- **method** `new IllegalStateException("Should not be reached")`
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `SerialTag of(int index)`  
  _static_
- **ctor** `return(this.index == that.index)`
- **ctor** `SerialInteraction()`
- **method** `private SerialTag(int index)`
- **method** `new SerialTag(index)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `String toString()`  
  _public_
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

### class `SerialTag`

```java
static class SerialTag implements CollectorTag
```

#### Fields

- `return false`
- `int index`  
  _final_
- `SerialTag that`
- `return true`

#### Methods / Constructors

- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `SerialTag of(int index)`  
  _static_
- **ctor** `return(this.index == that.index)`
- **method** `private SerialTag(int index)`
- **method** `new SerialTag(index)`
- **method** `String toString()`  
  _public_

