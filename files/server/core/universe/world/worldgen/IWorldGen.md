# server/core/universe/world/worldgen/IWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/IWorldGen.java`

## Types

### interface `IWorldGen`

```java
public interface IWorldGen
```

#### Methods / Constructors

- **method** `CompletableFuture<GeneratedChunk> generate(int paramInt1, long paramLong, int paramInt2, int paramInt3, LongPredicate paramLongPredicate)`
- **method** `ISpawnProvider getDefaultSpawnProvider(int seed)`  
  _default_
- **method** `Transform[] getSpawnPoints(int paramInt)`
- **method** `WorldGenTimingsCollector getTimings()`
- **method** `void shutdown()`  
  _default_

