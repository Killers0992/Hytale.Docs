# server/core/universe/world/worldgen/provider/DummyWorldGenProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/provider/DummyWorldGenProvider.java`

## Types

### class `DummyWorldGenProvider`

```java
public class DummyWorldGenProvider implements IWorldGenProvider /* */
```

#### Fields

- `GeneratedBlockChunk chunk`
- `BuilderCodec<DummyWorldGenProvider> CODEC`  
  _final_
- `String ID`  
  _final_
- `return null`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new DummyWorldGen()`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int cx, int cz, LongPredicate stillNeeded)`  
  _public_
- **method** `new GeneratedBlockChunk(index, cx, cz)`
- **method** `IWorldGen getGenerator()`  
  _public_
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **ctor** `setBlock(x, 0, z, 1, 0, 0)`
- **method** `String toString()`  
  _public_

### class `DummyWorldGen`

```java
static class DummyWorldGen implements IWorldGen /* */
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

