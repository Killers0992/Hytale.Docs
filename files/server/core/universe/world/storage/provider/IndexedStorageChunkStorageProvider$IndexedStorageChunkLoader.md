# server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageChunkLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageChunkLoader.java`

## Types

### class `IndexedStorageChunkLoader`

```java
public class IndexedStorageChunkLoader extends BufferChunkLoader /* */ implements MetricProvider /* */ implements MetricProvider /* */
```

#### Fields

- `IndexedStorageFile chunks`
- `int index`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `int localX`
- `int localZ`
- `return null`
- `int regionX`
- `int regionZ`

#### Methods / Constructors

- **method** `void close()`  
  _public_
- **ctor** `close()`
- **method** `LongSet getIndexes()`  
  _public_
- **ctor** `getIndexes()`
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **ctor** `indexColumn(localX, localZ)`
- **method** `public IndexedStorageChunkLoader(@Nonnull Store<ChunkStore> store)`
- **method** `CompletableFuture<ByteBuffer> loadBuffer(int x, int z)`  
  _public_
- **ctor** `readBlob(index)`
- **ctor** `super(store)`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults()`

