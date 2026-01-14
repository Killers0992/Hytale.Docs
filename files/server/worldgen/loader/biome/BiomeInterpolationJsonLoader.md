# server/worldgen/loader/biome/BiomeInterpolationJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/BiomeInterpolationJsonLoader.java`

## Types

### class `BiomeInterpolationJsonLoader`

```java
public class BiomeInterpolationJsonLoader extends JsonLoader<SeedStringResource, BiomeInterpolation> /* */
```

#### Fields

- `int biome`
- `Int2IntMap biomeRadii`
- `Int2IntOpenHashMap biomeRadii`
- `JsonElement biomes`
- `IntSet biomes`
- `int defaultRadius`
- `String ERROR_BIOME_RADIUS`  
  _final_
- `String ERROR_DEFAULT_RADIUS`  
  _final_
- `String ERROR_DUPLICATE_BIOME`  
  _final_
- `String ERROR_INVALID_BIOME_ENTRY`  
  _final_
- `String ERROR_INVALID_BIOME_LIST`  
  _final_
- `String ERROR_MISSING_PROPERTY`  
  _final_
- `IntIterator<Integer> intIterator`
- `String KEY_BIOMES`  
  _final_
- `String KEY_DEFAULT_RADIUS`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `IIntCondition mask`
- `int radius`
- `return radius`
- `int radius`
- `int radius`
- `return radius`
- `int radius2`
- `String SEED_OFFSET_MASK`  
  _final_
- `ZoneFileContext zoneFileContext`  
  _final_

#### Methods / Constructors

- **ctor** `addBiomes(mask, radius, biomeRadii)`
- **method** `void addBiomes(IIntCondition mask, int radius, @Nonnull Int2IntMap biomeRadii)`  
  _static_
- **method** `public BiomeInterpolationJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, ZoneFileContext zoneFileContext)`
- **ctor** `create(defaultRadius, biomeRadii)`
- **method** `new Error("Invalid json-type for Biomes property. Must be an array!")`
- **method** `new Error("Invalid json-type for biome entry. Must be an object!")`
- **method** `new Error("Duplicate biome detected in interpolation rules")`
- **ctor** `for(IntIterator<Integer> intIterator = biomes.iterator()`
- **ctor** `get("Biomes")`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getSet()`
- **ctor** `hasNext()`
- **method** `new Int2IntOpenHashMap()`
- **ctor** `intValue()`
- **method** `BiomeInterpolation load()`  
  _public_
- **ctor** `load()`
- **method** `void loadBiomeEntry(@Nonnull JsonElement entry, int defaultRadius, @Nonnull Int2IntMap biomeRadii)`  
  _protected_
- **method** `IIntCondition loadBiomeMask(@Nonnull JsonObject entry)`  
  _protected_
- **ctor** `loadBiomeRadii(defaultRadius)`
- **method** `Int2IntMap loadBiomeRadii(int maxRadius)`  
  _protected_
- **method** `int loadBiomeRadius(@Nonnull JsonObject entry, int maxRadius)`  
  _static_
- **ctor** `loadDefaultRadius()`
- **method** `int loadDefaultRadius()`  
  _protected_
- **ctor** `put(biome, radius2)`
- **ctor** `super(seed, dataFolder, json)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BIOME_RADIUS`  
  _final_
- `String ERROR_DEFAULT_RADIUS`  
  _final_
- `String ERROR_DUPLICATE_BIOME`  
  _final_
- `String ERROR_INVALID_BIOME_ENTRY`  
  _final_
- `String ERROR_INVALID_BIOME_LIST`  
  _final_
- `String ERROR_MISSING_PROPERTY`  
  _final_
- `String KEY_BIOMES`  
  _final_
- `String KEY_DEFAULT_RADIUS`  
  _final_
- `String KEY_MASK`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `String SEED_OFFSET_MASK`  
  _final_

