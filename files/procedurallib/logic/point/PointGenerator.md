# procedurallib/logic/point/PointGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/point/PointGenerator.java`

## Types

### class `PointGenerator`

```java
public class PointGenerator implements IPointGenerator /* */
```

#### Fields

- `ResultBuffer.Bounds2d bounds`
- `ResultBuffer.ResultBuffer2d buffer`
- `return buffer`
- `ResultBuffer.ResultBuffer3d buffer`
- `return buffer`
- `ResultBuffer.ResultBuffer2d buffer`
- `return buffer`
- `ResultBuffer.ResultBuffer3d buffer`
- `return buffer`
- `CellDistanceFunction cellDistanceFunction`  
  _final_
- `return false`
- `return false`
- `return false`
- `PointEvaluator pointEvaluator`  
  _final_
- `int result`
- `return result`
- `int seedOffset`  
  _final_
- `PointGenerator that`
- `return true`
- `int x0`
- `int x1`
- `int xr`
- `int xr`
- `int xr`
- `int xr`
- `int y0`
- `int y1`
- `int yr`
- `int yr`
- `int yr`
- `int yr`
- `int zr`
- `int zr`

#### Methods / Constructors

- **ctor** `assign(minX, minY, maxX, maxY)`
- **method** `void collect(int seed, double minX, double minY, double maxX, double maxY, IPointGenerator.PointConsumer2d consumer)`  
  _public_
- **ctor** `collect(seed, seed + this.seedOffset, x0, y0, x1, y1, bounds, consumer, pointConsumer, this.pointEvaluator)`
- **method** `void collect0(int seed, double minX, double minY, double maxX, double maxY, PointConsumer<IPointGenerator.PointConsumer2d> pointConsumer, IPointGenerator.PointConsumer2d consumer)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(that.pointEvaluator)`
- **ctor** `getCellX(x, y)`
- **ctor** `getCellX(x, y, z)`
- **ctor** `getCellX(x, y)`
- **ctor** `getCellX(x, y, z)`
- **ctor** `getCellX(minX, minY)`
- **ctor** `getCellX(maxX, maxY)`
- **ctor** `getCellY(x, y)`
- **ctor** `getCellY(x, y, z)`
- **ctor** `getCellY(x, y)`
- **ctor** `getCellY(x, y, z)`
- **ctor** `getCellY(minX, minY)`
- **ctor** `getCellY(maxX, maxY)`
- **ctor** `getCellZ(x, y, z)`
- **ctor** `getCellZ(x, y, z)`
- **method** `double getInterval()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **method** `ResultBuffer.Bounds2d localBounds2d()`  
  _protected_
- **ctor** `localBounds2d()`
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **ctor** `localBuffer2d()`
- **method** `ResultBuffer.ResultBuffer3d localBuffer3d()`  
  _protected_
- **ctor** `localBuffer3d()`
- **ctor** `localBuffer3d()`
- **method** `ResultBuffer.ResultBuffer2d nearest2D(int seed, double x, double y)`  
  _public_
- **ctor** `nearest2D(seed + this.seedOffset, x, y, xr, yr, buffer, this.pointEvaluator)`
- **method** `ResultBuffer.ResultBuffer3d nearest3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `nearest3D(seed + this.seedOffset, x, y, z, xr, yr, zr, buffer, this.pointEvaluator)`
- **method** `public PointGenerator(int seedOffset, CellDistanceFunction cellDistanceFunction, PointEvaluator pointEvaluator)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `scale(z)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `scale(z)`
- **ctor** `scale(minX)`
- **ctor** `scale(minY)`
- **ctor** `scale(maxX)`
- **ctor** `scale(maxY)`
- **method** `String toString()`  
  _public_
- **method** `ResultBuffer.ResultBuffer2d transition2D(int seed, double x, double y)`  
  _public_
- **ctor** `transition2D(seed + this.seedOffset, x, y, xr, yr, buffer, this.pointEvaluator)`
- **method** `ResultBuffer.ResultBuffer3d transition3D(int seed, double x, double y, double z)`  
  _public_
- **ctor** `transition3D(seed + this.seedOffset, x, y, z, xr, yr, zr, buffer, this.pointEvaluator)`

