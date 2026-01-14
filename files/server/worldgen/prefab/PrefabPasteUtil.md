# server/worldgen/prefab/PrefabPasteUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/prefab/PrefabPasteUtil.java`

## Types

### class `PrefabPasteUtil`

```java
public class PrefabPasteUtil
```

#### Fields

- `boolean _fitHeightmap`
- `int _localX`
- `int _localY`
- `int _localZ`
- `int _originHeight`
- `PrefabRotation _rotation`
- `int _specificSeed`
- `int _worldX`
- `int _worldY`
- `int _worldZ`
- `int _yOffset`
- `Holder[] arrayOfHolder`
- `BlockMaskCondition blockMask`  
  _public_
- `int bx`
- `int bx`
- `int by`
- `int bz`
- `int bz`
- `Random childRandom`  
  _final_
- `int currentBlock`
- `int currentFluid`
- `boolean deepSearch`  
  _public_
- `int depth`  
  _private_
- `int environmentId`  
  _public_
- `ChunkGeneratorExecution execution`  
  _public_
- `return false`
- `boolean fitHeightmap`  
  _public_
- `ICoordinateCondition heightCondition`  
  _public_
- `int i`
- `int MAX_RECURSION_DEPTH`  
  _final_
- `Vector3i offset`
- `int originHeight`  
  _public_
- `boolean parentFitHeightmap`
- `int parentSpecificSeed`
- `Vector3i posChunk`  
  _final_
- `Vector3i posWorld`  
  _final_
- `WorldGenPrefabSupplier prefab`
- `return prefab`
- `WorldGenPrefabSupplier prefabSupplier`
- `WorldGenPrefabSupplier[] prefabSuppliers`
- `byte priority`  
  _public_
- `int seed`  
  _public_
- `ICoordinateRndCondition spawnCondition`  
  _public_
- `int specificSeed`  
  _public_
- `WorldGenPrefabSupplier supplier`  
  _public_
- `return true`
- `int yOffset`  
  _public_
- `int yOffset`

#### Methods / Constructors

- **ctor** `add(cx, cy, cz)`
- **ctor** `add(cx, cy, cz)`
- **ctor** `add(rotation)`
- **ctor** `addEntities(offset, buffer.rotation, arrayOfHolder, buffer.specificSeed)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(cx, y, cz)`
- **ctor** `assign(_localX, _localY, _localZ)`
- **ctor** `assign(_worldX, _worldY, _worldZ)`
- **ctor** `clone()`
- **method** `new FastRandom(0L)`
- **method** `new FastRandom(0L)`
- **method** `void generate(@Nonnull PrefabPasteBuffer buffer, PrefabRotation rotation, @Nonnull WorldGenPrefabSupplier supplier, int x, int y, int z, int cx, int cz)`  
  _static_
- **ctor** `generate0(buffer, supplier)`
- **method** `void generate0(@Nonnull PrefabPasteBuffer _buffer, @Nonnull WorldGenPrefabSupplier supplier)`  
  _static_
- **ctor** `generate0(buffer, prefabSupplier)`
- **ctor** `generateChild(cx, cy, cz, path, fitHeightmap, inheritSeed, inheritHeightCondition, weights, rotation, buffer, buffer.childRandom)`
- **method** `void generateChild(int cx, int cy, int cz, String path, boolean fitHeightmap, boolean inheritSeed, boolean inheritHeightCondition, @Nonnull PrefabWeights weights, @Nonnull PrefabRotation rotation, @Nonnull PrefabPasteBuffer buffer, Random random)`  
  _static_
- **ctor** `get(path)`
- **ctor** `getBlock(bx, by, bz)`
- **ctor** `getFluid(bx, by, bz)`
- **ctor** `getHeight(_buffer.seed, _buffer.posWorld.x, _buffer.posWorld.z)`
- **ctor** `hash(parentSpecificSeed, cx, cy, cz)`
- **ctor** `if(_buffer.fitHeightmap)`
- **ctor** `if(buffer.fitHeightmap)`
- **ctor** `if(!inheritSeed)`
- **ctor** `if(parentFitHeightmap)`
- **ctor** `nextPrefab(buffer.childRandom, prefabSuppliers, weights)`
- **method** `WorldGenPrefabSupplier nextPrefab(@Nonnull Random random, @Nonnull WorldGenPrefabSupplier[] prefabSuppliers, @Nonnull PrefabWeights weights)`  
  _static_
- **method** `return nextRandomPrefab(random, prefabSuppliers)`
- **method** `WorldGenPrefabSupplier nextRandomPrefab(@Nonnull Random random, @Nonnull WorldGenPrefabSupplier[] prefabSuppliers)`  
  _static_
- **method** `public PrefabPasteBuffer()`
- **ctor** `reset()`
- **method** `void reset()`
- **ctor** `reset()`
- **ctor** `setBlock(buffer.posChunk.x, buffer.posChunk.y, buffer.posChunk.z, buffer.priority, 0, null)`
- **ctor** `setEnvironment(bx, by, bz, buffer.environmentId)`
- **ctor** `setFluid(bx, by, bz, buffer.priority, fluidId, buffer.environmentId)`
- **method** `void setSeed(int worldSeed, long externalSeed)`  
  _public_
- **ctor** `setSeed(externalSeed)`
- **ctor** `setSeed(externalSeed)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i(buffer.posWorld.x, buffer.posWorld.y + buffer.yOffset, buffer.posWorld.z)`

### class `PrefabPasteBuffer`

```java
static class PrefabPasteBuffer extends PrefabBufferCall /* */
```

#### Fields

- `BlockMaskCondition blockMask`  
  _public_
- `Random childRandom`  
  _final_
- `boolean deepSearch`  
  _public_
- `int depth`  
  _private_
- `int environmentId`  
  _public_
- `ChunkGeneratorExecution execution`  
  _public_
- `boolean fitHeightmap`  
  _public_
- `ICoordinateCondition heightCondition`  
  _public_
- `int originHeight`  
  _public_
- `Vector3i posChunk`  
  _final_
- `Vector3i posWorld`  
  _final_
- `byte priority`  
  _public_
- `int seed`  
  _public_
- `ICoordinateRndCondition spawnCondition`  
  _public_
- `int specificSeed`  
  _public_
- `WorldGenPrefabSupplier supplier`  
  _public_
- `int yOffset`  
  _public_

#### Methods / Constructors

- **method** `new FastRandom(0L)`
- **method** `new FastRandom(0L)`
- **method** `public PrefabPasteBuffer()`
- **ctor** `reset()`
- **method** `void reset()`
- **method** `void setSeed(int worldSeed, long externalSeed)`  
  _public_
- **ctor** `setSeed(externalSeed)`
- **ctor** `setSeed(externalSeed)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

