# server/worldgen/loader/zone/ZoneCustomBiomesJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/ZoneCustomBiomesJsonLoader.java`

## Types

### class `ZoneCustomBiomesJsonLoader`

```java
public class ZoneCustomBiomesJsonLoader extends JsonLoader<SeedStringResource, CustomBiome[]>
```

#### Fields

- `CustomBiome biome`
- `BiomeFileContext biomeContext`
- `JsonElement biomeJson`
- `CustomBiome[] biomes`
- `return biomes`
- `String ERROR_BIOME_FAILED`  
  _final_
- `String ERROR_BIOME_FILES_NULL`  
  _final_
- `String ERROR_NO_CUSTOM_GENERATOR`  
  _final_
- `String FILE_CUSTOM_PREFIX`  
  _final_
- `String FILE_CUSTOM_SUFFIX`  
  _final_
- `int index`
- `Comparator<CustomBiome> PRIORITY_SORTER`  
  _final_
- `JsonReader reader`
- `CustomBiomeGenerator reference`
- `throw throwable`
- `Biome[] tileBiomes`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `getCustomBiomeGenerator()`
- **ctor** `getValue()`
- **method** `CustomBiome[] load()`  
  _public_
- **ctor** `load()`
- **ctor** `parseReader(reader)`
- **ctor** `sort(biomes, PRIORITY_SORTER)`
- **ctor** `super(seed, dataFolder, json)`
- **method** `public ZoneCustomBiomesJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneContext, Biome[] tileBiomes)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BIOME_FAILED`  
  _final_
- `String ERROR_BIOME_FILES_NULL`  
  _final_
- `String ERROR_NO_CUSTOM_GENERATOR`  
  _final_
- `String FILE_CUSTOM_PREFIX`  
  _final_
- `String FILE_CUSTOM_SUFFIX`  
  _final_

