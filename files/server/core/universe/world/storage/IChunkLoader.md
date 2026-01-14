# server/core/universe/world/storage/IChunkLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/storage/IChunkLoader.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.storage`

## Imports

- `com.hypixel.hytale.component.Holder`
- `it.unimi.dsi.fastutil.longs.LongSet`
- `java.io.Closeable`
- `java.io.IOException`
- `java.util.concurrent.CompletableFuture`
- `javax.annotation.Nonnull`

## Types

### interface `IChunkLoader`

```java
public interface IChunkLoader extends Closeable
```

#### Fields

- `throws IOException`

#### Methods / Constructors

- **method** `LongSet getIndexes()`
- **method** `CompletableFuture<Holder<ChunkStore>> loadHolder(int paramInt1, int paramInt2)`

