# server/core/modules/interaction/interaction/config/none/ParallelInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/none/ParallelInteraction.java`

## Types

### class `ParallelInteraction`

```java
public class ParallelInteraction extends Interaction /* */
```

#### Fields

- `RootInteraction> assetMap`
- `RootInteraction> assetMap`
- `int[] chainingNext`
- `BuilderCodec<ParallelInteraction> CODEC`  
  _final_
- `return false`
- `return false`
- `int i`
- `int i`
- `int i`
- `int index`  
  _final_
- `String interaction`
- `String[] interactions`  
  _protected_
- `com.hypixel.hytale.protocol.ParallelInteraction p`
- `String root`
- `ParallelTag that`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `build()`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 1; i < this.interactions.length; i++)`
- **ctor** `for(int i = 0; i < this.interactions.length; i++)`
- **ctor** `for(int i = 0; i < this.interactions.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `int getIndex()`  
  _public_
- **ctor** `getRootInteractionIdOrUnknown(this.interactions[i])`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `ParallelTag of(int index)`  
  _static_
- **ctor** `ParallelInteraction()`
- **method** `private ParallelTag(int index)`
- **method** `new ParallelTag(index)`
- **ctor** `return(this.index == that.index)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @Nonnull InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

### class `ParallelTag`

```java
static class ParallelTag implements CollectorTag
```

#### Fields

- `return false`
- `int index`  
  _final_
- `ParallelTag that`
- `return true`

#### Methods / Constructors

- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `ParallelTag of(int index)`  
  _static_
- **method** `private ParallelTag(int index)`
- **method** `new ParallelTag(index)`
- **ctor** `return(this.index == that.index)`
- **method** `String toString()`  
  _public_

