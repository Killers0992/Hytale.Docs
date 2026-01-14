# server/worldgen/loader/cave/CaveGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveGeneratorJsonLoader.java`

## Types

### class `CaveGeneratorJsonLoader`

```java
public class CaveGeneratorJsonLoader extends JsonLoader<SeedStringResource, CaveGenerator> /* */
```

#### Fields

- `Path caveFolder`  
  _final_
- `CaveGenerator caveGenerator`
- `return caveGenerator`
- `JsonObject cavesJson`
- `JsonObject cavesJson`
- `String ERROR_LOADING_CAVES`  
  _final_
- `Path file`
- `String FILE_CAVES_JSON`  
  _final_
- `String KEY_TYPES`  
  _final_
- `JsonReader reader`
- `throw throwable`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable e)`
- **method** `public CaveGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, Path caveFolder, ZoneFileContext zoneContext)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `getAsJsonObject()`
- **method** `CaveGenerator load()`  
  _public_
- **ctor** `load()`
- **method** `CaveType[] loadCaveTypes(@Nonnull JsonObject jsonObject)`  
  _protected_
- **ctor** `resolve("Caves.json")`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_LOADING_CAVES`  
  _final_
- `String FILE_CAVES_JSON`  
  _final_
- `String KEY_TYPES`  
  _final_

