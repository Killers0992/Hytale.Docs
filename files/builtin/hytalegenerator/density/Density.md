# builtin/hytalegenerator/density/Density.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/Density.java`

## Types

### class `Density`

```java
abstract class Density
```

#### Fields

- `double DEFAULT_DENSITY`  
  _final_
- `Bounds3i DEFAULT_READ_BOUNDS`  
  _final_
- `double DEFAULT_VALUE`  
  _final_
- `Vector3d densityAnchor`  
  _public_
- `double distanceFromCellWall`  
  _public_
- `double distanceToBiomeEdge`  
  _public_
- `Vector3d position`  
  _public_
- `Vector3d positionsAnchor`  
  _public_
- `int switchState`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `new Bounds3i()`
- **method** `public Context()`
- **method** `public Context(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id workerId, @Nullable Vector3d densityAnchor, int switchState, double distanceFromCellWall, @Nullable TerrainDensityProvider terrainDensityProvider, double distanceToBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`
- **method** `public Context(@Nonnull VectorProvider.Context context)`
- **method** `public Context(@Nonnull TintProvider.Context context)`
- **method** `public Context(@Nonnull EnvironmentProvider.Context context)`
- **method** `public Context(@Nonnull MaterialProvider.Context context)`
- **method** `public Context(@Nonnull Pattern.Context context)`
- **method** `double process(@Nonnull Context paramContext)`  
  _abstract_
- **method** `void setInputs(Density[] inputs)`  
  _public_
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **method** `new Vector3d()`

### class `Context`

```java
static class Context
```

#### Fields

- `Vector3d densityAnchor`  
  _public_
- `double distanceFromCellWall`  
  _public_
- `double distanceToBiomeEdge`  
  _public_
- `Vector3d position`  
  _public_
- `Vector3d positionsAnchor`  
  _public_
- `int switchState`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context()`
- **method** `public Context(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id workerId, @Nullable Vector3d densityAnchor, int switchState, double distanceFromCellWall, @Nullable TerrainDensityProvider terrainDensityProvider, double distanceToBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`
- **method** `public Context(@Nonnull VectorProvider.Context context)`
- **method** `public Context(@Nonnull TintProvider.Context context)`
- **method** `public Context(@Nonnull EnvironmentProvider.Context context)`
- **method** `public Context(@Nonnull MaterialProvider.Context context)`
- **method** `public Context(@Nonnull Pattern.Context context)`
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **ctor** `toVector3d()`
- **method** `new Vector3d()`

