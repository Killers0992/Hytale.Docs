# procedurallib/json/PointGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/PointGeneratorJsonLoader.java`

## Types

### class `PointGeneratorJsonLoader`

```java
public class PointGeneratorJsonLoader extends SeedResource> /* */ extends JsonLoader<K, IPointGenerator> /* */
```

#### Fields

- `DistanceCalculationMode distanceCalculationMode`
- `DistortedPointGenerator distortedPointGenerator1`
- `DistortedPointGenerator distortedPointGenerator2`
- `String KEY_OFFSET`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_OFFSET_Z`  
  _final_
- `String KEY_RANDOMIZER`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_
- `OffsetPointGenerator offsetPointGenerator`
- `double offsetX`
- `SeedString<?> overwritten`
- `PointEvaluator pointEvaluator`
- `PointGenerator pointGenerator`
- `PointGenerator pointGenerator1`
- `CoordinateRotator rotation`
- `ScaledPointGenerator scaledPointGenerator`
- `K seedResource`
- `int seedVal`
- `return seedVal`

#### Methods / Constructors

- **ctor** `get()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getFunction()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `if(offsetX != Double.NEGATIVE_INFINITY || offsetY != Double.NEGATIVE_INFINITY || offsetZ != Double.NEGATIVE_INFINITY)`
- **method** `IPointGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `CellDistanceFunction loadCellDistanceFunction()`  
  _protected_
- **method** `PointDistanceFunction loadPointDistanceFunction()`  
  _protected_
- **ctor** `loadPointEvaluator()`
- **method** `PointEvaluator loadPointEvaluator()`  
  _protected_
- **method** `int loadSeed()`  
  _protected_
- **method** `PointGenerator newPointGenerator(int seedOffset, CellDistanceFunction cellDistanceFunction)`  
  _protected_
- **method** `public PointGeneratorJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `reportSeeds(seedVal, this.seed.original, this.seed.seed, overwritten.seed)`
- **ctor** `reportSeeds(seedVal, this.seed.original, this.seed.seed, null)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_OFFSET`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_OFFSET_Z`  
  _final_
- `String KEY_RANDOMIZER`  
  _final_
- `String KEY_SCALE`  
  _final_
- `String KEY_SEED`  
  _final_

