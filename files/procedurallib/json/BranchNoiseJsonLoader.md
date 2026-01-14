# procedurallib/json/BranchNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/BranchNoiseJsonLoader.java`

## Types

### class `BranchNoiseJsonLoader`

```java
public class BranchNoiseJsonLoader extends SeedResource>
```

#### Fields

- `ConstantIntCondition constantIntCondition`
- `return def`
- `return def`
- `double DEFAULT_JITTER`  
  _final_
- `CellType DEFAULT_LINE_CELL_TYPE`  
  _final_
- `BranchEvaluator.Direction DEFAULT_LINE_DIRECTION`  
  _final_
- `double DEFAULT_LINE_SCALE`  
  _final_
- `double DEFAULT_LINE_THICKNESS`  
  _final_
- `CellType DEFAULT_PARENT_CELL_TYPE`  
  _final_
- `DistanceCalculationMode DEFAULT_PARENT_DISTANCE_CAL_MODE`  
  _final_
- `DistanceNoise.Distance2Mode DEFAULT_PARENT_DISTANCE_TYPE`  
  _final_
- `double DEFAULT_PARENT_FADE`  
  _final_
- `NoiseFormulaProperty.NoiseFormula DEFAULT_PARENT_FORMULA`  
  _final_
- `double DEFAULT_PARENT_VALUE`  
  _final_
- `double defaultJitter`
- `double defaultJitter`
- `IDoubleCondition densityRange`
- `BranchEvaluator.Direction direction`
- `DistanceCalculationMode distanceMode`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `CellJitter jitter`
- `CellJitter jitter`
- `double jitterX`
- `double jitterX`
- `double jitterY`
- `double jitterY`
- `String KEY_LINE_DIRECTION_MODE`  
  _final_
- `String KEY_LINE_JITTER`  
  _final_
- `String KEY_LINE_JITTER_X`  
  _final_
- `String KEY_LINE_JITTER_Y`  
  _final_
- `String KEY_LINE_SCALE`  
  _final_
- `String KEY_LINE_THICKNESS`  
  _final_
- `String KEY_LINE_TYPE`  
  _final_
- `String KEY_PARENT_DENSITY`  
  _final_
- `String KEY_PARENT_DISTANCE_CALCULATION_MODE`  
  _final_
- `String KEY_PARENT_DISTANCE_TYPE`  
  _final_
- `String KEY_PARENT_FADE`  
  _final_
- `String KEY_PARENT_FORMULA`  
  _final_
- `String KEY_PARENT_JITTER`  
  _final_
- `String KEY_PARENT_JITTER_X`  
  _final_
- `String KEY_PARENT_JITTER_Y`  
  _final_
- `String KEY_PARENT_TYPE`  
  _final_
- `String KEY_PARENT_VALUE`  
  _final_
- `CellType lineCellType`
- `PointEvaluator lineEvaluator`
- `CellDistanceFunction lineFunction`
- `CellPointFunction linePointFunction`
- `double lineScale`
- `IDoubleRange lineThickness`
- `CellType parentCellType`
- `IIntCondition parentDensity`
- `DistanceNoise.Distance2Function parentDistanceType`
- `PointEvaluator parentEvaluator`
- `IDoubleRange parentFade`
- `NoiseFormulaProperty.NoiseFormula.Formula parentFormula`
- `CellDistanceFunction parentFunction`
- `double parentValue`
- `T resource`
- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `new BranchEvaluator(parentFunction, linePointFunction, direction, jitter, lineScale)`
- **method** `public BranchNoiseJsonLoader(SeedString<T> seed, Path dataFolder, JsonElement json)`
- **ctor** `Constant(def)`
- **ctor** `get()`
- **ctor** `getAsDouble()`
- **ctor** `getCellDistanceFunction(parentCellType)`
- **ctor** `getCellDistanceFunction(lineCellType)`
- **method** `CellDistanceFunction getCellDistanceFunction(@Nonnull CellType cellType)`  
  _static_
- **ctor** `getCellPointFunction(lineCellType)`
- **method** `CellPointFunction getCellPointFunction(@Nonnull CellType cellType)`  
  _static_
- **ctor** `getDensityCondition(densityRange)`
- **ctor** `getFormula()`
- **ctor** `getFunction()`
- **method** `BranchNoise load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadDouble("ParentValue", 0.0D)`
- **ctor** `loadDouble("LineScale", 0.1D)`
- **ctor** `loadDouble("ParentJitter", 1.0D)`
- **ctor** `loadDouble("ParentJitterX", defaultJitter)`
- **ctor** `loadDouble("ParentJitterY", defaultJitter)`
- **ctor** `loadDouble("LineJitter", 1.0D)`
- **ctor** `loadDouble("LineJitterX", defaultJitter)`
- **ctor** `loadDouble("LineJitterY", defaultJitter)`
- **method** `double loadDouble(String key, double def)`  
  _protected_
- **method** `public LoadedBranchNoise(CellDistanceFunction parentFunction, PointEvaluator parentEvaluator, double parentValue, IDoubleRange parentFade, IIntCondition parentDensity, DistanceNoise.Distance2Function distance2Function, NoiseFormulaProperty.NoiseFormula.Formula noiseFormula, CellDistanceFunction lineFunction, PointEvaluator lineEvaluator, double lineScale, IDoubleRange lineThickness, SeedResource seedResource)`
- **method** `return loadEnum("ParentType", CellType::valueOf, Constant.DEFAULT_PARENT_CELL_TYPE)`
- **method** `return loadEnum("LineType", CellType::valueOf, Constant.DEFAULT_LINE_CELL_TYPE)`
- **ctor** `loadEnum("ParentDistanceMode", DistanceCalculationMode::valueOf, Constant.DEFAULT_PARENT_DISTANCE_CAL_MODE)`
- **ctor** `loadEnum("LineDirection", BranchEvaluator.Direction::valueOf, Constant.DEFAULT_LINE_DIRECTION)`
- **method** `E loadEnum(String key, @Nonnull Function<String, E> valueOf, E def)`
- **ctor** `loadLineCellType()`
- **method** `CellType loadLineCellType()`  
  _protected_
- **ctor** `loadLineEvaluator(parentFunction, linePointFunction, lineScale)`
- **method** `PointEvaluator loadLineEvaluator(@Nonnull CellDistanceFunction parentFunction, @Nonnull CellPointFunction linePointFunction, double lineScale)`  
  _protected_
- **ctor** `loadParentCellType()`
- **method** `CellType loadParentCellType()`  
  _protected_
- **ctor** `loadParentDensity()`
- **method** `IIntCondition loadParentDensity()`  
  _protected_
- **ctor** `loadParentDistance2Function()`
- **method** `DistanceNoise.Distance2Function loadParentDistance2Function()`  
  _protected_
- **ctor** `loadParentEvaluator()`
- **method** `PointEvaluator loadParentEvaluator()`  
  _protected_
- **ctor** `loadParentFormula()`
- **method** `NoiseFormulaProperty.NoiseFormula.Formula loadParentFormula()`  
  _protected_
- **ctor** `loadRange("ParentFade", 0.0D)`
- **ctor** `loadRange("LineThickness", 0.1D)`
- **method** `IDoubleRange loadRange(String key, double def)`  
  _protected_
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **method** `new MatchException(null, null)`
- **method** `new MatchException(null, null)`
- **ctor** `of(jitterX, jitterY, 1.0D)`
- **ctor** `of(jitterX, jitterY, 1.0D)`
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `super(parentFunction, parentEvaluator, parentValue, parentFade, parentDensity, distance2Function, noiseFormula, lineFunction, lineEvaluator, lineScale, lineThickness)`
- **ctor** `switch(cellType)`
- **ctor** `switch(cellType)`
- **method** `String toString()`  
  _public_

### class `LoadedBranchNoise`

```java
static class LoadedBranchNoise extends BranchNoise /* */
```

#### Fields

- `SeedResource seedResource`  
  _final_

#### Methods / Constructors

- **method** `public LoadedBranchNoise(CellDistanceFunction parentFunction, PointEvaluator parentEvaluator, double parentValue, IDoubleRange parentFade, IIntCondition parentDensity, DistanceNoise.Distance2Function distance2Function, NoiseFormulaProperty.NoiseFormula.Formula noiseFormula, CellDistanceFunction lineFunction, PointEvaluator lineEvaluator, double lineScale, IDoubleRange lineThickness, SeedResource seedResource)`
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **ctor** `super(parentFunction, parentEvaluator, parentValue, parentFade, parentDensity, distance2Function, noiseFormula, lineFunction, lineEvaluator, lineScale, lineThickness)`
- **method** `String toString()`  
  _public_

### interface `Constant`

```java
static interface Constant
```

#### Fields

- `double DEFAULT_JITTER`  
  _final_
- `CellType DEFAULT_LINE_CELL_TYPE`  
  _final_
- `BranchEvaluator.Direction DEFAULT_LINE_DIRECTION`  
  _final_
- `double DEFAULT_LINE_SCALE`  
  _final_
- `double DEFAULT_LINE_THICKNESS`  
  _final_
- `CellType DEFAULT_PARENT_CELL_TYPE`  
  _final_
- `DistanceCalculationMode DEFAULT_PARENT_DISTANCE_CAL_MODE`  
  _final_
- `DistanceNoise.Distance2Mode DEFAULT_PARENT_DISTANCE_TYPE`  
  _final_
- `double DEFAULT_PARENT_FADE`  
  _final_
- `NoiseFormulaProperty.NoiseFormula DEFAULT_PARENT_FORMULA`  
  _final_
- `double DEFAULT_PARENT_VALUE`  
  _final_
- `String KEY_LINE_DIRECTION_MODE`  
  _final_
- `String KEY_LINE_JITTER`  
  _final_
- `String KEY_LINE_JITTER_X`  
  _final_
- `String KEY_LINE_JITTER_Y`  
  _final_
- `String KEY_LINE_SCALE`  
  _final_
- `String KEY_LINE_THICKNESS`  
  _final_
- `String KEY_LINE_TYPE`  
  _final_
- `String KEY_PARENT_DENSITY`  
  _final_
- `String KEY_PARENT_DISTANCE_CALCULATION_MODE`  
  _final_
- `String KEY_PARENT_DISTANCE_TYPE`  
  _final_
- `String KEY_PARENT_FADE`  
  _final_
- `String KEY_PARENT_FORMULA`  
  _final_
- `String KEY_PARENT_JITTER`  
  _final_
- `String KEY_PARENT_JITTER_X`  
  _final_
- `String KEY_PARENT_JITTER_Y`  
  _final_
- `String KEY_PARENT_TYPE`  
  _final_
- `String KEY_PARENT_VALUE`  
  _final_

