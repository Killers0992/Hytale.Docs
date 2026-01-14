# procedurallib/logic/cell/BorderDistanceFunction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/BorderDistanceFunction.java`

## Types

### class `BorderDistanceFunction`

```java
public class BorderDistanceFunction implements CellDistanceFunction
```

#### Fields

- `PointEvaluator borderEvaluator`  
  _final_
- `PointEvaluator cellEvaluator`  
  _final_
- `int cx`
- `int cy`
- `IIntCondition density`  
  _final_
- `CellDistanceFunction distanceFunction`  
  _final_
- `int dx`
- `int dy`

#### Methods / Constructors

- **method** `public BorderDistanceFunction(CellDistanceFunction distanceFunction, @Nonnull PointEvaluator borderEvaluator, IDoubleCondition density)`
- **method** `void collect(int originalSeed, int seed, int minX, int minY, int maxX, int maxY, ResultBuffer.Bounds2d bounds, T ctx, PointConsumer<T> collector, PointEvaluator pointEvaluator)`
- **ctor** `collect(originalSeed, seed, minX, minY, maxX, maxY, bounds, ctx, collector, pointEvaluator)`
- **method** `void evalPoint(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `void evalPoint(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, cx, cy, buffer, this.borderEvaluator)`
- **method** `void evalPoint2(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `for(int cy = cellY - dy; cy <= cellY + dy; cy++)`
- **ctor** `for(int cx = cellX - dx; cx <= cellX + dx; cx++)`
- **method** `int getCellX(double x, double y)`  
  _public_
- **ctor** `getCellX(x, y)`
- **method** `int getCellY(double x, double y)`  
  _public_
- **ctor** `getCellY(x, y)`
- **ctor** `getDensityCondition(density)`
- **method** `double invScale(double value)`  
  _public_
- **ctor** `invScale(value)`
- **method** `void nearest2D(int seed, double x, double y, int cellX, int cellY, @Nonnull ResultBuffer.ResultBuffer2d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `nearest2D(seed, x, y, cellX, cellY, buffer, this.cellEvaluator)`
- **method** `void nearest3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `double scale(double value)`  
  _public_
- **ctor** `scale(value)`
- **method** `String toString()`  
  _public_
- **ctor** `transition2D(seed, x, y, cellX, cellY, buffer, pointEvaluator)`
- **method** `void transition2D(int seed, double x, double y, int cellX, int cellY, @Nonnull ResultBuffer.ResultBuffer2d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `void transition3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`

