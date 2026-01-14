# procedurallib/json/GridNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/GridNoiseJsonLoader.java`

## Types

### class `GridNoiseJsonLoader`

```java
public class GridNoiseJsonLoader extends SeedResource> /* */ extends JsonLoader<K, NoiseFunction> /* */
```

#### Fields

- `double DEFAULT_NO_THICKNESS`  
  _final_
- `double DEFAULT_THICKNESS_Z`  
  _final_
- `double defaultThickness`
- `String ERROR_NO_THICKNESS`  
  _final_
- `String KEY_THICKNESS`  
  _final_
- `String KEY_THICKNESS_X`  
  _final_
- `String KEY_THICKNESS_Y`  
  _final_
- `String KEY_THICKNESS_Z`  
  _final_
- `double value`
- `return value`

#### Methods / Constructors

- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **method** `public GridNoiseJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`
- **method** `NoiseFunction load()`  
  _public_
- **ctor** `loadDefaultThickness()`
- **method** `double loadDefaultThickness()`  
  _protected_
- **method** `return loadThickness("ThicknessX", defaultThickness)`
- **method** `return loadThickness("ThicknessY", defaultThickness)`
- **method** `return loadThickness("ThicknessZ", defaultThickness)`
- **method** `double loadThickness(String key, double defaultThickness)`  
  _protected_
- **method** `double loadThicknessX(double defaultThickness)`  
  _protected_
- **method** `double loadThicknessY(double defaultThickness)`  
  _protected_
- **method** `double loadThicknessZ(double defaultThickness)`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `double DEFAULT_NO_THICKNESS`  
  _final_
- `double DEFAULT_THICKNESS_Z`  
  _final_
- `String ERROR_NO_THICKNESS`  
  _final_
- `String KEY_THICKNESS`  
  _final_
- `String KEY_THICKNESS_X`  
  _final_
- `String KEY_THICKNESS_Y`  
  _final_
- `String KEY_THICKNESS_Z`  
  _final_

