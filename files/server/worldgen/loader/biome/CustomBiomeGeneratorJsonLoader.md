# server/worldgen/loader/biome/CustomBiomeGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/CustomBiomeGeneratorJsonLoader.java`

## Types

### class `CustomBiomeGeneratorJsonLoader`

```java
public class CustomBiomeGeneratorJsonLoader extends JsonLoader<SeedStringResource, CustomBiomeGenerator> /* */
```

#### Fields

- `Biome biome`
- `BiomeFileContext biomeContext`  
  _final_
- `JsonArray biomeMaskArray`
- `String biomeName`
- `ConstantIntCondition constantIntCondition`
- `String ERROR_BIOME_ERROR_MASK`  
  _final_
- `HashSetIntCondition hashSetIntCondition`
- `int i`
- `IntOpenHashSet intOpenHashSet`
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PRIORITY`  
  _final_
- `Biome> map`
- `return map`
- `Biome> nameBiomeMap`
- `Biome[] tileBiomes`  
  _final_

#### Methods / Constructors

- **method** `public CustomBiomeGeneratorJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, BiomeFileContext biomeContext, Biome[] tileBiomes)`
- **ctor** `for(int i = 0; i < biomeMaskArray.size()`
- **ctor** `for(Biome biome : this.tileBiomes)`
- **ctor** `generateNameBiomeMapping()`
- **method** `Biome> generateNameBiomeMapping()`
- **ctor** `get(biomeName)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **method** `CustomBiomeGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `IIntCondition loadBiomeMask()`  
  _protected_
- **method** `NoiseProperty loadNoiseProperty()`  
  _protected_
- **method** `IDoubleThreshold loadNoiseThreshold()`  
  _protected_
- **method** `int loadPriority()`  
  _protected_
- **ctor** `requireNonNull(biome, biomeName)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BIOME_ERROR_MASK`  
  _final_
- `String KEY_BIOME_MASK`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_PRIORITY`  
  _final_

