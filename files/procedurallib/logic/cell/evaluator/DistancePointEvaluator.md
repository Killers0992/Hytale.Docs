# procedurallib/logic/cell/evaluator/DistancePointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/DistancePointEvaluator.java`

## Types

### class `DistancePointEvaluator`

```java
public class DistancePointEvaluator implements PointEvaluator /* */
```

#### Fields

- `double distance`
- `double distance`
- `double distance`
- `double distance`
- `PointDistanceFunction distanceFunction`  
  _final_
- `ISeedDoubleRange distanceMod`  
  _final_

#### Methods / Constructors

- **ctor** `distance2D(seed, cellX, cellY, cellPointX, cellPointY, cellPointX - x, cellPointY - y)`
- **ctor** `distance2D(seed, cellX, cellY, cellPointX, cellPointY, cellPointX - x, cellPointY - y)`
- **ctor** `distance3D(seed, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, cellPointX - x, cellPointY - y, cellPointZ - z)`
- **ctor** `distance3D(seed, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, cellPointX - x, cellPointY - y, cellPointZ - z)`
- **method** `public DistancePointEvaluator(PointDistanceFunction distanceFunction, IDoubleRange distanceMod)`
- **method** `public DistancePointEvaluator(PointDistanceFunction distanceFunction, ISeedDoubleRange distanceMod)`
- **method** `void evalPoint(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, @Nonnull ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, @Nonnull ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **method** `ISeedDoubleRange getDistanceModifier(@Nullable IDoubleRange range)`  
  _static_
- **ctor** `getValue(cellHash, distance)`
- **ctor** `getValue(cellHash, distance)`
- **ctor** `getValue(cellHash, distance)`
- **ctor** `getValue(cellHash, distance)`
- **ctor** `random(seed, 1495661265L)`
- **method** `double randomDistanceModification(int seed)`  
  _static_
- **ctor** `register(cellHash, cellX, cellY, distance, cellPointX, cellPointY)`
- **ctor** `register(cellHash, cellX, cellY, cellZ, distance, cellPointX, cellPointY, cellPointZ)`
- **ctor** `register2(cellHash, cellX, cellY, distance, cellPointX, cellPointY)`
- **ctor** `register2(cellHash, cellX, cellY, cellZ, distance, cellPointX, cellPointY, cellPointZ)`
- **method** `String toString()`  
  _public_

