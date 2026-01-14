# builtin/portals/utils/posqueries/predicates/generic/FilterQuery.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/predicates/generic/FilterQuery.java`

## Types

### class `FilterQuery`

```java
public class FilterQuery implements SpatialQuery
```

#### Fields

- `boolean accepted`
- `return accepted`
- `AtomicBoolean failed`
- `boolean failFast`  
  _final_
- `PositionPredicate predicate`  
  _final_
- `SpatialQuery query`  
  _final_
- `Stream<Vector3d> stream`
- `return stream`

#### Methods / Constructors

- **method** `new AtomicBoolean()`
- **method** `Stream<Vector3d> createCandidates(World world, Vector3d origin, @Nullable SpatialQueryDebug debug)`  
  _public_
- **ctor** `createCandidates(world, origin, debug)`
- **ctor** `filter(candidate -> { /* */ boolean accepted = this.predicate.test(world, candidate)`
- **method** `public FilterQuery(SpatialQuery query, PositionPredicate predicate)`
- **method** `public FilterQuery(SpatialQuery query, PositionPredicate predicate, boolean failFast)`
- **ctor** `if(this.failFast)`
- **ctor** `if(debug != null)`
- **ctor** `if(!accepted)`
- **ctor** `set(true)`
- **ctor** `this(query, predicate, false)`

