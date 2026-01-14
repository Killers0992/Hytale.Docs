# server/worldgen/chunk/populator/WaterPopulator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/chunk/populator/WaterPopulator.java`

## Types

### class `WaterPopulator`

```java
public class WaterPopulator
```

#### Fields

- `Biome biome`
- `int blockId`
- `BlockType blockType`
- `int currentBlockId`
- `int cx`
- `int cz`
- `int fluidId`
- `byte priority`
- `byte rawPriority`
- `WaterContainer waterContainer`
- `int waterMax`
- `int waterMin`
- `int x`
- `int y`

#### Methods / Constructors

- **ctor** `for(int cx = 0; cx < 32; cx++)`
- **ctor** `for(int cz = 0; cz < 32; cz++)`
- **ctor** `for(int y = waterMin; y <= waterMax; y++)`
- **ctor** `getAsset(currentBlockId)`
- **ctor** `getBiome()`
- **ctor** `getBlock()`
- **ctor** `getBlock(cx, y, cz)`
- **ctor** `getFluid()`
- **ctor** `getMax(seed, x, z)`
- **ctor** `getMin(seed, x, z)`
- **ctor** `getRaw(cx, y, cz)`
- **ctor** `getWaterContainer()`
- **ctor** `globalZ(cz)`
- **ctor** `if(waterMin <= waterMax)`
- **ctor** `if(blockId != 0 && priority < 4)`
- **method** `void populate(int seed, @Nonnull ChunkGeneratorExecution execution)`  
  _static_
- **ctor** `submergeBlock(cx, y, cz, blockId, fluidId, execution)`
- **method** `void submergeBlock(int cx, int y, int cz, int blockId, int fluidId, @Nonnull ChunkGeneratorExecution execution)`  
  _static_
- **ctor** `submergeColumn(seed, cx, cz, execution)`
- **method** `void submergeColumn(int seed, int cx, int cz, @Nonnull ChunkGeneratorExecution execution)`  
  _static_

