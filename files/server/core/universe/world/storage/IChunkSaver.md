# server/core/universe/world/storage/IChunkSaver.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/IChunkSaver.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.storage`

## Imports

- `com.hypixel.hytale.component.Holder`
- `it.unimi.dsi.fastutil.longs.LongSet`
- `java.io.Closeable`
- `java.io.IOException`
- `java.util.concurrent.CompletableFuture`
- `javax.annotation.Nonnull`

## Types

### interface `IChunkSaver`

```java
public interface IChunkSaver extends Closeable
```

#### Fields

- `throws IOException`
- `throws IOException`

#### Methods / Constructors

- **method** `void flush()`
- **method** `LongSet getIndexes()`
- **method** `CompletableFuture<Void> removeHolder(int paramInt1, int paramInt2)`
- **method** `CompletableFuture<Void> saveHolder(int paramInt1, int paramInt2, @Nonnull Holder<ChunkStore> paramHolder)`

