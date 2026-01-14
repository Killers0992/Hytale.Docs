# builtin/hytalegenerator/density/Density$Context.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/Density$Context.java`

## Types

### class `Context`

```java
public class Context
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

