# builtin/hytalegenerator/vectorproviders/VectorProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/vectorproviders/VectorProvider.java`

## Types

### class `VectorProvider`

```java
abstract class VectorProvider
```

#### Fields

- `Vector3d position`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id workerId, @Nullable TerrainDensityProvider terrainDensityProvider)`
- **method** `public Context(@Nonnull Context other)`
- **method** `public Context(@Nonnull Density.Context other)`
- **method** `Vector3d process(@Nonnull Context paramContext)`  
  _abstract_

### class `Context`

```java
static class Context
```

#### Fields

- `Vector3d position`  
  _public_
- `TerrainDensityProvider terrainDensityProvider`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull Vector3d position, @Nonnull WorkerIndexer.Id workerId, @Nullable TerrainDensityProvider terrainDensityProvider)`
- **method** `public Context(@Nonnull Context other)`
- **method** `public Context(@Nonnull Density.Context other)`

