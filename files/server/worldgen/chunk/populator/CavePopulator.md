# server/worldgen/chunk/populator/CavePopulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/populator/CavePopulator.java`

## Types

### class `CavePopulator`

```java
public class CavePopulator
```

#### Fields

- `PrefabPasteUtil.PrefabPasteBuffer buffer`
- `IPointGenerator cavePointGenerator`
- `ChunkGenerator chunkGenerator`
- `long chunkIndex`
- `int chunkX`
- `int chunkZ`
- `int cx`
- `int cz`
- `int environment`
- `long externalSeed`
- `return false`
- `int height`
- `ICoordinateCondition heightCondition`
- `int minX`
- `int minZ`
- `Random random`
- `ZoneBiomeResult result`
- `boolean submerge`
- `return true`
- `int x`

#### Methods / Constructors

- **ctor** `eval(seed + -173220171, x, height, z)`
- **ctor** `floor(dz)`
- **ctor** `generate(buffer, rotation, supplier, x, y, z, cx, cz)`
- **method** `void generatePrefabAt(int seed, int x, int z, int y, int environment, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode node, BlockMaskCondition configuration, @Nonnull WorldGenPrefabSupplier supplier, PrefabRotation rotation)`  
  _static_
- **ctor** `getChunkGenerator()`
- **ctor** `getEntryPointGenerator()`
- **ctor** `getEnvironment()`
- **ctor** `getHeight(seed, x, z)`
- **ctor** `getHeightCondition()`
- **ctor** `getIndex()`
- **ctor** `getLowBoundX()`
- **ctor** `getLowBoundZ()`
- **ctor** `getX()`
- **ctor** `getZ()`
- **ctor** `getZoneBiomeResultAt(seed, x, z)`
- **method** `boolean isMatchingHeightThreshold(int seed, int x, int z, @Nonnull ChunkGenerator chunkGenerator, @Nonnull CaveType caveType)`  
  _static_
- **ctor** `isSubmerge()`
- **method** `void populate(int seed, @Nonnull ChunkGeneratorExecution execution)`  
  _static_
- **method** `void populate(int seed, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave)`  
  _static_
- **ctor** `populateCaveNode(seed, execution, cave, node, random)`
- **method** `void populateCaveNode(int seed, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode caveNode, @Nonnull Random random)`  
  _static_
- **ctor** `populateChunk(seed, execution, cave, caveNode, random)`
- **ctor** `populatePrefab(seed, environment, execution, cave, node, prefab)`
- **method** `void populatePrefab(int seed, int environment, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode node, @Nonnull CavePrefab prefab)`  
  _static_
- **method** `new Random()`
- **method** `void run(int seed, double dx, double dz, @Nonnull ChunkGeneratorExecution execution, Zone zone, @Nonnull CaveType caveType)`  
  _static_
- **ctor** `setPriorityModifier(CaveBlockPriorityModifier.INSTANCE)`
- **ctor** `setPriorityModifier(BlockPriorityModifier.NONE)`
- **ctor** `setSeed(seed, externalSeed)`

