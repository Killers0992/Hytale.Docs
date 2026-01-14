# builtin/hytalegenerator/newsystem/NViewport.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/NViewport.java`

## Types

### class `NViewport`

```java
public class NViewport
```

#### Fields

- `LongSet affectedChunkIndices`  
  _final_
- `CompletableFuture[] arrayOfCompletableFuture`
- `long chunkIndex`
- `long chunkIndex`
- `ChunkStore chunkStore`
- `CompletableFuture<?> future`
- `int i`
- `LongIterator<Long> longIterator`
- `int maxCX`
- `int maxCZ`
- `int minCX`
- `int minCZ`
- `return null`
- `return r`
- `CommandSender sender`  
  _final_
- `World world`  
  _final_
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `add(chunkIndex)`
- **ctor** `chunkCoordinate(viewportBounds_voxelGrid.min.x)`
- **ctor** `chunkCoordinate(viewportBounds_voxelGrid.min.z)`
- **ctor** `chunkCoordinate(viewportBounds_voxelGrid.max.x)`
- **ctor** `chunkCoordinate(viewportBounds_voxelGrid.max.z)`
- **ctor** `for(int x = minCX; x <= maxCX; x++)`
- **ctor** `for(int z = minCZ; z <= maxCZ; z++)`
- **ctor** `for(LongIterator<Long> longIterator = this.affectedChunkIndices.iterator()`
- **ctor** `getChunkReferenceAsync(chunkIndex, 9)`
- **ctor** `getChunkStore()`
- **ctor** `hasNext()`
- **ctor** `if(e == null)`
- **ctor** `indexChunk(x, z)`
- **ctor** `info("Refreshing viewport...")`
- **ctor** `logException("viewport refresh", e)`
- **method** `new LongArraySet()`
- **ctor** `longValue()`
- **method** `public NViewport(@Nonnull Bounds3i viewportBounds_voxelGrid, @Nonnull World world, @Nonnull CommandSender sender)`
- **method** `void refresh()`  
  _public_

