# procedurallib/json/AbstractCellJitterJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/json/AbstractCellJitterJsonLoader.java`

## Types

### class `AbstractCellJitterJsonLoader`

```java
abstract class AbstractCellJitterJsonLoader extends SeedResource, T> /* */ extends JsonLoader<K, T> /* */
```

#### Fields

- `double defaultJitter`
- `return defaultJitter`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **method** `public AbstractCellJitterJsonLoader(SeedString<K> seed, Path dataFolder, JsonElement json)`
- **ctor** `getAsDouble()`
- **ctor** `loadDefaultJitter()`
- **method** `double loadDefaultJitter()`  
  _protected_
- **method** `CellJitter loadJitter()`  
  _protected_
- **method** `return loadJitter(this, "Jitter", 1.0D)`
- **method** `return loadJitter(this, "JitterX", defaultJitter)`
- **method** `return loadJitter(this, "JitterY", defaultJitter)`
- **method** `return loadJitter(this, "JitterZ", defaultJitter)`
- **method** `double loadJitter(@Nonnull JsonLoader<?, ?> loader, String key, double defaultJitter)`  
  _static_
- **ctor** `loadJitterX(defaultJitter)`
- **method** `double loadJitterX(double defaultJitter)`  
  _protected_
- **ctor** `loadJitterY(defaultJitter)`
- **method** `double loadJitterY(double defaultJitter)`  
  _protected_
- **ctor** `loadJitterZ(defaultJitter)`
- **method** `double loadJitterZ(double defaultJitter)`  
  _protected_
- **ctor** `of(x, y, z)`
- **ctor** `super(seed, dataFolder, json)`

