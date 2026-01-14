# math/block/BlockDiamondUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockDiamondUtil.java`

## Types

### class `BlockDiamondUtil`

```java
public class BlockDiamondUtil
```

#### Fields

- `float currentRadiusX`
- `float currentRadiusX`
- `float currentRadiusZ`
- `float currentRadiusZ`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `boolean inInner`
- `float innerRadiusX`
- `float innerRadiusZ`
- `boolean inOuter`
- `int maxX`
- `int maxX`
- `int maxZ`
- `int maxZ`
- `float normalizedY`
- `float normalizedY`
- `float radiusXAdjusted`
- `float radiusXAdjusted`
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

- **ctor** `for(int y = 0; y <= radiusY; y++)`
- **ctor** `for(int x = 0; x <= maxX; x++)`
- **ctor** `for(int z = 0; z <= maxZ; z++)`
- **ctor** `for(int y = 0; y <= radiusY; y++)`
- **ctor** `for(int x = 0; x <= maxX; x++)`
- **ctor** `for(int z = 0; z <= maxZ; z++)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int radiusX, int radiusY, int radiusZ, int thickness, boolean capped, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, radiusX, radiusY, radiusZ, t, consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(inOuter)`
- **ctor** `if(x > 0)`
- **ctor** `if(z > 0)`
- **ctor** `max(0.0F, currentRadiusX - thickness)`
- **ctor** `max(0.0F, currentRadiusZ - thickness)`
- **method** `boolean test(int originX, int originY, int originZ, int x, int y, int z, T context, @Nonnull TriIntObjPredicate<T> consumer)`

