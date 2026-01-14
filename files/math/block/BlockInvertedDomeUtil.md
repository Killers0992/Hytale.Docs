# math/block/BlockInvertedDomeUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockInvertedDomeUtil.java`

## Types

### class `BlockInvertedDomeUtil`

```java
public class BlockInvertedDomeUtil
```

#### Fields

- `double dx`
- `double dy`
- `double dz`
- `double dz`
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
- `float invRadiusXSqr`
- `float invRadiusY2`
- `float invRadiusYSqr`
- `float invRadiusZ2`
- `boolean isAtTop`
- `int maxX`
- `int maxY`
- `int maxZ`
- `int maxZ`
- `float outerQx`
- `float outerQy`
- `float outerQz`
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
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `for(int x = 0; x <= radiusX; x++)`
- **ctor** `for(int y = 0; y <= maxY; y++)`
- **ctor** `for(int z = 0; z <= maxZ; z++)`
- **ctor** `for(int y = 0, y1 = 1; y <= radiusY; y++, y1++)`
- **ctor** `for(int x = 0, x1 = 1; x <= maxX; x++, x1++)`
- **ctor** `for(int z = 0, z1 = 1; z <= maxZ; z++, z1++)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, int thickness, boolean capped, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, radiusY, radiusZ, t, consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(isAtTop)`
- **ctor** `if(innerQx + innerQy + innerQz < 1.0F)`
- **ctor** `if(outerQx + outerQy + outerQz < 1.0F)`
- **ctor** `if(x > 0)`
- **method** `boolean test(int originX, int originY, int originZ, int x, int y, int z, T context, @Nonnull TriIntObjPredicate<T> consumer)`
- **ctor** `test(originX + x, originY + y, originZ - z, context)`

