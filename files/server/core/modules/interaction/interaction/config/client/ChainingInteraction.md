# server/core/modules/interaction/interaction/config/client/ChainingInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/interaction/config/client/ChainingInteraction.java`

## Types

### class `ChainingInteraction`

```java
public class ChainingInteraction extends Interaction /* */
```

#### Fields

- `Data c`
- `return c`
- `String chainId`  
  _protected_
- `float chainingAllowance`  
  _protected_
- `int[] chainingNext`
- `InteractionSyncData clientState`
- `BuilderCodec<ChainingInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Data dataComponent`
- `long diff`
- `Label end`
- `return false`
- `return false`
- `String flag`
- `Object2IntMap<String> flagIndex`  
  _protected_
- `String> flags`
- `int i`
- `int i`
- `int i`
- `int i`
- `String id`
- `int index`  
  _final_
- `Interaction interaction`
- `Interaction interaction`
- `int j`
- `Label[] labels`
- `long lastAttack`  
  _private_
- `int lastSequenceIndex`
- `int len`
- `Object2IntMap<String> map`
- `Object2IntMap<String> map`  
  _final_
- `Object2IntMap<String> namedMap`  
  _final_
- `String[] next`  
  _protected_
- `com.hypixel.hytale.protocol.ChainingInteraction p`
- `Ref<EntityStore> ref`
- `String[] sortedFlagKeys`  
  _private_
- `String[] sortedFlagKeys`
- `InteractionSyncData state`
- `InteractionSyncData state`
- `ChainingTag that`
- `return true`
- `return true`
- `return true`

#### Methods / Constructors

- **ctor** `afterDecode(o -> { if (o.flags != null)`
- **ctor** `build()`
- **ctor** `ChainingInteraction()`
- **method** `private ChainingTag(int index)`
- **method** `new ChainingTag(index)`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **method** `new Data()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `for(int i = 0; i < labels.length; i++)`
- **ctor** `for(j = 0; j < this.next.length; j++)`
- **ctor** `for(j = 0; j < this.sortedFlagKeys.length; j++)`
- **ctor** `for(int i = 0; i < this.next.length; i++)`
- **ctor** `for(int i = 0; i < this.next.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `getChainingDataComponent()`
- **ctor** `getClientState()`
- **ctor** `getCommandBuffer()`
- **method** `Data> getComponentType()`
- **ctor** `getEntity()`
- **method** `int getIndex()`  
  _public_
- **ctor** `getInt(id)`
- **ctor** `getInteractionIdOrUnknown(this.next[i])`
- **ctor** `getInteractionOrUnknown(this.next[j])`
- **method** `Object2IntMap<String> getNamedMap()`  
  _public_
- **ctor** `getState()`
- **ctor** `getState()`
- **method** `float getTimeSinceLastAttackInSeconds()`  
  _public_
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(clientState.flagIndex != -1)`
- **ctor** `if(clientState.chainingIndex == -1)`
- **ctor** `if(!firstRun)`
- **ctor** `if(this.flags != null)`
- **ctor** `if(this.flags != null)`
- **ctor** `jump(end)`
- **ctor** `jump(end)`
- **ctor** `nanoTime()`
- **method** `boolean needsRemoteSync()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`
- **method** `ChainingTag of(int index)`  
  _static_
- **ctor** `put(sortedFlagKeys[i], i)`
- **ctor** `put(id, lastSequenceIndex)`
- **ctor** `resolveLabel(labels[j])`
- **ctor** `resolveLabel(labels[this.next.length + j])`
- **ctor** `resolveLabel(end)`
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

### class `Data`

```java
static class Data implements Component<EntityStore> /* */
```

#### Fields

- `Data c`
- `return c`
- `long diff`
- `long lastAttack`  
  _private_
- `Object2IntMap<String> map`  
  _final_
- `Object2IntMap<String> namedMap`  
  _final_

#### Methods / Constructors

- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `new Data()`
- **ctor** `getChainingDataComponent()`
- **method** `Data> getComponentType()`
- **method** `Object2IntMap<String> getNamedMap()`  
  _public_
- **method** `float getTimeSinceLastAttackInSeconds()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `new Object2IntOpenHashMap()`

### class `ChainingTag`

```java
static class ChainingTag implements CollectorTag
```

#### Fields

- `return false`
- `int index`  
  _final_
- `ChainingTag that`
- `return true`

#### Methods / Constructors

- **method** `private ChainingTag(int index)`
- **method** `new ChainingTag(index)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `ChainingTag of(int index)`  
  _static_
- **ctor** `return(this.index == that.index)`
- **method** `String toString()`  
  _public_

