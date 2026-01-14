# server/core/universe/world/worldgen/provider/VoidWorldGenProvider$VoidWorldGen.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/provider/VoidWorldGenProvider$VoidWorldGen.java`

## Types

### class `VoidWorldGen`

```java
public class VoidWorldGen implements IWorldGen /* */
```

#### Fields

- `int environmentId`  
  _final_
- `GeneratedBlockChunk generatedBlockChunk`
- `int index`
- `String key`
- `return null`
- `int tintId`  
  _final_
- `int tintId`
- `int x`
- `int z`

#### Methods / Constructors

- **ctor** `colorToARGBInt(tint)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int cx, int cz, LongPredicate stillNeeded)`  
  _public_
- **method** `new GeneratedBlockChunk(index, cx, cz)`
- **ctor** `getIndex(key)`
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **ctor** `setEnvironmentColumn(x, z, this.environmentId)`
- **ctor** `setTint(x, z, this.tintId)`
- **method** `public VoidWorldGen()`
- **method** `public VoidWorldGen(@Nullable Color tint, @Nullable String environment)`
- **method** `public VoidWorldGen(int tintId, int environmentId)`
- **method** `new WorldGenLoadException("Unknown key! " + key)`

