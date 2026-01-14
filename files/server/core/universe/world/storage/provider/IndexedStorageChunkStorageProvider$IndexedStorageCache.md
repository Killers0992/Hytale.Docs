# server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageCache.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/IndexedStorageChunkStorageProvider$IndexedStorageCache.java`

## Types

### class `IndexedStorageCache`

```java
public class IndexedStorageCache implements Closeable, MetricProvider, Resource<ChunkStore> /* */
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
- **method** `public CacheEntryMetricData(@Nonnull Long2ObjectMap.Entry<IndexedStorageFile> entry)`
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
- **method** `public CacheEntryMetricData(@Nonnull Long2ObjectMap.Entry<IndexedStorageFile> entry)`
- **ctor** `getLongKey()`
- **ctor** `getValue()`

