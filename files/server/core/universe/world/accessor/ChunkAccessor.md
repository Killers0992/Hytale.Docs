# server/core/universe/world/accessor/ChunkAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/accessor/ChunkAccessor.java`

## Types

### interface `ChunkAccessor`

```java
public interface ChunkAccessor extends BlockAccessor> /* */ extends IChunkAccessorSync<WorldChunk> /* */
```

#### Fields

- `WorldChunk chunk`
- `int ix`
- `int iy`
- `int iz`
- `boolean success`
- `return success`
- `WorldChunk worldChunk`
- `int wx`
- `int wy`
- `int wz`

#### Methods / Constructors

- **ctor** `for(int ix = -1; ix < 2; ix++)`
- **ctor** `for(int iz = -1; iz < 2; iz++)`
- **ctor** `for(int iy = -1; iy < 2; iy++)`
- **method** `int getFluidId(int x, int y, int z)`  
  _default_
- **ctor** `if(worldChunk == null)`
- **method** `boolean performBlockUpdate(int x, int y, int z)`  
  _default_
- **method** `return performBlockUpdate(x, y, z, true)`
- **method** `boolean performBlockUpdate(int x, int y, int z, boolean allowPartialLoad)`  
  _default_
- **ctor** `setTicking(wx, wy, wz, true)`

