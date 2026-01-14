# server/worldgen/cave/shape/AbstractCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/AbstractCaveNodeShape.java`

## Types

### class `AbstractCaveNodeShape`

```java
abstract class AbstractCaveNodeShape implements CaveNodeShape /* */
```

#### Fields

- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `BlockType> blockTypeMap`
- `CaveNodeType caveNodeType`
- `CaveType caveType`
- `GeneratedBlockChunk chunk`
- `int chunkHeight`
- `int chunkHighX`
- `int chunkHighZ`
- `int chunkLowX`
- `int chunkLowZ`
- `CaveNodeType.CaveNodeCoverEntry[] covers`
- `int current`
- `int currentFluid`
- `int cx`
- `int cz`
- `CaveNodeType.CaveNodeCoverEntry.Entry entry`
- `int environment`
- `int height`
- `boolean heightLimited`
- `int highest`
- `int highestPossible`
- `int i`
- `boolean isCandidateBlock`
- `int lowest`
- `int lowestPossible`
- `int maxX`
- `int maxY`
- `int maxZ`
- `int minX`
- `int minY`
- `int minZ`
- `IWorldBounds shapeBounds`
- `boolean surfaceLimited`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `for(int x = minX; x <= maxX; x++)`
- **ctor** `for(int z = minZ; z <= maxZ; z++)`
- **ctor** `for(int y = minY; y <= height; y++)`
- **ctor** `for(CaveNodeType.CaveNodeCoverEntry cover : covers)`
- **ctor** `get(random)`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(cx, y, cz)`
- **ctor** `getBounds()`
- **ctor** `getCaveNodeType()`
- **ctor** `getCaveType()`
- **ctor** `getChunk()`
- **ctor** `getCoverHeight(lowest, lowestPossible, highest, highestPossible, heightLimited, cover, entry)`
- **ctor** `getCovers()`
- **ctor** `getEnvironment()`
- **ctor** `getFillingBlock(caveType, caveNodeType, y, random)`
- **ctor** `getFillingBlock(caveType, caveNodeType, lowest - 1, random)`
- **ctor** `getFillingBlock(caveType, caveNodeType, highest + 1, random)`
- **ctor** `getFluid(cx, y, cz)`
- **ctor** `getHeight(cx, cz)`
- **ctor** `getHighBoundY()`
- **ctor** `getLowBoundY()`
- **ctor** `if(surfaceLimited)`
- **ctor** `if(height >= chunkHeight)`
- **ctor** `if(isCandidateBlock)`
- **ctor** `isSurfaceLimited()`
- **method** `void populateChunk(int seed, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode node, @Nonnull Random random)`  
  _public_

