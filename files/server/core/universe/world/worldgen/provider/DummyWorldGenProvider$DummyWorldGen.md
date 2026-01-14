# server/core/universe/world/worldgen/provider/DummyWorldGenProvider$DummyWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/provider/DummyWorldGenProvider$DummyWorldGen.java`

## Types

### class `DummyWorldGen`

```java
class DummyWorldGen implements IWorldGen /* */
```

#### Fields

- `GeneratedBlockChunk chunk`
- `return null`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int cx, int cz, LongPredicate stillNeeded)`  
  _public_
- **method** `new GeneratedBlockChunk(index, cx, cz)`
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **ctor** `setBlock(x, 0, z, 1, 0, 0)`

