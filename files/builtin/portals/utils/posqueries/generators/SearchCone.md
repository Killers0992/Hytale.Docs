# builtin/portals/utils/posqueries/generators/SearchCone.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/portals/utils/posqueries/generators/SearchCone.java`

## Types

### class `SearchCone`

```java
public class SearchCone implements SpatialQuery /* */
```

#### Fields

- `int attempts`  
  _final_
- `Vector3d dir`
- `Vector3d direction`  
  _final_
- `double distance`
- `double maxDegrees`  
  _final_
- `double maxRadians`
- `double maxRadius`  
  _final_
- `double minRadius`  
  _final_
- `String radiusFmt`
- `ThreadLocalRandom rand`
- `double yawOffset`

#### Methods / Constructors

- **ctor** `add(origin)`
- **method** `Stream<Vector3d> createCandidates(World world, Vector3d origin, @Nullable SpatialQueryDebug debug)`  
  _public_
- **ctor** `current()`
- **ctor** `if(debug != null)`
- **ctor** `limit(this.attempts)`
- **method** `public SearchCone(Vector3d direction, double radius, double maxDegrees, int attempts)`
- **method** `public SearchCone(Vector3d direction, double minRadius, double maxRadius, double maxDegrees, int attempts)`
- **ctor** `setLength(distance)`
- **ctor** `this(direction, radius, radius, maxDegrees, attempts)`
- **ctor** `toRadians(this.maxDegrees)`

