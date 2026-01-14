# server/worldgen/loader/ZonesJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/ZonesJsonLoader.java`

## Types

### class `ZonesJsonLoader`

```java
public class ZonesJsonLoader extends Loader<SeedStringResource, Zone[]> /* */
```

#### Fields

- `String ERROR_LOADING_ZONE`  
  _final_
- `String FILE_ZONE_MAIN_FILE`  
  _final_
- `int index`
- `FileLoadingContext loadingContext`  
  _final_
- `String PATH_ZONES`  
  _final_
- `JsonReader reader`
- `throw throwable`
- `Zone zone`
- `ZoneFileContext zoneContext`
- `JsonElement zoneJson`
- `FileContext.Registry<ZoneFileContext> zoneRegistry`
- `Zone[] zones`
- `return zones`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `for(Map.Entry<String, ZoneFileContext> zoneEntry : zoneRegistry)`
- **ctor** `getValue()`
- **ctor** `getZones()`
- **method** `Zone[] load()`  
  _public_
- **ctor** `load()`
- **ctor** `parseReader(reader)`
- **method** `public ZonesJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, FileLoadingContext loadingContext)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_LOADING_ZONE`  
  _final_
- `String FILE_ZONE_MAIN_FILE`  
  _final_
- `String PATH_ZONES`  
  _final_

