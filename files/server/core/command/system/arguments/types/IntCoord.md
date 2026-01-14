# server/core/command/system/arguments/types/IntCoord.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/command/system/arguments/types/IntCoord.java`

## Types

### class `IntCoord`

```java
public class IntCoord
```

#### Fields

- `boolean chunk`  
  _final_
- `boolean chunk`
- `long chunkIndex`
- `Ref<ChunkStore> chunkRef`
- `boolean height`  
  _final_
- `boolean height`
- `int index`
- `boolean relative`  
  _final_
- `boolean relative`
- `String rest`
- `int val`
- `int value`  
  _final_
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **ctor** `getChunkReference(chunkIndex)`
- **method** `int getValue()`  
  _public_
- **ctor** `if(this.height)`
- **ctor** `indexChunkFromBlock(x, z)`
- **method** `public IntCoord(int value, boolean height, boolean relative, boolean chunk)`
- **method** `new IntCoord(0, true, relative, chunk)`
- **method** `new IntCoord(0, height, true, chunk)`
- **method** `new IntCoord(0, height, relative, true)`
- **method** `boolean isChunk()`  
  _public_
- **method** `boolean isHeight()`  
  _public_
- **method** `boolean isNotBase()`  
  _public_
- **method** `boolean isRelative()`  
  _public_
- **method** `IntCoord parse(@Nonnull String str)`  
  _static_
- **method** `return resolve(base)`
- **method** `return resolve(base)`
- **method** `return resolve(base)`
- **method** `int resolve(int base)`  
  _protected_
- **method** `int resolveXZ(int base)`  
  _public_
- **method** `int resolveYAtWorldCoords(int base, @Nonnull ChunkStore chunkStore, int x, int z)`  
  _public_
- **ctor** `return(!this.height && !this.relative && !this.chunk)`
- **ctor** `substring(index)`
- **ctor** `while(true)`

