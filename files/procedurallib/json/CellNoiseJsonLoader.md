# procedurallib/json/CellNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/CellNoiseJsonLoader.java`

## Types

### class `CellNoiseJsonLoader`

```java
public class CellNoiseJsonLoader extends SeedResource> /* */ extends JsonLoader<K, NoiseFunction> /* */
```

#### Fields

- `CellDistanceFunction cellDistanceFunction`
- `CellNoise.CellFunction cellFunction`
- `CellNoise.CellMode cellMode`
- `CellNoise.CellMode DEFAULT_CELL_MODE`  
  _final_
- `CellType DEFAULT_CELL_TYPE`  
  _final_
- `double DEFAULT_DENSITY_LOWER`  
  _final_
- `double DEFAULT_DENSITY_UPPER`  
  _final_
- `DistanceCalculationMode DEFAULT_DISTANCE_MODE`  
  _final_
- `double DEFAULT_DISTANCE_RANGE`  
  _final_
- `double DEFAULT_JITTER`  
  _final_
- `String KEY_CELL_MODE`  
  _final_
- `String KEY_CELL_TYPE`  
  _final_
- `String KEY_DENSITY`  
  _final_
- `String KEY_DISTANCE_MODE`  
  _final_
- `String KEY_DISTANCE_RANGE`  
  _final_
- `String KEY_JITTER`  
  _final_
- `String KEY_JITTER_X`  
  _final_
- `String KEY_JITTER_Y`  
  _final_
- `String KEY_JITTER_Z`  
  _final_
- `String KEY_NOISE_LOOKUP`  
  _final_
- `String KEY_SKIP_CELLS`  
  _final_
- `String KEY_SKIP_MODE`  
  _final_
- `NoiseProperty noiseLookup`
- `NoiseProperty noiseProperty`
- `return noiseProperty`
- `PointEvaluator pointEvaluator`
- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `public CellNoiseJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `getFunction()`
- **method** `NoiseFunction load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadCellDistanceFunction()`
- **method** `CellDistanceFunction loadCellDistanceFunction()`  
  _protected_
- **ctor** `loadCellFunction()`
- **method** `CellNoise.CellFunction loadCellFunction()`  
  _protected_
- **method** `public LoadedCellNoise(CellDistanceFunction cellDistanceFunction, PointEvaluator pointEvaluator, CellNoise.CellFunction cellFunction, @Nullable NoiseProperty noiseLookup, SeedResource seedResource)`
- **ctor** `loadNoiseLookup()`
- **method** `NoiseProperty loadNoiseLookup()`  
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
- **ctor** `super(cellDistanceFunction, pointEvaluator, cellFunction, noiseLookup)`

### class `LoadedCellNoise`

```java
static class LoadedCellNoise extends CellNoise /* */
```

#### Fields

- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `public LoadedCellNoise(CellDistanceFunction cellDistanceFunction, PointEvaluator pointEvaluator, CellNoise.CellFunction cellFunction, @Nullable NoiseProperty noiseLookup, SeedResource seedResource)`
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **method** `ResultBuffer.ResultBuffer3d localBuffer3d()`  
  _protected_
- **ctor** `localBuffer3d()`
- **ctor** `super(cellDistanceFunction, pointEvaluator, cellFunction, noiseLookup)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `CellNoise.CellMode DEFAULT_CELL_MODE`  
  _final_
- `CellType DEFAULT_CELL_TYPE`  
  _final_
- `double DEFAULT_DENSITY_LOWER`  
  _final_
- `double DEFAULT_DENSITY_UPPER`  
  _final_
- `DistanceCalculationMode DEFAULT_DISTANCE_MODE`  
  _final_
- `double DEFAULT_DISTANCE_RANGE`  
  _final_
- `double DEFAULT_JITTER`  
  _final_
- `String KEY_CELL_MODE`  
  _final_
- `String KEY_CELL_TYPE`  
  _final_
- `String KEY_DENSITY`  
  _final_
- `String KEY_DISTANCE_MODE`  
  _final_
- `String KEY_DISTANCE_RANGE`  
  _final_
- `String KEY_JITTER`  
  _final_
- `String KEY_JITTER_X`  
  _final_
- `String KEY_JITTER_Y`  
  _final_
- `String KEY_JITTER_Z`  
  _final_
- `String KEY_NOISE_LOOKUP`  
  _final_
- `String KEY_SKIP_CELLS`  
  _final_
- `String KEY_SKIP_MODE`  
  _final_

