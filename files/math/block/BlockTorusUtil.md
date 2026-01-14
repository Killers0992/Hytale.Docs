# math/block/BlockTorusUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/block/BlockTorusUtil.java`

## Types

### class `BlockTorusUtil`

```java
public class BlockTorusUtil
```

#### Fields

- `double distFromCenter`
- `double distFromCenter`
- `double distFromRing`
- `double distFromRing`
- `double distFromTube`
- `double distFromTube`
- `return false`
- `return false`
- `boolean inInner`
- `float innerMinorRadius`
- `boolean inOuter`
- `int majorRadius`
- `int majorRadius`
- `float minorRadiusAdjusted`
- `float minorRadiusAdjusted`
- `int sizeXZ`
- `int sizeXZ`
- `return true`
- `return true`
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **ctor** `for(int x = -sizeXZ; x <= sizeXZ; x++)`
- **ctor** `for(int z = -sizeXZ; z <= sizeXZ; z++)`
- **ctor** `for(int y = -minorRadius; y <= minorRadius; y++)`
- **ctor** `for(int x = -sizeXZ; x <= sizeXZ; x++)`
- **ctor** `for(int z = -sizeXZ; z <= sizeXZ; z++)`
- **ctor** `for(int y = -minorRadius; y <= minorRadius; y++)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int outerRadius, int minorRadius, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(int originX, int originY, int originZ, int outerRadius, int minorRadius, int thickness, boolean capped, @Nullable T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(originX, originY, originZ, outerRadius, minorRadius, t, consumer)`
- **ctor** `if(thickness < 1)`
- **ctor** `if(inOuter)`
- **ctor** `max(1, outerRadius - minorRadius)`
- **ctor** `max(1, outerRadius - minorRadius)`
- **ctor** `max(0.0F, minorRadiusAdjusted - thickness)`

