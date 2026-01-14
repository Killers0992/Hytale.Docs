# server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider.java`

## Types

### class `IndexedStorageChunkStorageProvider`

```java
public class IndexedStorageChunkStorageProvider implements IChunkStorageProvider /* */
```

#### Fields

- `int blobIndex`
- `IntList blobIndexes`
- `Long2ObjectConcurrentHashMap<IndexedStorageFile> cache`  
  _final_
- `LongOpenHashSet chunkIndexes`
- `IndexedStorageFile chunks`
- `IndexedStorageFile chunks`
- `IndexedStorageFile chunks`
- `int chunkX`
- `int chunkZ`
- `BuilderCodec<IndexedStorageChunkStorageProvider> CODEC`  
  _final_
- `Codec<CacheEntryMetricData> CODEC`  
  _final_
- `Codec<CacheEntryMetricData> CODEC`  
  _final_
- `IOException exception`
- `throw exception`
- `IOException exception`
- `throw exception`
- `String ID`  
  _final_
- `int index`
- `int index`
- `int index`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `IndexedStorageChunkStorageProvider.IndexedStorageCache indexedStorageCache`
- `Iterator<IndexedStorageFile> iterator`
- `IntListIterator iterator`
- `long key`  
  _private_
- `long key`  
  _private_
- `int localX`
- `int localX`
- `int localX`
- `int localX`
- `int localZ`
- `int localZ`
- `int localZ`
- `int localZ`
- `MetricsRegistry<IndexedStorageCache> METRICS_REGISTRY`  
  _final_
- `return null`
- `return null`
- `return null`
- `Path path`  
  _private_
- `Path regionFile`
- `Path regionFile`
- `IndexedStorageFile regionFile`
- `long regionIndex`
- `int regionX`
- `int regionX`
- `int regionX`
- `int regionX`
- `int regionX`
- `int regionZ`
- `int regionZ`
- `int regionZ`
- `int regionZ`
- `int regionZ`
- `String[] split`
- `Stream<Path> stream`
- `throw throwable`
- `IndexedStorageFile value`  
  _private_
- `IndexedStorageFile value`  
  _private_
- `World world`

#### Methods / Constructors

- **ctor** `addSuppressed(e)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(e)`
- **ctor** `build()`
- **ctor** `build()`
- **ctor** `build()`
- **method** `public CacheEntryMetricData()`
- **method** `public CacheEntryMetricData(@Nonnull Long2ObjectMap.Entry<IndexedStorageFile> entry)`
- **method** `public CacheEntryMetricData()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(FileNotFoundException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(FileAlreadyExistsException fileAlreadyExistsException)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Exception e)`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void flush()`  
  _public_
- **ctor** `flush()`
- **method** `void flush()`  
  _public_
- **ctor** `force(false)`
- **method** `long fromFileName(@Nonnull String fileName)`  
  _static_
- **method** `Long2ObjectConcurrentHashMap<IndexedStorageFile> getCache()`  
  _public_
- **method** `SystemGroup<ChunkStore> getGroup()`  
  _public_
- **ctor** `getIndexedStorageCacheResourceType()`
- **method** `LongSet getIndexes()`  
  _public_
- **ctor** `getIndexes()`
- **method** `LongSet getIndexes()`  
  _public_
- **ctor** `getIndexes()`
- **method** `LongSet getIndexes()`  
  _public_
- **method** `IChunkLoader getLoader(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `getLongKey()`
- **ctor** `getLongKey()`
- **ctor** `getOrCreate(regionX, regionZ)`
- **method** `IndexedStorageFile getOrCreate(int regionX, int regionZ)`  
  _public_
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **method** `IndexedStorageFile getOrTryOpen(int regionX, int regionZ)`  
  _public_
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **method** `IndexedStorageCache> getResourceType()`
- **method** `IChunkSaver getSaver(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `getValue()`
- **ctor** `getValue()`
- **ctor** `getWorld()`
- **ctor** `hasNext()`
- **ctor** `if(regionFile == null)`
- **method** `new IllegalArgumentException("Unexpected file name format!")`
- **method** `new IllegalArgumentException("Unexpected file name format!")`
- **method** `new IllegalArgumentException("Unexpected file extension!")`
- **ctor** `indexChunk(regionX, regionZ)`
- **ctor** `indexColumn(localX, localZ)`
- **ctor** `indexColumn(localX, localZ)`
- **ctor** `indexColumn(localX, localZ)`
- **method** `new IndexedStorageCache()`
- **method** `new IndexedStorageChunkLoader(store)`
- **method** `public IndexedStorageChunkLoader(@Nonnull Store<ChunkStore> store)`
- **method** `new IndexedStorageChunkSaver(store)`
- **method** `protected IndexedStorageChunkSaver(@Nonnull Store<ChunkStore> store)`
- **method** `new IOException("Failed to close one or more loaders!")`
- **method** `new IOException("Failed to close one or more loaders!")`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `keys()`
- **ctor** `list(this.path)`
- **method** `CompletableFuture<ByteBuffer> loadBuffer(int x, int z)`  
  _public_
- **method** `new Long2ObjectConcurrentHashMap(true, ChunkUtil.NOT_FOUND)`
- **method** `new LongOpenHashSet()`
- **ctor** `nextInt()`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `open(regionFile, new OpenOption[] { StandardOpenOption.READ, StandardOpenOption.WRITE })`
- **ctor** `open(regionFile, new OpenOption[] { StandardOpenOption.CREATE, StandardOpenOption.READ, StandardOpenOption.WRITE })`
- **ctor** `parseInt(split[0])`
- **ctor** `parseInt(split[1])`
- **ctor** `readBlob(index)`
- **ctor** `remove()`
- **ctor** `removeBlob(index)`
- **method** `CompletableFuture<Void> removeBuffer(int x, int z)`  
  _public_
- **ctor** `resolve("chunks")`
- **method** `CompletableFuture<Void> saveBuffer(int x, int z, @Nonnull ByteBuffer buffer)`  
  _public_
- **ctor** `sneakyThrow(e)`
- **ctor** `sneakyThrow(e)`
- **ctor** `split("\\.")`
- **ctor** `super(store)`
- **ctor** `super(store)`
- **method** `String toFileName(int regionX, int regionZ)`  
  _static_
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults()`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults()`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this)`
- **method** `String toString()`  
  _public_
- **ctor** `writeBlob(index, buffer)`
- **ctor** `xFromColumn(blobIndex)`
- **ctor** `xOfChunkIndex(regionIndex)`
- **ctor** `zFromColumn(blobIndex)`
- **ctor** `zOfChunkIndex(regionIndex)`

### class `IndexedStorageChunkLoader`

```java
static class IndexedStorageChunkLoader extends BufferChunkLoader /* */ implements MetricProvider /* */ implements MetricProvider /* */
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

### class `IndexedStorageChunkSaver`

```java
static class IndexedStorageChunkSaver extends BufferChunkSaver /* */ implements MetricProvider /* */ implements MetricProvider /* */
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

### class `IndexedStorageCache`

```java
static class IndexedStorageCache implements Closeable, MetricProvider, Resource<ChunkStore> /* */
```

#### Fields

- `int blobIndex`
- `IntList blobIndexes`
- `Long2ObjectConcurrentHashMap<IndexedStorageFile> cache`  
  _final_
- `LongOpenHashSet chunkIndexes`
- `int chunkX`
- `int chunkZ`
- `Codec<CacheEntryMetricData> CODEC`  
  _final_
- `IOException exception`
- `throw exception`
- `IOException exception`
- `throw exception`
- `Iterator<IndexedStorageFile> iterator`
- `IntListIterator iterator`
- `long key`  
  _private_
- `int localX`
- `int localZ`
- `MetricsRegistry<IndexedStorageCache> METRICS_REGISTRY`  
  _final_
- `return null`
- `return null`
- `Path path`  
  _private_
- `Path regionFile`
- `Path regionFile`
- `IndexedStorageFile regionFile`
- `long regionIndex`
- `int regionX`
- `int regionZ`
- `Stream<Path> stream`
- `throw throwable`
- `IndexedStorageFile value`  
  _private_

#### Methods / Constructors

- **ctor** `addSuppressed(e)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(e)`
- **ctor** `build()`
- **method** `public CacheEntryMetricData()`
- **ctor** `catch(Exception e)`
- **ctor** `catch(FileNotFoundException e)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(FileAlreadyExistsException fileAlreadyExistsException)`
- **ctor** `catch(IOException e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Exception e)`
- **method** `Resource<ChunkStore> clone()`  
  _public_
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `void flush()`  
  _public_
- **ctor** `force(false)`
- **method** `Long2ObjectConcurrentHashMap<IndexedStorageFile> getCache()`  
  _public_
- **ctor** `getIndexedStorageCacheResourceType()`
- **method** `LongSet getIndexes()`  
  _public_
- **ctor** `getLongKey()`
- **method** `IndexedStorageFile getOrCreate(int regionX, int regionZ)`  
  _public_
- **method** `IndexedStorageFile getOrTryOpen(int regionX, int regionZ)`  
  _public_
- **ctor** `getOrTryOpen(regionX, regionZ)`
- **method** `IndexedStorageCache> getResourceType()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `if(regionFile == null)`
- **method** `new IndexedStorageCache()`
- **method** `new IOException("Failed to close one or more loaders!")`
- **method** `new IOException("Failed to close one or more loaders!")`
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `keys()`
- **ctor** `list(this.path)`
- **method** `new Long2ObjectConcurrentHashMap(true, ChunkUtil.NOT_FOUND)`
- **method** `new LongOpenHashSet()`
- **ctor** `nextInt()`
- **ctor** `open(regionFile, new OpenOption[] { StandardOpenOption.READ, StandardOpenOption.WRITE })`
- **ctor** `open(regionFile, new OpenOption[] { StandardOpenOption.CREATE, StandardOpenOption.READ, StandardOpenOption.WRITE })`
- **ctor** `remove()`
- **ctor** `sneakyThrow(e)`
- **ctor** `sneakyThrow(e)`
- **method** `MetricResults toMetricResults()`  
  _public_
- **ctor** `toMetricResults(this)`
- **ctor** `xFromColumn(blobIndex)`
- **ctor** `xOfChunkIndex(regionIndex)`
- **ctor** `zFromColumn(blobIndex)`
- **ctor** `zOfChunkIndex(regionIndex)`

### class `CacheEntryMetricData`

```java
static class CacheEntryMetricData
```

#### Fields

- `Codec<CacheEntryMetricData> CODEC`  
  _final_
- `long key`  
  _private_
- `IndexedStorageFile value`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CacheEntryMetricData()`
- **ctor** `getLongKey()`
- **ctor** `getValue()`

### class `CacheEntryMetricData`

```java
static class CacheEntryMetricData
```

#### Fields

- `Codec<CacheEntryMetricData> CODEC`  
  _final_
- `long key`  
  _private_
- `IndexedStorageFile value`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CacheEntryMetricData(@Nonnull Long2ObjectMap.Entry<IndexedStorageFile> entry)`
- **method** `public CacheEntryMetricData()`
- **ctor** `getLongKey()`
- **ctor** `getValue()`

### class `IndexedStorageCacheSetupSystem`

```java
static class IndexedStorageCacheSetupSystem extends StoreSystem<ChunkStore>
```

#### Fields

- `World world`

#### Methods / Constructors

- **method** `SystemGroup<ChunkStore> getGroup()`  
  _public_
- **ctor** `getWorld()`
- **method** `void onSystemAddedToStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **method** `void onSystemRemovedFromStore(@Nonnull Store<ChunkStore> store)`  
  _public_
- **ctor** `resolve("chunks")`

