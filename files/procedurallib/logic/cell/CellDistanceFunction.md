# procedurallib/logic/cell/CellDistanceFunction.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/cell/CellDistanceFunction.java`

## Types

### interface `CellDistanceFunction`

```java
public interface CellDistanceFunction
```

#### Fields

- `return value`
- `return value`

#### Methods / Constructors

- **method** `void collect(int paramInt1, int paramInt2, int paramInt3, int paramInt4, int paramInt5, int paramInt6, ResultBuffer.Bounds2d paramBounds2d, T paramT, PointConsumer<T> paramPointConsumer, PointEvaluator paramPointEvaluator)`
- **method** `void evalPoint(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, ResultBuffer.ResultBuffer2d paramResultBuffer2d, PointEvaluator paramPointEvaluator)`
- **method** `void evalPoint(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, ResultBuffer.ResultBuffer3d paramResultBuffer3d, PointEvaluator paramPointEvaluator)`
- **method** `void evalPoint2(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, ResultBuffer.ResultBuffer2d paramResultBuffer2d, PointEvaluator paramPointEvaluator)`
- **method** `void evalPoint2(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, ResultBuffer.ResultBuffer3d paramResultBuffer3d, PointEvaluator paramPointEvaluator)`
- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(x)`
- **ctor** `floor(y)`
- **ctor** `floor(z)`
- **method** `int getCellX(double x, double y)`  
  _default_
- **method** `int getCellX(double x, double y, double z)`  
  _default_
- **method** `int getCellY(double x, double y)`  
  _default_
- **method** `int getCellY(double x, double y, double z)`  
  _default_
- **method** `int getCellZ(double x, double y, double z)`  
  _default_
- **method** `double invScale(double value)`  
  _default_
- **method** `void nearest2D(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, ResultBuffer.ResultBuffer2d paramResultBuffer2d, PointEvaluator paramPointEvaluator)`
- **method** `void nearest3D(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, ResultBuffer.ResultBuffer3d paramResultBuffer3d, PointEvaluator paramPointEvaluator)`
- **method** `double scale(double value)`  
  _default_
- **method** `void transition2D(int paramInt1, double paramDouble1, double paramDouble2, int paramInt2, int paramInt3, ResultBuffer.ResultBuffer2d paramResultBuffer2d, PointEvaluator paramPointEvaluator)`
- **method** `void transition3D(int paramInt1, double paramDouble1, double paramDouble2, double paramDouble3, int paramInt2, int paramInt3, int paramInt4, ResultBuffer.ResultBuffer3d paramResultBuffer3d, PointEvaluator paramPointEvaluator)`

