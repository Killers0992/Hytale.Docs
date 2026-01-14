# server/core/util/TargetUtil$TargetBuffer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/TargetUtil$TargetBuffer.java`

## Types

### class `TargetBuffer`

```java
class TargetBuffer
```

#### Fields

- `long chunkIndex`
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `int chunkX`
- `int chunkZ`
- `BlockChunk currentBlockChunk`  
  _private_
- `ChunkColumn currentChunkColumn`  
  _private_
- `Ref<ChunkStore> currentChunkRef`  
  _private_
- `int currentChunkX`  
  _private_
- `int currentChunkZ`  
  _private_
- `World world`  
  _final_
- `int x`  
  _private_
- `int y`  
  _private_
- `int z`  
  _private_

#### Methods / Constructors

- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getStore()`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `public TargetBuffer(@Nonnull World world)`
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_

