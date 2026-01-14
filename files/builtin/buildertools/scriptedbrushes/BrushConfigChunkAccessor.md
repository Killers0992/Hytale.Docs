# builtin/buildertools/scriptedbrushes/BrushConfigChunkAccessor.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/scriptedbrushes/BrushConfigChunkAccessor.java`

## Types

### class `BrushConfigChunkAccessor`

```java
public class BrushConfigChunkAccessor extends LocalCachedChunkAccessor /* */
```

#### Fields

- `int chunkRadius`
- `BrushConfigEditStore editOperation`  
  _final_

#### Methods / Constructors

- **method** `BrushConfigChunkAccessor atChunkCoords(BrushConfigEditStore editOperation, ChunkAccessor<WorldChunk> delegate, int centerX, int centerZ, int chunkRadius)`  
  _static_
- **method** `BrushConfigChunkAccessor atWorldCoords(BrushConfigEditStore editOperation, ChunkAccessor<WorldChunk> delegate, int centerX, int centerZ, int blockRadius)`  
  _static_
- **method** `new BrushConfigChunkAccessor(editOperation, delegate, centerX, centerZ, chunkRadius)`
- **method** `protected BrushConfigChunkAccessor(BrushConfigEditStore editOperation, ChunkAccessor<WorldChunk> delegate, int centerX, int centerZ, int radius)`
- **method** `int getBlock(@Nonnull Vector3i pos)`  
  _public_
- **method** `int getBlock(int x, int y, int z)`  
  _public_
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockAtWorldPos(pos.x, pos.y, pos.z)`
- **ctor** `getBlockAtWorldPos(x, y, z)`
- **ctor** `getBlockAtWorldPos(x, y, z)`
- **method** `return getBlockIgnoringHistory(pos)`
- **method** `return getBlockIgnoringHistory(x, y, z)`
- **method** `int getBlockIgnoringHistory(@Nonnull Vector3i pos)`  
  _public_
- **method** `return getBlockIgnoringHistory(pos.x, pos.y, pos.z)`
- **method** `int getBlockIgnoringHistory(int x, int y, int z)`  
  _public_
- **ctor** `getFluid(x, y, z)`
- **method** `int getFluidId(int x, int y, int z)`  
  _public_
- **ctor** `super(delegate, centerX, centerZ, radius)`

