# procedurallib/json/MeshNoiseJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/MeshNoiseJsonLoader.java`

## Types

### class `MeshNoiseJsonLoader`

```java
public class MeshNoiseJsonLoader extends SeedResource> /* */ extends AbstractCellJitterJsonLoader<K, NoiseFunction> /* */
```

#### Fields

- `CellType cellType`
- `return cellType`
- `boolean DEFAULT_LINES_X`  
  _final_
- `boolean DEFAULT_LINES_Y`  
  _final_
- `boolean DEFAULT_LINES_Z`  
  _final_
- `double defaultJitter`
- `return defaulValue`
- `String ERROR_NO_THICKNESS`  
  _final_
- `String KEY_LINES_X`  
  _final_
- `String KEY_LINES_Y`  
  _final_
- `String KEY_LINES_Z`  
  _final_
- `String KEY_THICKNESS`  
  _final_

#### Methods / Constructors

- **ctor** `getAsBoolean()`
- **ctor** `getAsDouble()`
- **method** `new IllegalStateException("Could not find thickness. Keyword: Thickness")`
- **method** `NoiseFunction load()`  
  _public_
- **method** `CellType loadCellType()`  
  _protected_
- **ctor** `loadDefaultJitter()`
- **method** `IIntCondition loadDensity()`  
  _protected_
- **method** `MeshNoise loadGridMeshNoise()`  
  _protected_
- **ctor** `loadHexMeshNoise()`
- **method** `HexMeshNoise loadHexMeshNoise()`  
  _protected_
- **method** `return loadLinesFlag("LinesX", true)`
- **method** `return loadLinesFlag("LinesY", true)`
- **method** `return loadLinesFlag("LinesZ", true)`
- **method** `boolean loadLinesFlag(String key, boolean defaulValue)`  
  _protected_
- **method** `boolean loadLinesX()`  
  _protected_
- **method** `boolean loadLinesY()`  
  _protected_
- **method** `boolean loadLinesZ()`  
  _protected_
- **method** `double loadThickness()`  
  _protected_
- **method** `new MatchException(null, null)`
- **method** `public MeshNoiseJsonLoader(@Nonnull SeedString<K> seed, Path dataFolder, JsonElement json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `boolean DEFAULT_LINES_X`  
  _final_
- `boolean DEFAULT_LINES_Y`  
  _final_
- `boolean DEFAULT_LINES_Z`  
  _final_
- `String ERROR_NO_THICKNESS`  
  _final_
- `String KEY_LINES_X`  
  _final_
- `String KEY_LINES_Y`  
  _final_
- `String KEY_LINES_Z`  
  _final_
- `String KEY_THICKNESS`  
  _final_

