# procedurallib/logic/cell/evaluator/PointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/PointEvaluator.java`

## Types

### interface `PointEvaluator`

```java
public interface PointEvaluator
```

#### Fields

- `PointEvaluator pointEvaluator`
- `return pointEvaluator`

#### Methods / Constructors

- **ctor** `accept(cellCentreX, cellCentreY, ctx)`
- **method** `void collectPoint(int cellHash, int cellX, int cellY, double cellCentreX, double cellCentreY, T ctx, @Nonnull PointConsumer<T> consumer)`
- **method** `new DensityPointEvaluator(pointEvaluator, density)`
- **method** `new DistancePointEvaluator(distanceFunction, distanceMod)`
- **method** `void evalPoint(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, int paramInt4, double paramDouble3, double paramDouble4, ResultBuffer.ResultBuffer2d paramResultBuffer2d)`
- **method** `void evalPoint(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, int paramInt5, double paramDouble4, double paramDouble5, double paramDouble6, ResultBuffer.ResultBuffer3d paramResultBuffer3d)`
- **method** `void evalPoint2(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, int paramInt4, double paramDouble3, double paramDouble4, ResultBuffer.ResultBuffer2d paramResultBuffer2d)`
- **method** `void evalPoint2(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, int paramInt5, double paramDouble4, double paramDouble5, double paramDouble6, ResultBuffer.ResultBuffer3d paramResultBuffer3d)`
- **method** `CellJitter getJitter()`  
  _default_
- **method** `new JitterPointEvaluator(pointEvaluator, jitter)`
- **method** `PointEvaluator of(PointDistanceFunction distanceFunction, @Nullable IDoubleCondition density, @Nullable IDoubleRange distanceMod, CellJitter jitter)`  
  _static_
- **method** `return of(distanceFunction, density, distanceMod, 0, SkipCellPointEvaluator.DEFAULT_MODE, jitter)`
- **method** `PointEvaluator of(PointDistanceFunction distanceFunction, @Nullable IDoubleCondition density, @Nullable IDoubleRange distanceMod, int skipCount, @Nonnull SkipCellPointEvaluator.Mode skipMode, CellJitter jitter)`  
  _static_
- **ctor** `of(distanceFunction)`
- **method** `new SkipCellPointEvaluator(pointEvaluator, skipMode, skipCount)`

