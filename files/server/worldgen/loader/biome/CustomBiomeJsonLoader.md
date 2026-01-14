# server/worldgen/loader/biome/CustomBiomeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/CustomBiomeJsonLoader.java`

## Types

### class `CustomBiomeJsonLoader`

```java
public class CustomBiomeJsonLoader extends BiomeJsonLoader /* */
```

#### Fields

- `CustomBiomeGenerator customBiomeGenerator`
- `return customBiomeGenerator`
- `String KEY_CUSTOM_BIOME_GENERATOR`  
  _final_
- `String SEED_PREFIX`  
  _final_
- `Biome[] tileBiomes`  
  _final_

#### Methods / Constructors

- **method** `public CustomBiomeJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, @Nonnull BiomeFileContext biomeContext, Biome[] tileBiomes)`
- **method** `CustomBiome load()`  
  _public_
- **ctor** `load()`
- **method** `CustomBiomeGenerator loadCustomBiomeGenerator()`  
  _protected_

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String KEY_CUSTOM_BIOME_GENERATOR`  
  _final_
- `String SEED_PREFIX`  
  _final_

