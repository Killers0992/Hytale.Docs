# procedurallib/json/DistanceNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/DistanceNoiseJsonLoader.java`

## Types

### class `DistanceNoiseJsonLoader`

```java
public class DistanceNoiseJsonLoader extends SeedResource> /* */ extends JsonLoader<K, NoiseFunction> /* */
```

#### Fields

- `CellDistanceFunction cellDistanceFunction`
- `DistanceNoise.Distance2Mode DEFAULT_DISTANCE_2_MODE`  
  _final_
- `MeasurementMode DEFAULT_MEASUREMENT`  
  _final_
- `DistanceNoise.Distance2Function distance2Function`
- `DistanceNoise.Distance2Mode distance2Mode`
- `String KEY_DISTANCE_2_MODE`  
  _final_
- `String KEY_MEASUREMENT`  
  _final_
- `MeasurementMode measurementMode`
- `PointEvaluator pointEvaluator`
- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `public DistanceNoiseJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `getFunction()`
- **method** `NoiseFunction load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadCellDistanceFunction()`
- **method** `CellDistanceFunction loadCellDistanceFunction()`  
  _protected_
- **ctor** `loadDistance2Function()`
- **method** `DistanceNoise.Distance2Function loadDistance2Function()`  
  _protected_
- **method** `public LoadedDistanceNoise(CellDistanceFunction cellDistanceFunction, PointEvaluator pointEvaluator, DistanceNoise.Distance2Function distance2Function, SeedResource seedResource)`
- **ctor** `loadMeasurementMode()`
- **method** `MeasurementMode loadMeasurementMode()`  
  _protected_
- **ctor** `loadPointEvaluator()`
- **method** `PointEvaluator loadPointEvaluator()`  
  _protected_
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **method** `ResultBuffer.ResultBuffer3d localBuffer3d()`  
  _protected_
- **ctor** `localBuffer3d()`
- **ctor** `super(cellDistanceFunction, pointEvaluator, distance2Function)`

### class `LoadedDistanceNoise`

```java
static class LoadedDistanceNoise extends DistanceNoise /* */
```

#### Fields

- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `public LoadedDistanceNoise(CellDistanceFunction cellDistanceFunction, PointEvaluator pointEvaluator, DistanceNoise.Distance2Function distance2Function, SeedResource seedResource)`
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **method** `ResultBuffer.ResultBuffer3d localBuffer3d()`  
  _protected_
- **ctor** `localBuffer3d()`
- **ctor** `super(cellDistanceFunction, pointEvaluator, distance2Function)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `DistanceNoise.Distance2Mode DEFAULT_DISTANCE_2_MODE`  
  _final_
- `MeasurementMode DEFAULT_MEASUREMENT`  
  _final_
- `String KEY_DISTANCE_2_MODE`  
  _final_
- `String KEY_MEASUREMENT`  
  _final_

