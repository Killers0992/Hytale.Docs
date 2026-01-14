# server/worldgen/climate/ClimateNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/climate/ClimateNoise.java`

## Types

### class `ClimateNoise`

```java
public class ClimateNoise
```

#### Fields

- `double BEACH_SIZE_DEFAULT`  
  _final_
- `double beachSize`  
  _final_
- `double c`
- `NoiseProperty continent`  
  _final_
- `double continent`  
  _public_
- `PointEvaluator evaluator`  
  _final_
- `double fade`  
  _public_
- `int flags`
- `int flags`
- `return flags`
- `Grid grid`  
  _final_
- `CellDistanceFunction grid`  
  _final_
- `double i`
- `int id`
- `int index`
- `NoiseProperty intensity`  
  _final_
- `double intensity`  
  _public_
- `double invScale`  
  _transient_
- `boolean isIsland`
- `double island`  
  _final_
- `boolean isLand`
- `double ISLAND_DEFAULT`  
  _final_
- `double islandShallowOceanOuter`  
  _transient_
- `double islandShoreInner`  
  _transient_
- `boolean isOcean`
- `boolean isShore`
- `double land`  
  _final_
- `double LAND_DEFAULT`  
  _final_
- `double landShallowOceanOuter`  
  _transient_
- `double landShoreInner`  
  _transient_
- `ResultBuffer.ResultBuffer2d pos`  
  _final_
- `double scale`  
  _final_
- `int seedOffset`  
  _final_
- `double SHALLOW_OCEAN_SIZE_DEFAULT`  
  _final_
- `double shallowOceanSize`  
  _final_
- `double t`
- `NoiseProperty temperature`  
  _final_
- `double temperature`  
  _public_
- `Thresholds thresholds`  
  _final_

#### Methods / Constructors

- **method** `public ClimateNoise(@Nonnull Grid grid, @Nonnull NoiseProperty continent, @Nonnull NoiseProperty temperature, @Nonnull NoiseProperty intensity, @Nonnull Thresholds thresholds)`
- **ctor** `eval(seed, x, y, buffer.pos)`
- **method** `void eval(int seed, double x, double y, ResultBuffer.ResultBuffer2d buffer)`  
  _public_
- **method** `int generate(int seed, double x, double y, @Nonnull Buffer buffer, @Nonnull ClimateGraph climate)`  
  _public_
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, buffer.pos.x, buffer.pos.y)`
- **ctor** `get(seed, buffer.pos.x, buffer.pos.y)`
- **ctor** `getContinentFlags(c, this.thresholds)`
- **method** `int getContinentFlags(double value, @Nonnull Thresholds thresholds)`  
  _static_
- **ctor** `getFade(index)`
- **ctor** `getId(index)`
- **method** `public Grid(int seedOffset, double scale, @Nonnull CellDistanceFunction grid, @Nonnull PointEvaluator evaluator)`
- **ctor** `indexOf(t, i)`
- **ctor** `ResultBuffer2d()`
- **method** `public Thresholds(double land, double island, double beach, double shore)`

### class `Buffer`

```java
static class Buffer
```

#### Fields

- `double continent`  
  _public_
- `double fade`  
  _public_
- `double intensity`  
  _public_
- `ResultBuffer.ResultBuffer2d pos`  
  _final_
- `double temperature`  
  _public_

#### Methods / Constructors

- **ctor** `ResultBuffer2d()`

### class `Grid`

```java
static class Grid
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

### class `Thresholds`

```java
static class Thresholds
```

#### Fields

- `double BEACH_SIZE_DEFAULT`  
  _final_
- `double beachSize`  
  _final_
- `double island`  
  _final_
- `double ISLAND_DEFAULT`  
  _final_
- `double islandShallowOceanOuter`  
  _transient_
- `double islandShoreInner`  
  _transient_
- `double land`  
  _final_
- `double LAND_DEFAULT`  
  _final_
- `double landShallowOceanOuter`  
  _transient_
- `double landShoreInner`  
  _transient_
- `double SHALLOW_OCEAN_SIZE_DEFAULT`  
  _final_
- `double shallowOceanSize`  
  _final_

#### Methods / Constructors

- **method** `public Thresholds(double land, double island, double beach, double shore)`

