# builtin/hytalegenerator/materialproviders/MaterialProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/materialproviders/MaterialProvider.java`

## Types

### class `MaterialProvider`

```java
abstract class MaterialProvider
```

#### Fields

- `double density`  
  _public_
- `int depthIntoCeiling`  
  _public_
- `int depthIntoFloor`  
  _public_
- `double distanceToBiomeEdge`  
  _public_
- `Vector3i position`  
  _public_
- `int spaceAboveFloor`  
  _public_
- `int spaceBelowCeiling`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, double density, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, @Nonnull WorkerIndexer.Id workerId, @Nullable TerrainDensityProvider terrainDensityProvider, double distanceToBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`
- **method** `V getVoxelTypeAt(@Nonnull Context paramContext)`  
  _abstract_
- **method** `MaterialProvider<V> noMaterialProvider()`

### class `Context`

```java
static class Context
```

#### Fields

- `double density`  
  _public_
- `int depthIntoCeiling`  
  _public_
- `int depthIntoFloor`  
  _public_
- `double distanceToBiomeEdge`  
  _public_
- `Vector3i position`  
  _public_
- `int spaceAboveFloor`  
  _public_
- `int spaceBelowCeiling`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3i position, double density, int depthIntoFloor, int depthIntoCeiling, int spaceAboveFloor, int spaceBelowCeiling, @Nonnull WorkerIndexer.Id workerId, @Nullable TerrainDensityProvider terrainDensityProvider, double distanceToBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`

