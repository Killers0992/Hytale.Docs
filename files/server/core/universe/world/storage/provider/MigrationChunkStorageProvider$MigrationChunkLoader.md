# server/core/universe/world/storage/provider/MigrationChunkStorageProvider$MigrationChunkLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/provider/MigrationChunkStorageProvider$MigrationChunkLoader.java`

## Types

### class `MigrationChunkLoader`

```java
public class MigrationChunkLoader implements IChunkLoader /* */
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

