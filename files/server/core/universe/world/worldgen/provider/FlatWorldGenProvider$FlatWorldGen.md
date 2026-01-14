# server/core/universe/world/worldgen/provider/FlatWorldGenProvider$FlatWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/provider/FlatWorldGenProvider$FlatWorldGen.java`

## Types

### class `FlatWorldGen`

```java
class FlatWorldGen implements IWorldGen /* */
```

#### Fields

- `GeneratedBlockChunk generatedBlockChunk`
- `int i`
- `FlatWorldGenProvider.Layer[] layers`  
  _final_
- `return null`
- `int tintId`  
  _final_
- `int x`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `public FlatWorldGen(FlatWorldGenProvider.Layer[] layers, int tintId)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(FlatWorldGenProvider.Layer layer : this.layers)`
- **ctor** `for(int i = 0; i < 32; i++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int y = layer.from; y < layer.to; y++)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int cx, int cz, LongPredicate stillNeeded)`  
  _public_
- **method** `new GeneratedBlockChunk(index, cx, cz)`
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **ctor** `setBlock(i, y, z, layer.blockId, 0, 0)`
- **ctor** `setEnvironment(i, y, z, layer.environmentId)`
- **ctor** `setTint(x, z, this.tintId)`
- **ctor** `setTint(i, z, this.tintId)`

