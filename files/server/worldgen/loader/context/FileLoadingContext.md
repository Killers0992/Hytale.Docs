# server/worldgen/loader/context/FileLoadingContext.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/context/FileLoadingContext.java`

## Types

### class `FileLoadingContext`

```java
public class FileLoadingContext extends FileContext<FileLoadingContext> /* */
```

#### Fields

- `int biomeIdCounter`  
  _private_
- `String ERROR_INVALID_ID`  
  _final_
- `return id`
- `return id`
- `String ID_TYPE_BIOME`  
  _final_
- `String ID_TYPE_ZONE`  
  _final_
- `FileContext.Registry<PrefabCategory> prefabCategories`  
  _final_
- `return this`
- `int zoneIdCounter`  
  _private_
- `FileContext.Registry<ZoneFileContext> zones`  
  _final_

#### Methods / Constructors

- **method** `ZoneFileContext createZone(String name, Path path)`  
  _protected_
- **method** `ZoneFileContext createZone(int id, String name, Path path)`  
  _protected_
- **method** `public FileLoadingContext(@Nonnull Path filepath)`
- **method** `FileLoadingContext getParentContext()`  
  _public_
- **method** `FileContext.Registry<PrefabCategory> getPrefabCategories()`  
  _public_
- **method** `FileContext.Registry<ZoneFileContext> getZones()`  
  _public_
- **method** `int nextBiomeId()`  
  _protected_
- **method** `int nextZoneId()`  
  _protected_
- **method** `int updateBiomeId(int id)`  
  _protected_
- **method** `int updateZoneId(int id)`  
  _protected_
- **ctor** `validateId(id, this.zoneIdCounter, "Zone")`
- **ctor** `validateId(id, this.biomeIdCounter, "Biome")`
- **method** `void validateId(int id, int currentId, String type)`  
  _static_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_INVALID_ID`  
  _final_
- `String ID_TYPE_BIOME`  
  _final_
- `String ID_TYPE_ZONE`  
  _final_

