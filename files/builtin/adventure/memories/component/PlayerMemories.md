# builtin/adventure/memories/component/PlayerMemories.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/memories/component/PlayerMemories.java`

## Types

### class `PlayerMemories`

```java
public class PlayerMemories implements Component<EntityStore> /* */
```

#### Fields

- `BuilderCodec<PlayerMemories> CODEC`  
  _final_
- `return false`
- `Set<Memory> memories`  
  _final_
- `int memoriesCapacity`  
  _private_
- `PlayerMemories playerMemories`
- `return playerMemories`
- `boolean result`
- `return result`

#### Methods / Constructors

- **ctor** `add(memory)`
- **ctor** `addAll(playerMemories.memories, memories)`
- **ctor** `addAll(this.memories)`
- **ctor** `addAll(this.memories)`
- **ctor** `build()`
- **ctor** `clear()`
- **method** `Component<EntityStore> clone()`  
  _public_
- **method** `PlayerMemories> getComponentType()`
- **method** `int getMemoriesCapacity()`  
  _public_
- **ctor** `getPlayerMemoriesComponentType()`
- **method** `Set<Memory> getRecordedMemories()`  
  _public_
- **method** `boolean hasMemories()`  
  _public_
- **ctor** `isEmpty()`
- **method** `new PlayerMemories()`
- **method** `boolean recordMemory(Memory memory)`  
  _public_
- **method** `void setMemoriesCapacity(int memoriesCapacity)`  
  _public_
- **method** `boolean takeMemories(@Nonnull Set<Memory> outMemories)`  
  _public_
- **ctor** `unmodifiableSet(this.memories)`

