# server/core/universe/world/storage/provider/MigrationChunkStorageProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/MigrationChunkStorageProvider.java`

## Types

### class `MigrationChunkStorageProvider`

```java
public class MigrationChunkStorageProvider implements IChunkStorageProvider /* */
```

#### Fields

- `BuilderCodec<MigrationChunkStorageProvider> CODEC`  
  _final_
- `IOException exception`
- `throw exception`
- `IChunkStorageProvider[] from`  
  _private_
- `CompletableFuture<Holder<ChunkStore>> future`
- `return future`
- `int i`
- `int i`
- `String ID`  
  _final_
- `LongOpenHashSet indexes`
- `IChunkLoader loader`
- `IChunkLoader[] loaders`
- `IChunkLoader[] loaders`  
  _final_
- `CompletableFuture<Holder<ChunkStore>> previous`
- `IChunkStorageProvider to`  
  _private_

#### Methods / Constructors

- **ctor** `addSuppressed(e)`
- **ctor** `build()`
- **ctor** `catch(Exception e)`
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `for(int i = 0; i < this.from.length; i++)`
- **ctor** `for(IChunkLoader loader : this.loaders)`
- **ctor** `for(int i = 1; i < this.loaders.length; i++)`
- **ctor** `for(IChunkLoader loader : this.loaders)`
- **method** `LongSet getIndexes()`  
  _public_
- **method** `IChunkLoader getLoader(@NonNullDecl Store<ChunkStore> store)`  
  _public_
- **ctor** `getLoader(store)`
- **method** `IChunkSaver getSaver(@NonNullDecl Store<ChunkStore> store)`  
  _public_
- **ctor** `getSaver(store)`
- **method** `new IOException("Failed to close one or more loaders!")`
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int x, int z)`  
  _public_
- **ctor** `loadHolder(x, z)`
- **method** `new LongOpenHashSet()`
- **method** `new MigrationChunkLoader(loaders)`
- **method** `public MigrationChunkLoader(@Nonnull IChunkLoader... loaders)`
- **method** `public MigrationChunkStorageProvider()`
- **method** `public MigrationChunkStorageProvider(@Nonnull IChunkStorageProvider[] from, @Nonnull IChunkStorageProvider to)`
- **method** `String toString()`  
  _public_

### class `MigrationChunkLoader`

```java
static class MigrationChunkLoader implements IChunkLoader /* */
```

#### Fields

- `IOException exception`
- `throw exception`
- `CompletableFuture<Holder<ChunkStore>> future`
- `return future`
- `int i`
- `LongOpenHashSet indexes`
- `IChunkLoader loader`
- `IChunkLoader[] loaders`  
  _final_
- `CompletableFuture<Holder<ChunkStore>> previous`

#### Methods / Constructors

- **ctor** `addSuppressed(e)`
- **ctor** `catch(Exception e)`
- **method** `void close()`  
  _public_
- **ctor** `close()`
- **ctor** `for(IChunkLoader loader : this.loaders)`
- **ctor** `for(int i = 1; i < this.loaders.length; i++)`
- **ctor** `for(IChunkLoader loader : this.loaders)`
- **method** `LongSet getIndexes()`  
  _public_
- **method** `new IOException("Failed to close one or more loaders!")`
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int x, int z)`  
  _public_
- **ctor** `loadHolder(x, z)`
- **method** `new LongOpenHashSet()`
- **method** `public MigrationChunkLoader(@Nonnull IChunkLoader... loaders)`

