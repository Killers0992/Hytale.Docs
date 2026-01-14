# server/worldgen/container/UniquePrefabContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/UniquePrefabContainer.java`

## Types

### class `UniquePrefabContainer`

```java
public class UniquePrefabContainer
```

#### Fields

- `IChunkBounds bounds`
- `PrefabCategory category`  
  _final_
- `UniquePrefabConfiguration configuration`
- `BlockMaskCondition configuration`  
  _final_
- `UniquePrefabEntry[] entries`
- `return entries`
- `int environmentId`  
  _final_
- `double exclusionRadiusSquared`  
  _final_
- `FastRandom fastRandom`
- `boolean fitHeightmap`  
  _final_
- `UniquePrefabGenerator generator`
- `UniquePrefabGenerator[] generators`  
  _final_
- `int highBoundX`  
  _final_
- `int highBoundY`  
  _final_
- `int highBoundZ`  
  _final_
- `int i`
- `Vector3i location`
- `int lowBoundX`  
  _final_
- `int lowBoundY`  
  _final_
- `int lowBoundZ`  
  _final_
- `String name`  
  _final_
- `Vector3i position`  
  _final_
- `IPrefabBuffer prefab`
- `WorldGenPrefabSupplier prefabSupplier`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `int seedOffset`  
  _final_
- `boolean showOnMap`  
  _final_
- `boolean spawnLocation`  
  _final_
- `Vector3d spawnOffset`  
  _final_
- `boolean submerge`  
  _final_

#### Methods / Constructors

- **ctor** `for(int i = 0; i < this.generators.length; i++)`
- **method** `UniquePrefabEntry[] generate(int seed, @Nullable Vector2i position, @Nonnull ChunkGenerator chunkGenerator)`  
  _public_
- **ctor** `getBounds(prefab)`
- **method** `PrefabCategory getCategory()`  
  _public_
- **ctor** `getConfiguration()`
- **method** `BlockMaskCondition getConfiguration()`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `double getExclusionRadiusSquared()`  
  _public_
- **method** `UniquePrefabGenerator[] getGenerators()`  
  _public_
- **ctor** `getHighBoundX(rotation)`
- **method** `int getHighBoundX()`  
  _public_
- **method** `int getHighBoundY()`  
  _public_
- **ctor** `getHighBoundZ(rotation)`
- **method** `int getHighBoundZ()`  
  _public_
- **ctor** `getLowBoundX(rotation)`
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **ctor** `getLowBoundZ(rotation)`
- **method** `int getLowBoundZ()`  
  _public_
- **ctor** `getMaxY()`
- **ctor** `getMinY()`
- **method** `String getName()`  
  _public_
- **method** `Vector3i getPosition()`  
  _public_
- **method** `WorldGenPrefabSupplier getPrefabSupplier()`  
  _public_
- **method** `PrefabRotation getRotation()`  
  _public_
- **method** `Vector3d getSpawnOffset()`  
  _public_
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isShowOnMap()`  
  _public_
- **method** `boolean isSpawnLocation()`  
  _public_
- **method** `boolean isSubmerge()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public UniquePrefabContainer(int seedOffset, UniquePrefabGenerator[] generators)`
- **method** `private UniquePrefabEntry(String name, @Nonnull PrefabCategory category, @Nonnull Vector3i position, @Nonnull WorldGenPrefabSupplier prefabSupplier, BlockMaskCondition configuration, @Nonnull PrefabRotation rotation, Vector3d spawnOffset, int environmentId, boolean fitHeightmap, boolean submergeable, double exclusionRadiusSquared, boolean spawnLocation, boolean showOnMap)`

### class `UniquePrefabEntry`

```java
static class UniquePrefabEntry
```

#### Fields

- `IChunkBounds bounds`
- `PrefabCategory category`  
  _final_
- `BlockMaskCondition configuration`  
  _final_
- `int environmentId`  
  _final_
- `double exclusionRadiusSquared`  
  _final_
- `boolean fitHeightmap`  
  _final_
- `int highBoundX`  
  _final_
- `int highBoundY`  
  _final_
- `int highBoundZ`  
  _final_
- `int lowBoundX`  
  _final_
- `int lowBoundY`  
  _final_
- `int lowBoundZ`  
  _final_
- `String name`  
  _final_
- `Vector3i position`  
  _final_
- `IPrefabBuffer prefab`
- `WorldGenPrefabSupplier prefabSupplier`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `boolean showOnMap`  
  _final_
- `boolean spawnLocation`  
  _final_
- `Vector3d spawnOffset`  
  _final_
- `boolean submerge`  
  _final_

#### Methods / Constructors

- **ctor** `getBounds(prefab)`
- **method** `PrefabCategory getCategory()`  
  _public_
- **method** `BlockMaskCondition getConfiguration()`  
  _public_
- **method** `int getEnvironmentId()`  
  _public_
- **method** `double getExclusionRadiusSquared()`  
  _public_
- **ctor** `getHighBoundX(rotation)`
- **method** `int getHighBoundX()`  
  _public_
- **method** `int getHighBoundY()`  
  _public_
- **ctor** `getHighBoundZ(rotation)`
- **method** `int getHighBoundZ()`  
  _public_
- **ctor** `getLowBoundX(rotation)`
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **ctor** `getLowBoundZ(rotation)`
- **method** `int getLowBoundZ()`  
  _public_
- **ctor** `getMaxY()`
- **ctor** `getMinY()`
- **method** `String getName()`  
  _public_
- **method** `Vector3i getPosition()`  
  _public_
- **method** `WorldGenPrefabSupplier getPrefabSupplier()`  
  _public_
- **method** `PrefabRotation getRotation()`  
  _public_
- **method** `Vector3d getSpawnOffset()`  
  _public_
- **method** `boolean isFitHeightmap()`  
  _public_
- **method** `boolean isShowOnMap()`  
  _public_
- **method** `boolean isSpawnLocation()`  
  _public_
- **method** `boolean isSubmerge()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `private UniquePrefabEntry(String name, @Nonnull PrefabCategory category, @Nonnull Vector3i position, @Nonnull WorldGenPrefabSupplier prefabSupplier, BlockMaskCondition configuration, @Nonnull PrefabRotation rotation, Vector3d spawnOffset, int environmentId, boolean fitHeightmap, boolean submergeable, double exclusionRadiusSquared, boolean spawnLocation, boolean showOnMap)`

