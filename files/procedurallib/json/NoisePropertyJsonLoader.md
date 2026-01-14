# procedurallib/json/NoisePropertyJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/NoisePropertyJsonLoader.java`

## Types

### class `NoisePropertyJsonLoader`

```java
public class NoisePropertyJsonLoader extends SeedResource>
```

#### Fields

- `JsonArray array`
- `JsonArray array`
- `BlendNoiseProperty blendNoiseProperty`
- `CurveNoiseProperty curveNoiseProperty`
- `CurveNoiseProperty curveNoiseProperty1`
- `FractalNoiseProperty.FractalMode DEFAULT_FRACTAL_MODE`  
  _final_
- `double DEFAULT_LACUNARITY`  
  _final_
- `double DEFAULT_PERSISTENCE`  
  _final_
- `DistortedNoiseProperty distortedNoiseProperty`
- `SumNoiseProperty.Entry[] entries`
- `String ERROR_DISTORTED_RANDOMIZER`  
  _final_
- `String ERROR_NO_FORMULA`  
  _final_
- `String ERROR_NO_NOISE`  
  _final_
- `String ERROR_NO_SCALE`  
  _final_
- `String ERROR_NORMALIZE_NO_RANGE`  
  _final_
- `String ERROR_SUM_NO_FACTORS`  
  _final_
- `String ERROR_UNKOWN_TYPE`  
  _final_
- `FractalNoiseProperty.FractalMode fractalMode`
- `FractalNoiseProperty fractalNoiseProperty`
- `GradientNoiseProperty gradientNoiseProperty`
- `GradientNoiseProperty gradientNoiseProperty1`
- `int i`
- `int i`
- `int i`
- `InvertNoiseProperty invertNoiseProperty`
- `String KEY_CURVE`  
  _final_
- `String KEY_DISTORTED_RANDOMIZER`  
  _final_
- `String KEY_FORMULA`  
  _final_
- `String KEY_FRACTAL_MODE`  
  _final_
- `String KEY_GRADIENT`  
  _final_
- `String KEY_LACUNARITY`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_NORMALIZE`  
  _final_
- `String KEY_NORMALIZE_RANGE`  
  _final_
- `String KEY_OCTAVES`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_OFFSET_Z`  
  _final_
- `String KEY_PERSISTENCE`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_
- `String KEY_SUM_FACTORS`  
  _final_
- `String KEY_TYPE`  
  _final_
- `double lacunarity`
- `MaxNoiseProperty maxNoiseProperty`
- `MinNoiseProperty minNoiseProperty`
- `MultiplyNoiseProperty multiplyNoiseProperty`
- `NoiseFormulaProperty.NoiseFormula noiseFormula`
- `NoiseFormulaProperty.NoiseFormula noiseFormula`
- `NoiseFormulaProperty noiseFormulaProperty`
- `NoiseFormulaProperty noiseFormulaProperty1`
- `NoiseFunction noiseFunction`
- `NoiseProperty[] noiseProperties`
- `return noiseProperties`
- `NormalizeNoiseProperty normalizeNoiseProperty`
- `NormalizeNoiseProperty normalizeNoiseProperty1`
- `int octaves`
- `double offset`
- `double offset`
- `OffsetNoiseProperty offsetNoiseProperty`
- `OffsetNoiseProperty offsetNoiseProperty1`
- `double offsetX`
- `double offsetY`
- `double offsetZ`
- `SeedString<?> overwritten`
- `double persistence`
- `IDoubleRange range`
- `IDoubleRange range`
- `RotateNoiseProperty rotateNoiseProperty`
- `RotateNoiseProperty rotateNoiseProperty1`
- `CoordinateRotator rotation`
- `CoordinateRotator rotation`
- `double scale`
- `ScaleNoiseProperty scaleNoiseProperty`
- `ScaleNoiseProperty scaleNoiseProperty1`
- `int seedVal`
- `return seedVal`
- `SingleNoiseProperty singleNoiseProperty`
- `< size`
- `SumNoiseProperty sumNoiseProperty`
- `NoisePropertyType type`
- `double[] values`
- `return values`

#### Methods / Constructors

- **ctor** `Entry(arrayOfNoiseProperty1[i], factors[i])`
- **ctor** `fill(values, 1.0D / size)`
- **ctor** `for(i = 0; i < entries.length; i++)`
- **ctor** `for(int i = 0; i < noiseProperties.length; i++)`
- **ctor** `for(int i = 0; i < size; i++)`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find factors for sum composed noise map. Keyword: Factors")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find scale data for scaled noise map. Keyword: Scale")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find formula type for noise map. Keyword: Formula")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find randomizer for distorted noise map. Keyword: Randomizer")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find range data for normalized noise map. Keyword: Range")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new IllegalStateException("Could not find noise map data. Keyword: Noise")`
- **method** `new InvertNoiseProperty(noise)`
- **method** `NoiseProperty load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `double[] loadDoubleArray(@Nullable JsonElement element, int size)`  
  _protected_
- **method** `NoiseProperty[] loadNoiseProperties(@Nonnull JsonElement element)`  
  _protected_
- **method** `int loadSeed()`  
  _protected_
- **method** `new MaxNoiseProperty(arrayOfNoiseProperty1)`
- **method** `new MinNoiseProperty(arrayOfNoiseProperty1)`
- **method** `new MultiplyNoiseProperty(noiseProperties)`
- **method** `NoiseFunctionJsonLoader newNoiseFunctionJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`  
  _protected_
- **method** `public NoisePropertyJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `new OffsetNoiseProperty(noise, offsetX, offsetY, offsetZ)`
- **ctor** `reportSeeds(seedVal, this.seed.original, this.seed.seed, overwritten.seed)`
- **ctor** `reportSeeds(seedVal, this.seed.original, this.seed.seed, null)`
- **method** `new RotateNoiseProperty(noise, rotation)`
- **method** `new ScaleNoiseProperty(noiseProperty1, scale)`
- **method** `new SumNoiseProperty(entries)`
- **ctor** `switch(type)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `FractalNoiseProperty.FractalMode DEFAULT_FRACTAL_MODE`  
  _final_
- `double DEFAULT_LACUNARITY`  
  _final_
- `double DEFAULT_PERSISTENCE`  
  _final_
- `String ERROR_DISTORTED_RANDOMIZER`  
  _final_
- `String ERROR_NO_FORMULA`  
  _final_
- `String ERROR_NO_NOISE`  
  _final_
- `String ERROR_NO_SCALE`  
  _final_
- `String ERROR_NORMALIZE_NO_RANGE`  
  _final_
- `String ERROR_SUM_NO_FACTORS`  
  _final_
- `String ERROR_UNKOWN_TYPE`  
  _final_
- `String KEY_CURVE`  
  _final_
- `String KEY_DISTORTED_RANDOMIZER`  
  _final_
- `String KEY_FORMULA`  
  _final_
- `String KEY_FRACTAL_MODE`  
  _final_
- `String KEY_GRADIENT`  
  _final_
- `String KEY_LACUNARITY`  
  _final_
- `String KEY_NOISE`  
  _final_
- `String KEY_NORMALIZE`  
  _final_
- `String KEY_NORMALIZE_RANGE`  
  _final_
- `String KEY_OCTAVES`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_OFFSET_Z`  
  _final_
- `String KEY_PERSISTENCE`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_
- `String KEY_SUM_FACTORS`  
  _final_
- `String KEY_TYPE`  
  _final_

