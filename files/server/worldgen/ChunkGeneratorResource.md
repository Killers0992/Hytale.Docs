# server/worldgen/ChunkGeneratorResource.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/ChunkGeneratorResource.java`

## Types

### class `ChunkGeneratorResource`

```java
public class ChunkGeneratorResource
```

#### Fields

- `ResultBuffer.Bounds2d bounds2d`  
  _final_
- `ExtendedCoordinateCache.ExtendedCoordinateKey<CaveType> cacheCaveCoordinateKey`  
  _final_
- `CoordinateCache.CoordinateKey cacheCoordinateKey`  
  _final_
- `Vector2d cacheVector2d`  
  _final_
- `ChunkGenerator chunkGenerator`  
  _protected_
- `ClimateNoise.Buffer climateBuffer`  
  _final_
- `IntList coverArray`  
  _final_
- `PrefabPasteUtil.PrefabPasteBuffer prefabBuffer`  
  _final_
- `PrefabPopulator prefabPopulator`  
  _final_
- `IPrefabBuffer> prefabs`
- `BlockPriorityChunk priorityChunk`  
  _final_
- `Random random`  
  _final_
- `Random random2`  
  _final_
- `ResultBuffer.ResultBuffer2d resultBuffer2d`  
  _final_
- `ResultBuffer.ResultBuffer3d resultBuffer3d`  
  _final_
- `ZoneBiomeResult zoneBiomeResult`  
  _final_

#### Methods / Constructors

- **method** `new BlockPriorityChunk()`
- **ctor** `Bounds2d()`
- **ctor** `Buffer()`
- **method** `public ChunkGeneratorResource()`
- **ctor** `CoordinateKey()`
- **ctor** `ExtendedCoordinateKey()`
- **method** `new FastRandom(0L)`
- **method** `new FastRandom(0L)`
- **method** `IPrefabBuffer getPrefab(WorldGenPrefabSupplier prefabSupplier)`  
  _protected_
- **ctor** `getPrefabAccessor(prefabSupplier)`
- **method** `Random getRandom()`  
  _public_
- **method** `void init(ChunkGenerator chunkGenerator)`  
  _public_
- **method** `new IntArrayList(5)`
- **ctor** `PrefabPasteBuffer()`
- **method** `new PrefabPopulator()`
- **method** `void release()`  
  _public_
- **ctor** `ResultBuffer2d()`
- **ctor** `ResultBuffer3d()`
- **ctor** `shutdown()`
- **method** `new Vector2d()`
- **method** `new ZoneBiomeResult()`

