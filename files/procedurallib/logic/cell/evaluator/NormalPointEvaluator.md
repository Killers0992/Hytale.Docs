# procedurallib/logic/cell/evaluator/NormalPointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/NormalPointEvaluator.java`

## Types

### class `NormalPointEvaluator`

```java
public class NormalPointEvaluator implements PointEvaluator /* */
```

#### Fields

- `double distance`
- `double distance`
- `double distance`
- `double distance`
- `PointDistanceFunction distanceFunction`  
  _final_
- `PointEvaluator EUCLIDEAN`  
  _final_
- `PointEvaluator MANHATTAN`  
  _final_
- `PointEvaluator MAX`  
  _final_
- `DistanceCalculationMode mode`
- `PointEvaluator NATURAL`  
  _final_

#### Methods / Constructors

- **ctor** `distance2D(seed, cellX, cellY, cellPointX, cellPointY, cellPointX - x, cellPointY - y)`
- **ctor** `distance2D(seed, cellX, cellY, cellPointX, cellPointY, cellPointX - x, cellPointY - y)`
- **ctor** `distance3D(seed, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, cellPointX - x, cellPointY - y, cellPointZ - z)`
- **ctor** `distance3D(seed, cellX, cellY, cellZ, cellPointX, cellPointY, cellPointZ, cellPointX - x, cellPointY - y, cellPointZ - z)`
- **method** `void evalPoint(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, @Nonnull ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, @Nonnull ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **ctor** `from(distanceFunction)`
- **method** `new MatchException(null, null)`
- **method** `public NormalPointEvaluator(PointDistanceFunction distanceFunction)`
- **method** `new NormalPointEvaluator(distanceFunction)`
- **method** `PointEvaluator of(PointDistanceFunction distanceFunction)`  
  _static_
- **ctor** `register(cellHash, cellX, cellY, distance, cellPointX, cellPointY)`
- **ctor** `register(cellHash, cellX, cellY, cellZ, distance, cellPointX, cellPointY, cellPointZ)`
- **ctor** `register2(cellHash, cellX, cellY, distance, cellPointX, cellPointY)`
- **ctor** `register2(cellHash, cellX, cellY, cellZ, distance, cellPointX, cellPointY, cellPointZ)`
- **ctor** `switch(mode)`
- **method** `String toString()`  
  _public_

