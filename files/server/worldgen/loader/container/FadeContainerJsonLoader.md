# server/worldgen/loader/container/FadeContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/FadeContainerJsonLoader.java`

## Types

### class `FadeContainerJsonLoader`

```java
public class FadeContainerJsonLoader extends JsonLoader<SeedStringResource, FadeContainer> /* */
```

#### Fields

- `String KEY_FADE_HEIGHTMAP`  
  _final_
- `String KEY_FADE_LENGTH`  
  _final_
- `String KEY_FADE_START`  
  _final_
- `String KEY_TERRAIN_LENGTH`  
  _final_
- `String KEY_TERRAIN_START`  
  _final_
- `double mod`
- `return mod`

#### Methods / Constructors

- **method** `public FadeContainerJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `getAsDouble()`
- **method** `FadeContainer load()`  
  _public_
- **method** `double loadFadeHeightmap()`  
  _protected_
- **method** `double loadFadeLength()`  
  _protected_
- **method** `double loadFadeStart()`  
  _protected_
- **method** `double loadTerrainLength()`  
  _protected_
- **method** `double loadTerrainStart()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_FADE_HEIGHTMAP`  
  _final_
- `String KEY_FADE_LENGTH`  
  _final_
- `String KEY_FADE_START`  
  _final_
- `String KEY_TERRAIN_LENGTH`  
  _final_
- `String KEY_TERRAIN_START`  
  _final_

