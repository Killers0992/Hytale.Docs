# math/block/BlockCubeUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockCubeUtil.java`

## Types

### class `BlockCubeUtil`

```java
public class BlockCubeUtil
```

#### Fields

- `int dx`
- `int dx`
- `int dy`
- `int dy`
- `int dz`
- `int dz`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int innerMaxX`
- `int innerMaxX`
- `int innerMaxY`
- `int innerMaxY`
- `int innerMaxZ`
- `int innerMaxZ`
- `int innerMinX`
- `int innerMinX`
- `int innerMinY`
- `int innerMinY`
- `int innerMinZ`
- `int innerMinZ`
- `Vector3i max`
- `Vector3i max`
- `Vector3i min`
- `Vector3i min`
- `int radiusY`
- `int radiusY`
- `return true`
- `return true`
- `return true`
- `return true`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `for(int dx = -radiusX; dx <= radiusX; dx++)`
- **ctor** `for(int dz = -radiusZ; dz <= radiusZ; dz++)`
- **ctor** `for(int dy = -radiusY; dy <= radiusY; dy++)`
- **ctor** `for(int dx = -radiusX; dx <= radiusX; dx++)`
- **ctor** `for(int dz = -radiusZ; dz <= radiusZ; dz++)`
- **ctor** `for(int dy = -radiusY; dy <= radiusY; dy++)`
- **ctor** `for(int x = min.x; x <= max.x; x++)`
- **ctor** `for(int z = min.z; z <= max.z; z++)`
- **ctor** `for(int y = min.y; y <= max.y; y++)`
- **ctor** `for(int x = min.x; x <= max.x; x++)`
- **ctor** `for(int z = min.z; z <= max.z; z++)`
- **ctor** `for(int y = min.y; y <= max.y; y++)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, int thickness, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, thickness, false, t, consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, int thickness, boolean capped, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, thickness, capped, capped, false, t, consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, int thickness, boolean cappedTop, boolean cappedBottom, boolean hollow, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, t, consumer)`
- **method** `boolean forEachBlock(@Nonnull Vector3i pointOne, @Nonnull Vector3i pointTwo, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(@Nonnull Vector3i pointOne, @Nonnull Vector3i pointTwo, int thickness, boolean cappedTop, boolean cappedBottom, boolean hollow, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(pointOne, pointTwo, t, consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(thickness < 1)`
- **ctor** `max(pointOne, pointTwo)`
- **ctor** `max(pointOne, pointTwo)`
- **ctor** `min(pointOne, pointTwo)`
- **ctor** `min(pointOne, pointTwo)`

