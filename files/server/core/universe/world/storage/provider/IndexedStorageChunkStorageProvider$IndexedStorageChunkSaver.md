# server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageChunkSaver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageChunkSaver.java`

## Types

### class `IndexedStorageChunkSaver`

```java
public class IndexedStorageChunkSaver extends BufferChunkSaver /* */ implements MetricProvider /* */ implements MetricProvider /* */
```

#### Fields

- `IndexedStorageFile chunks`
- `IndexedStorageFile chunks`
- `int index`
- `int index`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `int localX`
- `int localX`
- `int localZ`
- `int localZ`
- `int regionX`
- `int regionX`
- `int regionZ`
- `int regionZ`

#### Methods / Constructors

- **method** `void close()`  
  _public_
- **ctor** `close()`
- **method** `void flush()`  
  _public_
- **ctor** `flush()`
- **method** `LongSet getIndexes()`  
  _public_
- **ctor** `getIndexes()`
- **ctor** `getOrCreate(regionX, regionZ)`
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **ctor** `indexColumn(localX, localZ)`
- **ctor** `indexColumn(localX, localZ)`
- **method** `protected IndexedStorageChunkSaver(@Nonnull Store<ChunkStore> store)`
- **ctor** `removeBlob(index)`
- **method** `CompletableFuture<Void> removeBuffer(int x, int z)`  
  _public_
- **method** `CompletableFuture<Void> saveBuffer(int x, int z, @Nonnull ByteBuffer buffer)`  
  _public_
- **ctor** `super(store)`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults()`
- **ctor** `writeBlob(index, buffer)`

