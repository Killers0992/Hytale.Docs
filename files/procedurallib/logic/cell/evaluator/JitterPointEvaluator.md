# procedurallib/logic/cell/evaluator/JitterPointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/JitterPointEvaluator.java`

## Types

### class `JitterPointEvaluator`

```java
public class JitterPointEvaluator implements PointEvaluator
```

#### Fields

- `CellJitter jitter`  
  _final_
- `PointEvaluator pointEvaluator`  
  _final_

#### Methods / Constructors

- **method** `void collectPoint(int cellHash, int cellX, int cellY, double cellCentreX, double cellCentreY, T ctx, @Nonnull PointConsumer<T> consumer)`
- **ctor** `collectPoint(cellHash, cellX, cellY, cellCentreX, cellCentreY, ctx, consumer)`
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
- **method** `CellJitter getJitter()`  
  _public_
- **method** `public JitterPointEvaluator(PointEvaluator pointEvaluator, CellJitter jitter)`
- **method** `String toString()`  
  _public_

