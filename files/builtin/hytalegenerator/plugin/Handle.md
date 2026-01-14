# builtin/hytalegenerator/plugin/Handle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/plugin/Handle.java`

## Types

### class `Handle`

```java
public class Handle implements IWorldGen
```

#### Fields

- `ChunkRequest.Arguments arguments`
- `return null`
- `HytaleGenerator plugin`  
  _final_
- `ChunkRequest.GeneratorProfile profile`  
  _final_
- `ChunkRequest request`

#### Methods / Constructors

- **ctor** `Arguments(seed, index, x, z, stillNeeded)`
- **method** `new ChunkRequest(this.profile, arguments)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int x, int z, LongPredicate stillNeeded)`  
  _public_
- **method** `ISpawnProvider getDefaultSpawnProvider(int seed)`  
  _public_
- **ctor** `getDefaultSpawnProvider(seed)`
- **method** `ChunkRequest.GeneratorProfile getProfile()`  
  _public_
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **method** `public Handle(@Nonnull HytaleGenerator plugin, @Nonnull ChunkRequest.GeneratorProfile profile)`
- **ctor** `setSeed(seed)`
- **ctor** `submitChunkRequest(request)`

