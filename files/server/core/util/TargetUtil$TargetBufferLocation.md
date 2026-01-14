# server/core/util/TargetUtil$TargetBufferLocation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/TargetUtil$TargetBufferLocation.java`

## Types

### class `TargetBufferLocation`

```java
class TargetBufferLocation
```

#### Fields

- `long chunkIndex`
- `ComponentAccessor<ChunkStore> chunkStoreAccessor`  
  _final_
- `int chunkX`
- `int chunkZ`
- `BlockChunk currentBlockChunk`  
  _public_
- `Ref<ChunkStore> currentChunkRef`  
  _public_
- `int currentChunkX`  
  _private_
- `int currentChunkZ`  
  _private_
- `World world`  
  _final_
- `double x`  
  _private_
- `double y`  
  _private_
- `double z`  
  _private_

#### Methods / Constructors

- **ctor** `chunkCoordinate(blockX)`
- **ctor** `chunkCoordinate(blockZ)`
- **ctor** `getChunkReference(chunkIndex)`
- **ctor** `getStore()`
- **ctor** `if(this.currentChunkRef != null && chunkX == this.currentChunkX && chunkZ == this.currentChunkZ)`
- **ctor** `indexChunk(chunkX, chunkZ)`
- **method** `public TargetBufferLocation(@Nonnull World world)`
- **method** `void updateChunk(int blockX, int blockZ)`  
  _public_

