# server/worldgen/climate/ClimateNoise$Grid.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateNoise$Grid.java`

## Types

### class `Grid`

```java
public class Grid
```

#### Fields

- `PointEvaluator evaluator`  
  _final_
- `CellDistanceFunction grid`  
  _final_
- `double invScale`  
  _transient_
- `double scale`  
  _final_
- `int seedOffset`  
  _final_

#### Methods / Constructors

- **method** `void eval(int seed, double x, double y, ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `public Grid(int seedOffset, double scale, @Nonnull CellDistanceFunction grid, @Nonnull PointEvaluator evaluator)`

