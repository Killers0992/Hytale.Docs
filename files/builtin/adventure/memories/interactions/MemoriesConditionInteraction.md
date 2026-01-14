# builtin/adventure/memories/interactions/MemoriesConditionInteraction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/interactions/MemoriesConditionInteraction.java`

## Types

### class `MemoriesConditionInteraction`

```java
public class MemoriesConditionInteraction extends Interaction /* */
```

#### Fields

- `BuilderCodec<MemoriesConditionInteraction> CODEC`  
  _final_
- `CommandBuffer<EntityStore> commandBuffer`
- `Int2ObjectMap.Entry<String> e`
- `Label end`
- `Int2ObjectMap.Entry<String> entry`
- `String failed`  
  _private_
- `int failedIndex`
- `return false`
- `return false`
- `int i`
- `int i`
- `Interaction interaction`
- `Interaction interaction`
- `int key`
- `int labelIndex`
- `int labelIndex`
- `Label[] labels`
- `Int2IntOpenHashMap levelToLabel`  
  _final_
- `int memoriesLevel`
- `int memoriesLevel`
- `int memoryLevel`  
  _final_
- `Int2ObjectMap<String> next`  
  _private_
- `ObjectIterator<Int2ObjectMap.Entry<String>> objectIterator`
- `ObjectIterator<Int2ObjectMap.Entry<String>> objectIterator`
- `com.hypixel.hytale.protocol.MemoriesConditionInteraction p`
- `int[] sortedKeys`  
  _transient_
- `StringTag TAG_FAILED`  
  _final_
- `return true`
- `World world`

#### Methods / Constructors

- **ctor** `afterDecode(o -> { o.levelToLabel.defaultReturnValue(-1)`
- **ctor** `build()`
- **ctor** `clear()`
- **method** `void compile(@Nonnull OperationsBuilder builder)`  
  _public_
- **ctor** `compile(builder)`
- **ctor** `compile(builder)`
- **method** `void configurePacket(Interaction packet)`  
  _protected_
- **ctor** `configurePacket(packet)`
- **ctor** `createUnresolvedLabel()`
- **ctor** `createUnresolvedLabel()`
- **ctor** `emptyMap()`
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(i = 0; i < labels.length; i++)`
- **ctor** `for(i = 0; i < this.sortedKeys.length; i++)`
- **method** `Interaction generatePacket()`  
  _protected_
- **ctor** `get(memoriesLevel)`
- **ctor** `get(memoriesLevel)`
- **ctor** `getCommandBuffer()`
- **ctor** `getInteractionIdOrUnknown(this.failed)`
- **ctor** `getInteractionOrUnknown(this.failed)`
- **method** `WaitForDataFrom getWaitForDataFrom()`  
  _public_
- **ctor** `getWorld()`
- **method** `int hashCode()`  
  _final_
- **ctor** `hasNext()`
- **ctor** `hasNext()`
- **ctor** `if(labelIndex == -1)`
- **ctor** `if(labelIndex == -1)`
- **ctor** `if(this.failed != null)`
- **ctor** `if(this.next != null)`
- **ctor** `if(this.failed != null)`
- **method** `new Int2IntOpenHashMap()`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `jump(end)`
- **ctor** `jump(end)`
- **ctor** `MemoriesConditionInteraction()`
- **method** `private MemoriesTag(int memoryLevel)`
- **method** `int memoryLevel()`  
  _public_
- **method** `boolean needsRemoteSync()`  
  _public_
- **ctor** `next()`
- **ctor** `next()`
- **ctor** `of("Failed")`
- **ctor** `put(o.sortedKeys[i], i)`
- **ctor** `resolveLabel(labels[i])`
- **ctor** `resolveLabel(labels[failedIndex])`
- **ctor** `resolveLabel(end)`
- **method** `void simulateTick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `sort(o.sortedKeys)`
- **method** `void tick0(boolean firstRun, float time, @NonNullDecl InteractionType type, @NonNullDecl InteractionContext context, @NonNullDecl CooldownHandler cooldownHandler)`  
  _protected_
- **ctor** `toIntArray()`
- **method** `String toString()`  
  _final_
- **method** `boolean walk(@Nonnull Collector collector, @Nonnull InteractionContext context)`  
  _public_

### class `MemoriesTag`

```java
final class MemoriesTag extends Record implements CollectorTag
```

#### Fields

- `int memoryLevel`  
  _final_

#### Methods / Constructors

- **method** `boolean equals(Object o)`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `private MemoriesTag(int memoryLevel)`
- **method** `int memoryLevel()`  
  _public_
- **method** `String toString()`  
  _final_

