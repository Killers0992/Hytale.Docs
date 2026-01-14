# server/core/modules/interaction/blocktrack/BlockCounter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/interaction/blocktrack/BlockCounter.java`

## Types

### class `BlockCounter`

```java
public class BlockCounter implements Resource<ChunkStore>
```

#### Fields

- `Object2IntMap<String> blockPlacementCounts`  
  _private_
- `BuilderCodec<BlockCounter> CODEC`  
  _final_

#### Methods / Constructors

- **method** `public BlockCounter()`
- **method** `public BlockCounter(Object2IntMap<String> blockPlacementCounts)`
- **ctor** `build()`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **ctor** `defaultReturnValue(0)`
- **ctor** `getBlockCounterResourceType()`
- **method** `int getBlockPlacementCount(String blockName)`  
  _public_
- **ctor** `getInt(blockName)`
- **method** `BlockCounter> getResourceType()`
- **ctor** `mergeInt(blockName, 1, Integer::sum)`
- **method** `new Object2IntOpenHashMap()`
- **ctor** `this()`
- **method** `void trackBlock(String blockName)`  
  _public_
- **method** `void untrackBlock(String blockName)`  
  _public_

