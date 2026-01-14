# procedurallib/logic/cell/evaluator/DensityPointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/DensityPointEvaluator.java`

## Types

### class `DensityPointEvaluator`

```java
public class DensityPointEvaluator implements PointEvaluator /* */
```

#### Fields

- `IIntCondition density`  
  _final_
- `PointEvaluator pointEvaluator`  
  _final_
- `> true`

#### Methods / Constructors

- **method** `void collectPoint(int cellHash, int cellX, int cellY, double x, double y, T t, @Nonnull PointConsumer<T> consumer)`
- **ctor** `collectPoint(cellHash, cellX, cellY, x, y, t, consumer)`
- **method** `public DensityPointEvaluator(PointEvaluator pointEvaluator, IDoubleCondition density)`
- **method** `public DensityPointEvaluator(PointEvaluator pointEvaluator, IIntCondition density)`
- **method** `void evalPoint(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **ctor** `evalPoint(seed, x, y, cellHash, cellX, cellY, cellPointX, cellPointY, buffer)`
- **method** `void evalPoint(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **ctor** `evalPoint(seed, x, y, z, cellHash, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, buffer)`
- **method** `void evalPoint2(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, cellHash, cellX, cellY, cellPointX, cellPointY, buffer)`
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **ctor** `evalPoint2(seed, x, y, z, cellHash, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, buffer)`
- **method** `IIntCondition getDensityCondition(@Nullable IDoubleCondition threshold)`  
  _static_
- **method** `CellJitter getJitter()`  
  _public_
- **ctor** `getJitter()`
- **ctor** `if(threshold == null)`
- **ctor** `random(seed, -1694747730L)`
- **method** `double randomDensityCondition(int seed)`  
  _static_
- **method** `String toString()`  
  _public_

