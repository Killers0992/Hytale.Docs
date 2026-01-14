# server/worldgen/loader/context/FileContextLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/context/FileContextLoader.java`

## Types

### class `FileContextLoader`

```java
public class FileContextLoader
```

#### Fields

- `BiomeFileContext biome`
- `BasicFileAttributes> BIOME_FILTER`
- `Comparator<Path> BIOME_ORDER`  
  _final_
- `int BIOME_SEARCH_DEPTH`  
  _final_
- `String biomeName`
- `FileLoadingContext context`
- `return context`
- `Path dataFolder`  
  _final_
- `int end`
- `String ERROR_LIST_FILES`  
  _final_
- `String ERROR_ZONE_VALIDATION`  
  _final_
- `return false`
- `return false`
- `String filename`
- `String filename`
- `String IDENTIFIER_DISABLE_ZONE`  
  _final_
- `String INFO_ZONE_IS_DISABLED`  
  _final_
- `Path path`
- `BufferedReader reader`
- `int result`
- `return result`
- `int start`
- `Stream<Path> stream`
- `Stream<Path> stream`
- `throw throwable`
- `throw throwable`
- `throw throwable`
- `return true`
- `BiomeFileContext.Type type`
- `BiomeFileContext.Type typeA`
- `BiomeFileContext.Type typeB`
- `ZoneFileContext zone`
- `ZoneFileContext zone`
- `BasicFileAttributes> ZONE_FILTER`
- `int ZONE_SEARCH_DEPTH`  
  _final_
- `ZoneFileContext zoneFileContext1`
- `return zoneFileContext1`
- `String zoneName`
- `Set<String> zoneRequirement`  
  _final_
- `Comparator<Path> ZONES_ORDER`  
  _final_
- `Path zonesFolder`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Error e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `int compareBiomePaths(@Nonnull Path a, @Nonnull Path b)`  
  _static_
- **ctor** `compareTo(typeB)`
- **ctor** `comparing(Path::getFileName)`
- **ctor** `createBiome(biomeName, path, type)`
- **ctor** `createZone(name, folder)`
- **method** `new Error("Failed to validate zones!", e)`
- **method** `new Error("Failed to open Categories.json", e)`
- **method** `public FileContextLoader(Path dataFolder, Set<String> zoneRequirement)`
- **method** `new FileLoadingContext(this.dataFolder)`
- **ctor** `find(zonesFolder, 1, ZONE_FILTER, new java.nio.file.FileVisitOption[0])`
- **ctor** `find(folder, 1, BIOME_FILTER, new java.nio.file.FileVisitOption[0])`
- **ctor** `forEach(path -> { /* */ BiomeFileContext.Type type = BiomeFileContext.getBiomeType(path)`
- **ctor** `get(key)`
- **ctor** `getBiomeType(a)`
- **ctor** `getBiomeType(b)`
- **method** `boolean isValidBiomeFile(@Nonnull Path path)`  
  _static_
- **ctor** `length()`
- **ctor** `length()`
- **method** `FileLoadingContext load()`  
  _public_
- **ctor** `loadPrefabCategories(this.dataFolder, context)`
- **method** `void loadPrefabCategories(@Nonnull Path folder, @Nonnull FileLoadingContext context)`  
  _static_
- **ctor** `loadZoneContext(zoneName, path, context)`
- **method** `ZoneFileContext loadZoneContext(String name, @Nonnull Path folder, @Nonnull FileLoadingContext context)`  
  _static_
- **ctor** `log("Zone \"%s\" is disabled. Remove \"!\" from folder name to enable it.", zoneName)`
- **ctor** `log("Failed to load zones")`
- **ctor** `newBufferedReader(path)`
- **ctor** `parseName(path, type)`
- **method** `String parseName(@Nonnull Path path, @Nonnull BiomeFileContext.Type type)`  
  _static_
- **ctor** `register(zoneName, zone)`
- **ctor** `register(biomeName, biome)`
- **ctor** `resolve("Zones")`
- **ctor** `resolve("PrefabCategories.json")`
- **ctor** `substring(start, end)`
- **ctor** `thenComparing(Path::getFileName)`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `toString()`
- **ctor** `validateZones(context, this.zoneRequirement)`
- **method** `void validateZones(@Nonnull FileLoadingContext context, @Nonnull Set<String> zoneRequirement)`  
  _static_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `int BIOME_SEARCH_DEPTH`  
  _final_
- `String ERROR_LIST_FILES`  
  _final_
- `String ERROR_ZONE_VALIDATION`  
  _final_
- `String IDENTIFIER_DISABLE_ZONE`  
  _final_
- `String INFO_ZONE_IS_DISABLED`  
  _final_
- `int ZONE_SEARCH_DEPTH`  
  _final_

