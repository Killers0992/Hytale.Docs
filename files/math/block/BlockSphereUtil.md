# math/block/BlockSphereUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockSphereUtil.java`

## Types

### class `BlockSphereUtil`

```java
public class BlockSphereUtil
```

#### Fields

- `int ceiledRadius`
- `double dx`
- `double dy`
- `double dy`
- `double dz`
- `double dz`
- `double dz`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `float innerQx`
- `float innerQy`
- `float innerQz`
- `float innerRadiusXAdjusted`
- `float innerRadiusYAdjusted`
- `float innerRadiusZAdjusted`
- `float invInnerRadiusX2`
- `float invInnerRadiusY2`
- `float invInnerRadiusZ2`
- `float invRadiusX2`
- `double invRadiusXSqr`
- `float invRadiusXSqr`
- `float invRadiusY2`
- `double invRadiusYSqr`
- `float invRadiusYSqr`
- `float invRadiusZ2`
- `int maxX`
- `int maxY`
- `int maxZ`
- `int maxZ`
- `float outerQx`
- `float outerQy`
- `float outerQz`
- `double qx`
- `float qx`
- `float qx`
- `float qy`
- `float radiusXAdjusted`
- `float radiusXAdjusted`
- `float radiusYAdjusted`
- `float radiusYAdjusted`
- `float radiusZAdjusted`
- `float radiusZAdjusted`
- `return true`
- `return true`
- `return true`
- `int x`
- `int x`
- `int x`
- `int y`
- `int y`
- `int y`
- `int z`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `ceil(radius)`
- **ctor** `for(int x = -ceiledRadius; x <= ceiledRadius; x++)`
- **ctor** `for(int y = maxY; y >= minY; y--)`
- **ctor** `for(int z = minZ; z <= maxZ; z++)`
- **ctor** `for(int x = 0; x <= radiusX; x++)`
- **ctor** `for(int y = 0; y <= maxY; y++)`
- **ctor** `for(int z = 0; z <= maxZ; z++)`
- **ctor** `for(int y = 0, y1 = 1; y <= radiusY; y++, y1++)`
- **ctor** `for(int x = 0, x1 = 1; x <= maxX; x++, x1++)`
- **ctor** `for(int z = 0, z1 = 1; z <= maxZ; z++, z1++)`
- **method** `void forEachBlock(int originX, int originY, int originZ, int radius, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **ctor** `forEachBlock(originX, originY, originZ, radius, radius, radius, t, consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `void forEachBlock(int originX, int originY, int originZ, int radius, int thickness, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **ctor** `forEachBlock(originX, originY, originZ, radius, radius, radius, thickness, t, consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, int thickness, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, radiusY, radiusZ, t, consumer)`
- **method** `void forEachBlockExact(int originX, int originY, int originZ, double radius, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(innerQx + innerQy + innerQz < 1.0F)`
- **ctor** `if(outerQx + outerQy + outerQz < 1.0F)`
- **ctor** `if(x > 0)`
- **ctor** `if(y > 0)`
- **method** `boolean test(int originX, int originY, int originZ, int x, int y, int z, T context, @Nonnull TriIntObjPredicate<T> consumer)`
- **ctor** `test(originX + x, originY + y, originZ - z, context)`

