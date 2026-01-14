# server/worldgen/prefab/PrefabPatternGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/prefab/PrefabPatternGenerator.java`

## Types

### class `PrefabPatternGenerator`

```java
public class PrefabPatternGenerator
```

#### Fields

- `PrefabCategory category`  
  _final_
- `boolean deepSearch`  
  _final_
- `ICoordinateDoubleSupplier displacement`  
  _final_
- `int exclusionRadius`  
  _final_
- `boolean fitHeightmap`  
  _final_
- `IPointGenerator gridGenerator`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `IHeightThresholdInterpreter heightThresholdInterpreter`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `int maxSize`  
  _final_
- `boolean onWater`  
  _final_
- `IBlockFluidCondition parentCondition`  
  _final_
- `BlockMaskCondition prefabPlacementConfiguration`  
  _final_
- `PrefabRotation[] rotations`  
  _final_
- `int seedOffset`  
  _final_
- `boolean submerge`  
  _final_

#### Methods / Constructors

- **method** `PrefabCategory getCategory()`  
  _public_
- **method** `int getDisplacement(int seed, int x, int z)`  
  _public_
- **method** `int getExclusionRadius()`  
  _public_
- **method** `IPointGenerator getGridGenerator()`  
  _public_
- **method** `ICoordinateRndCondition getHeightCondition()`  
  _public_
- **method** `IHeightThresholdInterpreter getHeightThresholdInterpreter()`  
  _public_
- **method** `ICoordinateCondition getMapCondition()`  
  _public_
- **method** `int getMaxSize()`  
  _public_
- **method** `IBlockFluidCondition getParentCondition()`  
  _public_
- **method** `BlockMaskCondition getPrefabPlacementConfiguration()`  
  _public_
- **method** `PrefabRotation[] getRotations()`  
  _public_
- **method** `boolean isDeepSearch()`  
  _public_
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isOnWater()`  
  _public_
- **method** `boolean isSubmerge()`  
  _public_
- **method** `public PrefabPatternGenerator(int seedOffset, PrefabCategory category, IPointGenerator gridGenerator, ICoordinateRndCondition heightCondition, IHeightThresholdInterpreter heightThresholdInterpreter, BlockMaskCondition prefabPlacementConfiguration, ICoordinateCondition mapCondition, IBlockFluidCondition parentCondition, PrefabRotation[] rotations, ICoordinateDoubleSupplier displacement, boolean fitHeightmap, boolean onWater, boolean deepSearch, boolean submerge, int maxSize, int exclusionRadius)`
- **method** `String toString()`  
  _public_

