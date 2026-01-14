# math/util/NearestBlockUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/util/NearestBlockUtil.java`

## Types

### class `NearestBlockUtil`

```java
final class NearestBlockUtil
```

#### Fields

- `int blockX`
- `int blockY`
- `int blockZ`
- `IterationElement[] DEFAULT_ELEMENTS`  
  _final_
- `double dist`
- `double dx`
- `double dy`
- `double dz`
- `Vector3i nearest`
- `return nearest`
- `double nearestDist`
- `int ox`  
  _final_
- `int oy`  
  _final_
- `int oz`  
  _final_
- `double rx`
- `double ry`
- `double rz`
- `DoubleUnaryOperator x`  
  _final_
- `DoubleUnaryOperator y`  
  _final_
- `DoubleUnaryOperator z`  
  _final_

#### Methods / Constructors

- **ctor** `applyAsDouble(rx)`
- **ctor** `applyAsDouble(ry)`
- **ctor** `applyAsDouble(rz)`
- **ctor** `assign(tmp)`
- **method** `Vector3i findNearestBlock(@Nonnull Vector3d position, @Nonnull BiPredicate<Vector3i, T> validBlock, T t)`
- **method** `Vector3i findNearestBlock(@Nonnull IterationElement[] elements, @Nonnull Vector3d position, @Nonnull BiPredicate<Vector3i, T> validBlock, T t)`
- **method** `Vector3i findNearestBlock(double x, double y, double z, @Nonnull BiPredicate<Vector3i, T> validBlock, T t)`
- **method** `return findNearestBlock(DEFAULT_ELEMENTS, x, y, z, validBlock, t)`
- **method** `Vector3i findNearestBlock(@Nonnull IterationElement[] elements, double x, double y, double z, @Nonnull BiPredicate<Vector3i, T> validBlock, T t)`
- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(z)`
- **ctor** `for(IterationElement element : elements)`
- **method** `int getOffsetX()`  
  _public_
- **method** `int getOffsetY()`  
  _public_
- **method** `int getOffsetZ()`  
  _public_
- **method** `DoubleUnaryOperator getX()`  
  _public_
- **method** `DoubleUnaryOperator getY()`  
  _public_
- **method** `DoubleUnaryOperator getZ()`  
  _public_
- **method** `public IterationElement(int ox, int oy, int oz, DoubleUnaryOperator x, DoubleUnaryOperator y, DoubleUnaryOperator z)`
- **method** `private NearestBlockUtil()`
- **method** `new UnsupportedOperationException()`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

### class `IterationElement`

```java
static class IterationElement
```

#### Fields

- `int ox`  
  _final_
- `int oy`  
  _final_
- `int oz`  
  _final_
- `DoubleUnaryOperator x`  
  _final_
- `DoubleUnaryOperator y`  
  _final_
- `DoubleUnaryOperator z`  
  _final_

#### Methods / Constructors

- **method** `int getOffsetX()`  
  _public_
- **method** `int getOffsetY()`  
  _public_
- **method** `int getOffsetZ()`  
  _public_
- **method** `DoubleUnaryOperator getX()`  
  _public_
- **method** `DoubleUnaryOperator getY()`  
  _public_
- **method** `DoubleUnaryOperator getZ()`  
  _public_
- **method** `public IterationElement(int ox, int oy, int oz, DoubleUnaryOperator x, DoubleUnaryOperator y, DoubleUnaryOperator z)`

