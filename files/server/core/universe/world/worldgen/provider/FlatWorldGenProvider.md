# server/core/universe/world/worldgen/provider/FlatWorldGenProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldgen/provider/FlatWorldGenProvider.java`

## Types

### class `FlatWorldGenProvider`

```java
public class FlatWorldGenProvider implements IWorldGenProvider /* */
```

#### Fields

- `int blockId`  
  _public_
- `String blockType`  
  _public_
- `BuilderCodec<FlatWorldGenProvider> CODEC`  
  _final_
- `BuilderCodec<Layer> CODEC`  
  _final_
- `Color DEFAULT_TINT`  
  _final_
- `String environment`  
  _public_
- `int environmentId`  
  _public_
- `int from`  
  _public_
- `GeneratedBlockChunk generatedBlockChunk`
- `int i`
- `String ID`  
  _final_
- `int index`
- `int index`
- `Layer[] layers`  
  _private_
- `FlatWorldGenProvider.Layer[] layers`  
  _final_
- `return null`
- `Color tint`  
  _private_
- `int tintId`
- `int tintId`  
  _final_
- `int to`  
  _public_
- `int x`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `colorToARGBInt(this.tint)`
- **method** `new FlatWorldGen(this.layers, tintId)`
- **method** `public FlatWorldGen(FlatWorldGenProvider.Layer[] layers, int tintId)`
- **method** `public FlatWorldGenProvider()`
- **method** `public FlatWorldGenProvider(Color tint, Layer[] layers)`
- **ctor** `for(Layer layer : this.layers)`
- **ctor** `for(int x = 0; x < 32; x++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(FlatWorldGenProvider.Layer layer : this.layers)`
- **ctor** `for(int i = 0; i < 32; i++)`
- **ctor** `for(int z = 0; z < 32; z++)`
- **ctor** `for(int y = layer.from; y < layer.to; y++)`
- **method** `CompletableFuture<GeneratedChunk> generate(int seed, long index, int cx, int cz, LongPredicate stillNeeded)`  
  _public_
- **method** `new GeneratedBlockChunk(index, cx, cz)`
- **method** `IWorldGen getGenerator()`  
  _public_
- **ctor** `getIndex(layer.environment)`
- **ctor** `getIndex(layer.blockType)`
- **method** `Transform[] getSpawnPoints(int seed)`  
  _public_
- **method** `WorldGenTimingsCollector getTimings()`  
  _public_
- **ctor** `if(layer.environment != null)`
- **ctor** `if(layer.blockType != null)`
- **method** `public Layer(int from, int to, String environment, String blockType)`
- **method** `public Layer()`
- **ctor** `max(layer.from, 0)`
- **ctor** `min(layer.to, 320)`
- **ctor** `setBlock(i, y, z, layer.blockId, 0, 0)`
- **ctor** `setEnvironment(i, y, z, layer.environmentId)`
- **ctor** `setTint(x, z, this.tintId)`
- **ctor** `setTint(i, z, this.tintId)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new WorldGenLoadException("Unknown key! " + layer.environment)`
- **method** `new WorldGenLoadException("Unknown key! " + layer.blockType)`

### class `FlatWorldGen`

```java
static class FlatWorldGen implements IWorldGen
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

### class `Layer`

```java
static class Layer
```

#### Fields

- `int blockId`  
  _public_
- `String blockType`  
  _public_
- `BuilderCodec<Layer> CODEC`  
  _final_
- `String environment`  
  _public_
- `int environmentId`  
  _public_
- `int from`  
  _public_
- `int to`  
  _public_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public Layer(int from, int to, String environment, String blockType)`
- **method** `public Layer()`
- **method** `String toString()`  
  _public_

