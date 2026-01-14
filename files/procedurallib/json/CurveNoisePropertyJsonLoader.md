# procedurallib/json/CurveNoisePropertyJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/CurveNoisePropertyJsonLoader.java`

## Types

### class `CurveNoisePropertyJsonLoader`

```java
public class CurveNoisePropertyJsonLoader extends SeedResource> /* */ extends JsonLoader<K, CurveNoiseProperty> /* */
```

#### Fields

- `double a`
- `double b`
- `double DEFAULT_A`  
  _final_
- `double DEFAULT_B`  
  _final_
- `String KEY_CONST_A`  
  _final_
- `String KEY_CONST_B`  
  _final_
- `String KEY_NOISE`  
  _final_
- `NoiseProperty noise`  
  _final_
- `NoiseProperty noise`
- `return noise`
- `double value`
- `return value`

#### Methods / Constructors

- **method** `public CurveNoisePropertyJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json, @Nullable NoiseProperty noise)`
- **method** `new Error("Missing Noise entry!")`
- **ctor** `getAsDouble()`
- **ctor** `if(noise == null)`
- **method** `CurveNoiseProperty load()`  
  _public_
- **ctor** `load()`
- **method** `DoubleUnaryOperator loadDCurve()`  
  _protected_
- **method** `NoiseProperty loadNoise()`  
  _protected_
- **ctor** `loadValue("A", 2.0D)`
- **ctor** `loadValue("B", -2.0D)`
- **method** `double loadValue(String key, double def)`  
  _protected_
- **ctor** `PowerCurve(a, b)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `double DEFAULT_A`  
  _final_
- `double DEFAULT_B`  
  _final_
- `String KEY_CONST_A`  
  _final_
- `String KEY_CONST_B`  
  _final_
- `String KEY_NOISE`  
  _final_

