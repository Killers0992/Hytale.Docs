# server/worldgen/chunk/BlockPriorityChunk.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/BlockPriorityChunk.java`

## Types

### class `BlockPriorityChunk`

```java
public class BlockPriorityChunk
```

#### Fields

- `byte[] blocks`  
  _final_
- `byte CAVE`  
  _final_
- `byte CAVE_COVER`  
  _final_
- `byte CAVE_PREFAB`  
  _final_
- `byte COVER`  
  _final_
- `byte EXCLUSIVE_MAX_PRIORITY`  
  _final_
- `byte FILLING`  
  _final_
- `byte FLAG_MASK`  
  _final_
- `byte FLAG_SUBMERGE`  
  _final_
- `byte LAYER`  
  _final_
- `byte MASK`  
  _final_
- `byte NO_CHANGE`  
  _final_
- `byte NONE`  
  _final_
- `byte PREFAB`  
  _final_
- `byte PREFAB_CAVE`  
  _final_
- `return this`
- `byte WATER`  
  _final_

#### Methods / Constructors

- **method** `byte get(int x, int y, int z)`  
  _public_
- **method** `byte getRaw(int x, int y, int z)`  
  _public_
- **method** `int index(int x, int y, int z)`  
  _static_
- **ctor** `indexBlockInColumn(x, y, z)`
- **method** `BlockPriorityChunk reset()`  
  _public_
- **method** `void set(int x, int y, int z, byte type)`  
  _public_

