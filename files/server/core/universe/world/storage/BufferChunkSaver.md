# server/core/universe/world/storage/BufferChunkSaver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/BufferChunkSaver.java`

## Types

### class `BufferChunkSaver`

```java
abstract class BufferChunkSaver implements IChunkSaver /* */
```

#### Fields

- `ByteBuffer buffer`
- `BsonDocument document`
- `Store<ChunkStore> store`  
  _final_

#### Methods / Constructors

- **method** `protected BufferChunkSaver(@Nonnull Store<ChunkStore> store)`
- **method** `Store<ChunkStore> getStore()`  
  _public_
- **method** `CompletableFuture<Void> removeBuffer(int paramInt1, int paramInt2)`  
  _abstract_
- **method** `return removeBuffer(x, z)`
- **method** `CompletableFuture<Void> removeHolder(int x, int z)`  
  _public_
- **ctor** `requireNonNull(store)`
- **method** `CompletableFuture<Void> saveBuffer(int paramInt1, int paramInt2, @Nonnull ByteBuffer paramByteBuffer)`  
  _abstract_
- **method** `return saveBuffer(x, z, buffer)`
- **method** `CompletableFuture<Void> saveHolder(int x, int z, @Nonnull Holder<ChunkStore> holder)`  
  _public_
- **ctor** `serialize(holder)`

