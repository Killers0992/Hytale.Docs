# server/core/prefab/selection/buffer/impl/PrefabBufferBlockEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/prefab/selection/buffer/impl/PrefabBufferBlockEntry.java`

## Types

### class `PrefabBufferBlockEntry`

```java
public class PrefabBufferBlockEntry
```

#### Fields

- `int blockId`  
  _public_
- `String blockTypeKey`  
  _public_
- `float chance`  
  _public_
- `PrefabBufferBlockEntry[] EMPTY_ARRAY`  
  _final_
- `int filler`  
  _public_
- `int fluidId`  
  _public_
- `byte fluidLevel`  
  _public_
- `int rotation`  
  _public_
- `Holder<ChunkStore> state`  
  _public_
- `byte supportValue`  
  _public_
- `int y`  
  _final_

#### Methods / Constructors

- **method** `public PrefabBufferBlockEntry(int y)`
- **method** `public PrefabBufferBlockEntry(int y, int blockId, String blockTypeKey)`
- **method** `public PrefabBufferBlockEntry(int y, int blockId, String blockTypeKey, float chance)`
- **method** `public PrefabBufferBlockEntry(int y, int blockId, String blockTypeKey, float chance, Holder<ChunkStore> state, int fluidId, byte fluidLevel, byte supportValue, int rotation, int filler)`
- **ctor** `this(y, 0, "Empty")`
- **ctor** `this(y, blockId, blockTypeKey, 1.0F)`

