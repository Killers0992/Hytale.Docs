# math/block/BlockCylinderUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockCylinderUtil.java`

## Types

### class `BlockCylinderUtil`

```java
public class BlockCylinderUtil
```

#### Fields

- `boolean cap`
- `double dz`
- `double dz`
- `return false`
- `return false`
- `return false`
- `return false`
- `double innerDZ`
- `int innerMinY`
- `double innerQx`
- `float innerRadiusXAdjusted`
- `float innerRadiusZAdjusted`
- `double invInnerRadiusXSqr`
- `double invRadiusXSqr`
- `double invRadiusXSqr`
- `int maxZ`
- `int minZ`
- `double qx`
- `double qx`
- `float radiusXAdjusted`
- `float radiusXAdjusted`
- `float radiusZAdjusted`
- `float radiusZAdjusted`
- `return true`
- `return true`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `ceil(innerDZ)`
- **ctor** `for(int x = -radiusX; x <= radiusX; x++)`
- **ctor** `for(int z = minZ; z <= maxZ; z++)`
- **ctor** `for(int y = height - 1; y >= 0; y--)`
- **ctor** `for(int y = height - 1; y >= 0; y--)`
- **ctor** `for(int x = -radiusX; x <= radiusX; x++)`
- **ctor** `for(; z <= maxZ; z++)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, int thickness, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, thickness, false, t, consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int height, int radiusZ, int thickness, boolean capped, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, t, consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, height, radiusZ, t, consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(innerRadiusXAdjusted <= 0.0F || innerRadiusZAdjusted <= 0.0F)`
- **ctor** `if(z == 0)`

