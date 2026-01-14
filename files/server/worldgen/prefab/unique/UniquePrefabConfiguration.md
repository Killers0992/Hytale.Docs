# server/worldgen/prefab/unique/UniquePrefabConfiguration.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/prefab/unique/UniquePrefabConfiguration.java`

## Types

### class `UniquePrefabConfiguration`

```java
public class UniquePrefabConfiguration
```

#### Fields

- `Vector2d anchor`  
  _final_
- `IIntCondition biomeMask`  
  _final_
- `int environmentId`  
  _final_
- `double exclusionRadiusSquared`  
  _final_
- `boolean fitHeightmap`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `int maxAttempts`  
  _final_
- `double maxDistance`  
  _final_
- `boolean onWater`  
  _final_
- `IBlockFluidCondition parent`  
  _final_
- `BlockMaskCondition placementConfiguration`  
  _final_
- `PrefabRotation[] rotations`  
  _final_
- `boolean showOnMap`  
  _final_
- `boolean spawnLocation`  
  _final_
- `Vector3d spawnOffset`  
  _final_
- `boolean submerge`  
  _final_
- `double zoneBorderExclusion`  
  _final_

#### Methods / Constructors

- **ctor** `eval(block, fluid)`
- **method** `Vector2d getAnchor()`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `double getExclusionRadiusSquared()`  
  _public_
- **method** `ICoordinateRndCondition getHeightCondition()`  
  _public_
- **method** `ICoordinateCondition getMapCondition()`  
  _public_
- **method** `int getMaxAttempts()`  
  _public_
- **method** `double getMaxDistance()`  
  _public_
- **method** `BlockMaskCondition getPlacementConfiguration()`  
  _public_
- **method** `PrefabRotation getRotation(@Nonnull Random random)`  
  _public_
- **method** `Vector3d getSpawnOffset()`  
  _public_
- **method** `double getZoneBorderExclusion()`  
  _public_
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isOnWater()`  
  _public_
- **method** `boolean isShowOnMap()`  
  _public_
- **method** `boolean isSpawnLocation()`  
  _public_
- **method** `boolean isSubmerge()`  
  _public_
- **method** `boolean isValidParentBiome(@Nonnull Biome biome)`  
  _public_
- **method** `boolean isValidParentBlock(int block, int fluid)`  
  _public_
- **method** `public UniquePrefabConfiguration(ICoordinateRndCondition heightCondition, BlockMaskCondition placementConfiguration, PrefabRotation[] rotations, IIntCondition biomeMask, ICoordinateCondition mapCondition, IBlockFluidCondition parent, Vector2d anchor, Vector3d spawnOffset, double maxDistance, boolean fitHeightmap, boolean submerge, boolean onWater, int environmentId, int maxAttempts, double exclusionRadius, boolean spawnLocation, double zoneBorderExclusion, boolean showOnMap)`

