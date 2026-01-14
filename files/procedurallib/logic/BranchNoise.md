# procedurallib/logic/BranchNoise.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/logic/BranchNoise.java`

## Types

### class `BranchNoise`

```java
public class BranchNoise implements NoiseFunction /* */
```

#### Fields

- `ResultBuffer.ResultBuffer2d buffer`
- `return buffer`
- `int cellX`
- `int cellX`
- `int cellY`
- `int cellY`
- `double distance`
- `DistanceNoise.Distance2Function distance2Function`  
  _final_
- `double emptyValue`  
  _final_
- `PointEvaluator lineEvaluator`  
  _final_
- `CellDistanceFunction lineFunction`  
  _final_
- `double lineScale`  
  _final_
- `IDoubleRange lineThickness`  
  _final_
- `double lineValue`
- `NoiseFormulaProperty.NoiseFormula.Formula noiseFormula`  
  _final_
- `double noiseValue`
- `ResultBuffer.ResultBuffer2d parent`
- `IIntCondition parentDensity`  
  _final_
- `double parentDistance`
- `PointEvaluator parentEvaluator`  
  _final_
- `IDoubleRange parentFade`  
  _final_
- `double parentFade`
- `CellDistanceFunction parentFunction`  
  _final_
- `double parentValue`  
  _final_
- `double thickness`

#### Methods / Constructors

- **method** `public BranchNoise(CellDistanceFunction parentFunction, PointEvaluator parentEvaluator, double parentValue, IDoubleRange parentFade, IIntCondition parentDensity, DistanceNoise.Distance2Function distance2Function, NoiseFormulaProperty.NoiseFormula.Formula noiseFormula, CellDistanceFunction lineFunction, PointEvaluator lineEvaluator, double lineScale, IDoubleRange lineThickness)`
- **method** `double get(int seed, int offsetSeed, double x, double y)`  
  _public_
- **method** `double get(int seed, int offsetSeed, double x, double y, double z)`  
  _public_
- **ctor** `getCellX(x, y)`
- **ctor** `getCellX(x, y)`
- **ctor** `getCellY(x, y)`
- **ctor** `getCellY(x, y)`
- **ctor** `getLineValue(offsetSeed, x, y, parent.hash, parent.x, parent.y, parentDistance, parent)`
- **method** `double getLineValue(int seed, double x, double y, int parentHash, double parentX, double parentY, double parentDistance, @Nonnull ResultBuffer.ResultBuffer2d buffer)`  
  _protected_
- **ctor** `getParentNoise(offsetSeed, x, y)`
- **method** `ResultBuffer.ResultBuffer2d getParentNoise(int seed, double x, double y)`  
  _protected_
- **ctor** `getValue(parentDistance)`
- **ctor** `getValue(parentDistance)`
- **ctor** `lerp(this.parentValue, lineValue, parentFade)`
- **method** `ResultBuffer.ResultBuffer2d localBuffer2d()`  
  _protected_
- **ctor** `localBuffer2d()`
- **ctor** `nearest2D(seed, x, y, cellX, cellY, buffer, this.lineEvaluator)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `scale(x)`
- **ctor** `scale(y)`
- **ctor** `toOutputRange(parentValue)`
- **method** `return toOutputRange(noiseValue)`
- **method** `double toOutputRange(double value)`  
  _static_
- **method** `String toString()`  
  _public_
- **ctor** `transition2D(seed, x, y, cellX, cellY, buffer, this.parentEvaluator)`
- **method** `new UnsupportedOperationException()`

