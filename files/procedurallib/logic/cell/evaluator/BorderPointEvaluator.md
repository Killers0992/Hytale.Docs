# procedurallib/logic/cell/evaluator/BorderPointEvaluator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/evaluator/BorderPointEvaluator.java`

## Types

### class `BorderPointEvaluator`

```java
public class BorderPointEvaluator implements PointEvaluator
```

#### Fields

- `double ax`
- `double ay`
- `double bx`
- `double by`
- `double distance`
- `double distance`
- `BorderPointEvaluator INSTANCE`  
  _final_
- `double normX`
- `double normY`

#### Methods / Constructors

- **method** `new BorderPointEvaluator()`
- **ctor** `distanceToInfLineSq(x, y, ax, ay, bx, by)`
- **method** `void evalPoint(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, int cellHash, int cellX, int cellY, double cellPointX, double cellPointY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `void evalPoint2(int seed, double x, double y, double z, int cellHash, int cellX, int cellY, int cellZ, double cellPointX, double cellPointY, double cellPointZ, ResultBuffer.ResultBuffer3d buffer)`  
  _public_
- **ctor** `getBorderDistance(x, y, buffer.x2, buffer.y2, cellPointX, cellPointY)`
- **ctor** `getBorderDistance(x, y, buffer.x2, buffer.y2, cellPointX, cellPointY)`
- **method** `double getBorderDistance(double x, double y, double originX, double originY, double cellPointX, double cellPointY)`  
  _static_
- **ctor** `if(distance < buffer.distance)`
- **ctor** `if(distance < buffer.distance)`
- **method** `else if(distance < buffer.distance2)`
- **method** `boolean isOrigin(int cellX, int cellY, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _static_
- **ctor** `return(cellX == buffer.ix2 && cellY == buffer.iy2)`
- **method** `String toString()`  
  _public_
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`

