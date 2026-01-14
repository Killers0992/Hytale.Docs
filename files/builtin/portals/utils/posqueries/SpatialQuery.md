# builtin/portals/utils/posqueries/SpatialQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/SpatialQuery.java`

## Types

### interface `SpatialQuery`

```java
public interface SpatialQuery
```

#### Fields

- `SpatialQueryDebug debug`
- `Optional<Vector3d> output`
- `return output`

#### Methods / Constructors

- **ctor** `catch(Throwable t)`
- **method** `Stream<Vector3d> createCandidates(World paramWorld, Vector3d paramVector3d, @Nullable SpatialQueryDebug paramSpatialQueryDebug)`
- **method** `Optional<Vector3d> debug(World world, Vector3d origin)`  
  _default_
- **method** `Optional<Vector3d> execute(World world, Vector3d origin)`  
  _default_
- **method** `SpatialQuery filter(PositionPredicate predicate)`  
  _default_
- **method** `new FilterQuery(this, predicate)`
- **ctor** `findFirst()`
- **ctor** `findFirst()`
- **method** `new FlatMapQuery(this, expand)`
- **ctor** `log("Error in SpatialQuery")`
- **ctor** `requireNonNull(debug)`
- **method** `new RuntimeException("Error in SpatialQuery", t)`
- **method** `new SpatialQueryDebug()`
- **method** `SpatialQuery then(SpatialQuery expand)`  
  _default_

