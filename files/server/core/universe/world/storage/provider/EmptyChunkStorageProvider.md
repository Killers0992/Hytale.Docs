# server/core/universe/world/storage/provider/EmptyChunkStorageProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/EmptyChunkStorageProvider.java`

## Types

### class `EmptyChunkStorageProvider`

```java
public class EmptyChunkStorageProvider implements IChunkStorageProvider /* */
```

#### Fields

- `BuilderCodec<EmptyChunkStorageProvider> CODEC`  
  _final_
- `EmptyChunkLoader EMPTY_CHUNK_LOADER`  
  _final_
- `return EMPTY_CHUNK_LOADER`
- `EmptyChunkSaver EMPTY_CHUNK_SAVER`  
  _final_
- `return EMPTY_CHUNK_SAVER`
- `String ID`  
  _final_
- `EmptyChunkStorageProvider INSTANCE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void close()`  
  _public_
- **method** `void close()`  
  _public_
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `new EmptyChunkLoader()`
- **method** `new EmptyChunkSaver()`
- **method** `new EmptyChunkStorageProvider()`
- **method** `void flush()`  
  _public_
- **method** `LongSet getIndexes()`  
  _public_
- **method** `LongSet getIndexes()`  
  _public_
- **method** `IChunkLoader getLoader(@NonNullDecl Store<ChunkStore> store)`  
  _public_
- **method** `IChunkSaver getSaver(@NonNullDecl Store<ChunkStore> store)`  
  _public_
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int x, int z)`  
  _public_
- **method** `CompletableFuture<Void> removeHolder(int x, int z)`  
  _public_
- **method** `CompletableFuture<Void> saveHolder(int x, int z, @Nonnull Holder<ChunkStore> holder)`  
  _public_
- **method** `String toString()`  
  _public_

### class `EmptyChunkLoader`

```java
static class EmptyChunkLoader implements IChunkLoader /* */
```

#### Methods / Constructors

- **method** `void close()`  
  _public_
- **ctor** `completedFuture(null)`
- **method** `LongSet getIndexes()`  
  _public_
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int x, int z)`  
  _public_

### class `EmptyChunkSaver`

```java
static class EmptyChunkSaver implements IChunkSaver /* */
```

#### Methods / Constructors

- **method** `void close()`  
  _public_
- **ctor** `completedFuture(null)`
- **ctor** `completedFuture(null)`
- **method** `void flush()`  
  _public_
- **method** `LongSet getIndexes()`  
  _public_
- **method** `CompletableFuture<Void> removeHolder(int x, int z)`  
  _public_
- **method** `CompletableFuture<Void> saveHolder(int x, int z, @Nonnull Holder<ChunkStore> holder)`  
  _public_

