# procedurallib/logic/cell/GridCellDistanceFunction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/GridCellDistanceFunction.java`

## Types

### class `GridCellDistanceFunction`

```java
public class GridCellDistanceFunction implements CellDistanceFunction /* */
```

#### Fields

- `int cellHash`
- `int cellHash`
- `int cellHash`
- `int cellHash`
- `int cellHash`
- `int cx`
- `int cx`
- `int cx`
- `int cx`
- `int cx`
- `int cy`
- `int cy`
- `int cy`
- `int cy`
- `int cy`
- `int cz`
- `int cz`
- `GridCellDistanceFunction DISTANCE_FUNCTION`  
  _final_
- `CellJitter jitter`
- `CellJitter jitter`
- `CellJitter jitter`
- `CellJitter jitter`
- `CellJitter jitter`
- `CellPointFunction POINT_FUNCTION`  
  _final_
- `double px`
- `double px`
- `double px`
- `double px`
- `double px`
- `double py`
- `double py`
- `double py`
- `double py`
- `double py`
- `double pz`
- `double pz`
- `DoubleArray.Double2 vec`
- `DoubleArray.Double3 vec`
- `DoubleArray.Double2 vec`
- `DoubleArray.Double3 vec`
- `DoubleArray.Double2 vec`
- `return x`
- `return y`

#### Methods / Constructors

- **method** `void collect(int originalSeed, int seed, int minX, int minY, int maxX, int maxY, ResultBuffer.Bounds2d bounds, T ctx, @Nonnull PointConsumer<T> collector, @Nonnull PointEvaluator pointEvaluator)`
- **ctor** `collectPoint(cellHash, cx, cy, px, py, ctx, collector)`
- **ctor** `evalPoint(seed, x, y, cx, cy, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, z, cx, cy, cz, buffer, pointEvaluator)`
- **method** `void evalPoint(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint(seed, x, y, cellHash, cellX, cellY, px, py, buffer)`
- **method** `void evalPoint(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint(seed, x, y, z, cellHash, cellX, cellY, cellZ, px, py, pz, buffer)`
- **ctor** `evalPoint2(seed, x, y, cx, cy, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, z, cx, cy, cz, buffer, pointEvaluator)`
- **method** `void evalPoint2(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, cellHash, cellX, cellY, px, py, buffer)`
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, z, cellHash, cellX, cellY, cellZ, px, py, pz, buffer)`
- **ctor** `for(int cy = cellY - 1; cy <= cellY + 1; cy++)`
- **ctor** `for(int cx = cellX - 1; cx <= cellX + 1; cx++)`
- **ctor** `for(int cx = cellX - 1; cx <= cellX + 1; cx++)`
- **ctor** `for(int cy = cellY - 1; cy <= cellY + 1; cy++)`
- **ctor** `for(int cz = cellZ - 1; cz <= cellZ + 1; cz++)`
- **ctor** `for(int cy = cellY - 1; cy <= cellY + 1; cy++)`
- **ctor** `for(int cx = cellX - 1; cx <= cellX + 1; cx++)`
- **ctor** `for(int cx = cellX - 1; cx <= cellX + 1; cx++)`
- **ctor** `for(int cy = cellY - 1; cy <= cellY + 1; cy++)`
- **ctor** `for(int cz = cellZ - 1; cz <= cellZ + 1; cz++)`
- **ctor** `for(int cy = minY; cy <= maxY; cy++)`
- **ctor** `for(int cx = minX; cx <= maxX; cx++)`
- **method** `int getHash(int seed, int cellX, int cellY)`  
  _public_
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cx, cy)`
- **method** `int getHash(int seed, int cellX, int cellY)`  
  _static_
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **method** `DoubleArray.Double2 getOffsets(int hash)`  
  _public_
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cx, vec)`
- **ctor** `getPointY(cellY, vec)`
- **ctor** `getPointY(cellX, vec)`
- **ctor** `getPointY(cellY, vec)`
- **ctor** `getPointY(cellX, vec)`
- **ctor** `getPointY(cy, vec)`
- **ctor** `getPointZ(cellX, vec)`
- **ctor** `getPointZ(cellX, vec)`
- **method** `double getX(double x, double y)`  
  _public_
- **method** `double getY(double x, double y)`  
  _public_
- **method** `new GridCellDistanceFunction()`
- **method** `void nearest2D(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **method** `void nearest3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `rehash(seed, cellX, cellY)`
- **method** `String toString()`  
  _public_
- **method** `void transition2D(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **method** `void transition3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_

