# server/worldgen/loader/zone/ZoneBiomesJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/ZoneBiomesJsonLoader.java`

## Types

### class `ZoneBiomesJsonLoader`

```java
public class ZoneBiomesJsonLoader extends JsonLoader<SeedStringResource, IWeightedMap<TileBiome>> /* */
```

#### Fields

- `TileBiome biome`
- `JsonElement biomeJson`
- `WeightedMap.Builder<TileBiome> builder`
- `String ERROR_BIOME_FAILED`  
  _final_
- `String ERROR_BIOME_FILES_NULL`  
  _final_
- `String ERROR_NO_TILE_BIOMES`  
  _final_
- `String FILE_TILE_PREFIX`  
  _final_
- `String FILE_TILE_SUFFIX`  
  _final_
- `JsonReader reader`
- `throw throwable`
- `TileBiome tileBiome`
- `return tileBiome`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `close()`
- **ctor** `close()`
- **method** `new IllegalArgumentException("Could not find any tile biomes for this zone!")`
- **method** `IWeightedMap<TileBiome> load()`  
  _public_
- **ctor** `load()`
- **method** `TileBiome loadBiome(@Nonnull BiomeFileContext biomeContext)`  
  _protected_
- **ctor** `parseReader(reader)`
- **ctor** `super(seed, dataFolder, json)`
- **method** `public ZoneBiomesJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zone)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BIOME_FAILED`  
  _final_
- `String ERROR_BIOME_FILES_NULL`  
  _final_
- `String ERROR_NO_TILE_BIOMES`  
  _final_
- `String FILE_TILE_PREFIX`  
  _final_
- `String FILE_TILE_SUFFIX`  
  _final_

