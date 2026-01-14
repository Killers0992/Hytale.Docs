# procedurallib/json/PointEvaluatorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/PointEvaluatorJsonLoader.java`

## Types

### class `PointEvaluatorJsonLoader`

```java
public class PointEvaluatorJsonLoader extends SeedResource> /* */
```

#### Fields

- `DistanceCalculationMode distanceCalculationMode`
- `CellJitter jitter`
- `MeasurementMode measurementMode`  
  _final_
- `String name`
- `return null`
- `return null`
- `PointDistanceFunction pointDistanceFunction`  
  _final_
- `BorderPointEvaluator pointEvaluator`
- `IDoubleThreshold threshold`

#### Methods / Constructors

- **method** `new DoubleThresholdCondition(threshold)`
- **ctor** `getFunction()`
- **ctor** `intValue()`
- **method** `PointEvaluator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadBorderPointEvaluator()`
- **method** `PointEvaluator loadBorderPointEvaluator()`  
  _public_
- **method** `PointEvaluator loadCentrePointEvaluator()`  
  _public_
- **method** `IDoubleCondition loadDensity()`  
  _public_
- **method** `IDoubleRange loadDistanceRange()`  
  _public_
- **ctor** `loadJitter()`
- **method** `PointDistanceFunction loadPointDistanceFunction()`  
  _public_
- **method** `int loadSkipCount()`  
  _public_
- **method** `SkipCellPointEvaluator.Mode loadSkipMode()`  
  _public_
- **method** `new MatchException(null, null)`
- **method** `public PointEvaluatorJsonLoader(@Nonnull SeedString<T> seed, Path dataFolder, JsonElement json)`
- **method** `public PointEvaluatorJsonLoader(@Nonnull SeedString<T> seed, Path dataFolder, JsonElement json, @Nullable PointDistanceFunction pointDistanceFunction)`
- **method** `public PointEvaluatorJsonLoader(@Nonnull SeedString<T> seed, Path dataFolder, JsonElement json, @Nonnull MeasurementMode measurementMode, @Nullable PointDistanceFunction pointDistanceFunction)`
- **ctor** `switch(this.measurementMode)`
- **ctor** `this(seed, dataFolder, json, MeasurementMode.CENTRE_DISTANCE, pointDistanceFunction)`
- **ctor** `valueOf(name)`

