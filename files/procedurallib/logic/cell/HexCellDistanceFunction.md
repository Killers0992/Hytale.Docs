# procedurallib/logic/cell/HexCellDistanceFunction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/HexCellDistanceFunction.java`

## Types

### class `HexCellDistanceFunction`

```java
public class HexCellDistanceFunction implements CellDistanceFunction
```

#### Fields

- `int BIT_NOISE1`  
  _final_
- `int BIT_NOISE2`  
  _final_
- `int BIT_NOISE3`  
  _final_
- `int cellHash`
- `int cellHash`
- `int cellHash`
- `int cx`
- `int cy`
- `HexCellDistanceFunction DISTANCE_FUNCTION`  
  _final_
- `int dx`
- `int dy`
- `int hash`
- `return hash`
- `int HASH0`  
  _final_
- `int height`
- `DoubleArray.Double2[] HEX_CELL_2D`  
  _final_
- `double hx`
- `double hx`
- `double hx`
- `double hy`
- `double hy`
- `double hy`
- `CellJitter jitter`
- `CellJitter jitter`
- `CellJitter jitter`
- `CellJitter jitter`
- `double NORMALIZATION`  
  _final_
- `CellPointFunction POINT_FUNCTION`  
  _final_
- `double px`
- `double px`
- `double px`
- `double py`
- `double py`
- `double py`
- `double SCALE`  
  _final_
- `int startX`
- `DoubleArray.Double2 vec`
- `DoubleArray.Double2 vec`
- `DoubleArray.Double2 vec`
- `int width`
- `double X_TO_GRID_X`  
  _final_
- `double X_TO_HEX_X`  
  _final_
- `double Y_TO_GRID_X`  
  _final_
- `double Y_TO_GRID_Y`  
  _final_
- `double Y_TO_HEX_X`  
  _final_
- `double Y_TO_HEX_Y`  
  _final_

#### Methods / Constructors

- **method** `void collect(int originalSeed, int seed, int minX, int minY, int maxX, int maxY, @Nonnull ResultBuffer.Bounds2d bounds, T ctx, @Nonnull PointConsumer<T> collector, @Nonnull PointEvaluator pointEvaluator)`
- **ctor** `collectPoint(cellHash, cx, cy, hx, hy, ctx, collector)`
- **ctor** `evalPoint(seed, x, y, cellX - 1, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 0, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 1, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX - 1, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 0, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 1, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX - 1, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 0, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint(seed, x, y, cellX + 1, cellY + 1, buffer, pointEvaluator)`
- **method** `void evalPoint(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint(seed, x, y, cellHash, cellX, cellY, hx, hy, buffer)`
- **method** `void evalPoint(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, cellX - 1, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 0, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 1, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 1, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 0, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 1, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 1, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 0, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 1, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 2, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 2, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 2, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 2, cellY + 0, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 2, cellY - 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 2, cellY + 1, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 1, cellY - 2, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 0, cellY - 2, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 1, cellY - 2, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX - 1, cellY + 2, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 0, cellY + 2, buffer, pointEvaluator)`
- **ctor** `evalPoint2(seed, x, y, cellX + 1, cellY + 2, buffer, pointEvaluator)`
- **method** `void evalPoint2(int seed, double x, double y, int cellX, int cellY, ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, cellHash, cellX, cellY, hx, hy, buffer)`
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **ctor** `fastRound(X_TO_GRID_X * x + -0.3333333333333333D * y)`
- **ctor** `fastRound(0.6666666666666666D * y)`
- **ctor** `for(int dy = 0; dy <= height; dy++)`
- **ctor** `for(int dx = 0; dx <= width; dx++)`
- **method** `int getCellX(double x, double y)`  
  _public_
- **method** `int getCellY(double x, double y)`  
  _public_
- **method** `int getHash(int seed, int cellX, int cellY)`  
  _public_
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cellX, cellY)`
- **ctor** `getHash(seed, cx, cy)`
- **method** `int getHash(int seed, int x, int y)`  
  _static_
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **ctor** `getJitter()`
- **method** `DoubleArray.Double2 getOffsets(int hash)`  
  _public_
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cellX, vec)`
- **ctor** `getPointX(cx, vec)`
- **ctor** `getPointY(cellY, vec)`
- **ctor** `getPointY(cellY, vec)`
- **ctor** `getPointY(cy, vec)`
- **method** `double getX(double x, double y)`  
  _public_
- **method** `double getY(double x, double y)`  
  _public_
- **ctor** `hash(seed, x, y)`
- **method** `int hash(int seed, int x, int y)`  
  _static_
- **method** `new HexCellDistanceFunction()`
- **method** `double invScale(double value)`  
  _public_
- **method** `void nearest2D(int seed, double x, double y, int cellX, int cellY, @Nonnull ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **method** `void nearest3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `double normalize(double value)`  
  _public_
- **method** `double scale(double value)`  
  _public_
- **method** `double scale(double value)`  
  _public_
- **ctor** `sqrt(3.0D)`
- **ctor** `toArray(x$0 -> new DoubleArray.Double2[x$0])`
- **method** `return toGridX(x, y)`
- **method** `int toGridX(double x, double y)`  
  _static_
- **method** `return toGridY(x, y)`
- **method** `int toGridY(double x, double y)`  
  _static_
- **ctor** `toHexX(x, y)`
- **ctor** `toHexX(px, py)`
- **ctor** `toHexX(px, py)`
- **ctor** `toHexX(px, py)`
- **method** `double toHexX(double hx, double hy)`  
  _static_
- **ctor** `toHexY(x, y)`
- **ctor** `toHexY(px, py)`
- **ctor** `toHexY(px, py)`
- **ctor** `toHexY(px, py)`
- **method** `double toHexY(double hx, double hy)`  
  _static_
- **method** `String toString()`  
  _public_
- **method** `void transition2D(int seed, double x, double y, int cellX, int cellY, @Nonnull ResultBuffer.ResultBuffer2d buffer, @Nonnull PointEvaluator pointEvaluator)`  
  _public_
- **method** `void transition3D(int seed, double x, double y, double z, int cellX, int cellY, int cellZ, ResultBuffer.ResultBuffer3d buffer, PointEvaluator pointEvaluator)`  
  _public_
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`

### class `SquirrelHash`

```java
static class SquirrelHash
```

#### Fields

- `int BIT_NOISE1`  
  _final_
- `int BIT_NOISE2`  
  _final_
- `int BIT_NOISE3`  
  _final_
- `int hash`
- `return hash`
- `int HASH0`  
  _final_

#### Methods / Constructors

- **method** `int hash(int seed, int x, int y)`  
  _static_

