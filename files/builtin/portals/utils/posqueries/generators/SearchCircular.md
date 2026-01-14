# builtin/portals/utils/posqueries/generators/SearchCircular.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/generators/SearchCircular.java`

## Types

### class `SearchCircular`

```java
public class SearchCircular implements SpatialQuery /* */
```

#### Fields

- `int attempts`  
  _final_
- `double maxRadius`  
  _final_
- `double minRadius`  
  _final_
- `double rad`
- `double radius`
- `String radiusFmt`
- `ThreadLocalRandom rand`

#### Methods / Constructors

- **method** `Stream<Vector3d> createCandidates(World world, Vector3d origin, @Nullable SpatialQueryDebug debug)`  
  _public_
- **ctor** `current()`
- **ctor** `if(debug != null)`
- **ctor** `limit(this.attempts)`
- **method** `public SearchCircular(double radius, int attempts)`
- **method** `public SearchCircular(double minRadius, double maxRadius, int attempts)`
- **ctor** `this(radius, radius, attempts)`

