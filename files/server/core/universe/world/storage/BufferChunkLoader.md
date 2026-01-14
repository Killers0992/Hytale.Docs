# server/core/universe/world/storage/BufferChunkLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/BufferChunkLoader.java`

## Types

### class `BufferChunkLoader`

```java
abstract class BufferChunkLoader implements IChunkLoader /* */
```

#### Fields

- `BsonDocument bsonDocument`
- `Holder<ChunkStore> holder`
- `return holder`
- `return null`
- `Store<ChunkStore> store`  
  _final_
- `WorldChunk worldChunkComponent`

#### Methods / Constructors

- **method** `public BufferChunkLoader(@Nonnull Store<ChunkStore> store)`
- **ctor** `deserialize(bsonDocument)`
- **method** `Store<ChunkStore> getStore()`  
  _public_
- **method** `CompletableFuture<ByteBuffer> loadBuffer(int paramInt1, int paramInt2)`  
  _abstract_
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int x, int z)`  
  _public_
- **ctor** `readFromBuffer(buffer)`
- **ctor** `requireNonNull(store)`

