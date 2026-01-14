# builtin/portals/utils/posqueries/predicates/generic/FlatMapQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/predicates/generic/FlatMapQuery.java`

## Types

### class `FlatMapQuery`

```java
public class FlatMapQuery implements SpatialQuery
```

#### Fields

- `Stream<Vector3d> candidates`
- `return candidates`
- `SpatialQuery expand`  
  _final_
- `SpatialQuery generator`  
  _final_

#### Methods / Constructors

- **method** `Stream<Vector3d> createCandidates(World world, Vector3d origin, @Nullable SpatialQueryDebug debug)`  
  _public_
- **ctor** `flatMap(candidate -> { /* */ Stream<Vector3d> candidates = this.expand.createCandidates(world, candidate, debug)`
- **method** `public FlatMapQuery(SpatialQuery generator, SpatialQuery expand)`
- **ctor** `if(debug != null)`

