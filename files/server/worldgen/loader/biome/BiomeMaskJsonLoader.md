# server/worldgen/loader/biome/BiomeMaskJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/biome/BiomeMaskJsonLoader.java`

## Types

### class `BiomeMaskJsonLoader`

```java
public class BiomeMaskJsonLoader extends JsonLoader<SeedStringResource, IIntCondition> /* */
```

#### Fields

- `JsonArray array`
- `BiomeFileContext biome`
- `String BIOME_TYPE_ANY_DISPLAY_NAME`  
  _final_
- `FileMaskCache<IIntCondition> biomeMaskRegistry`
- `String biomeName`
- `BiomeFileContext.Type biomeType`
- `IntConditionBuilder builder`
- `ConstantIntCondition constantIntCondition`
- `return context`
- `JsonElement element`
- `String ERROR_PARSE_RULE`  
  _final_
- `return false`
- `String fileName`  
  _private_
- `int i`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `IIntCondition iIntCondition`
- `return iIntCondition`
- `IIntCondition mask`
- `return mask`
- `int nameEnd`
- `int nameStart`
- `return null`
- `int NULL_BIOME_ID`  
  _final_
- `boolean result`
- `String rule`
- `return true`
- `return true`
- `char TYPE_MARKER`  
  _final_
- `int typeMarker`
- `String typeName`
- `String WILDCARD_BIOME_NAME`  
  _final_
- `ZoneFileContext zone`
- `char ZONE_MARKER`  
  _final_
- `ZoneFileContext zoneContext`  
  _final_
- `int zoneMarker`
- `String zoneName`

#### Methods / Constructors

- **method** `public BiomeMaskJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, String maskName, ZoneFileContext zoneContext)`
- **method** `boolean collectBiomes(@Nonnull FileContext.Registry<BiomeFileContext> registry, @Nonnull String biomeName, @Nonnull IntConditionBuilder builder)`  
  _static_
- **ctor** `for(int i = 0; i < array.size()`
- **ctor** `for(Map.Entry<String, BiomeFileContext> biomeEntry : registry)`
- **ctor** `get(i)`
- **ctor** `get(biomeName)`
- **ctor** `get(zoneName)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getBiomeMaskRegistry()`
- **method** `String getDisplayName(@Nullable BiomeFileContext.Type type)`  
  _static_
- **ctor** `getDisplayName()`
- **ctor** `getIfPresentFileMask(this.fileName)`
- **ctor** `if(this.fileName != null)`
- **ctor** `if(biomeType == null)`
- **ctor** `if(!result)`
- **ctor** `indexOf('.')`
- **ctor** `indexOf('#')`
- **method** `new IntConditionBuilder(it.unimi.dsi.fastutil.ints.IntOpenHashSet::new, -1)`
- **ctor** `length()`
- **method** `IIntCondition load()`  
  _public_
- **method** `JsonElement loadFileConstructor(String filePath)`  
  _protected_
- **ctor** `loadMask()`
- **method** `IIntCondition loadMask()`  
  _protected_
- **ctor** `parseBiomeName(rule, zoneMarker, typeMarker)`
- **method** `String parseBiomeName(@Nonnull String rule, int zoneMarker, int typeMarker)`  
  _static_
- **ctor** `parseBiomeType(rule, typeMarker + 1)`
- **method** `BiomeFileContext.Type parseBiomeType(@Nonnull String rule, int marker)`  
  _static_
- **ctor** `parseRule(rule, builder)`
- **method** `void parseRule(@Nonnull String rule, @Nonnull IntConditionBuilder builder)`  
  _protected_
- **ctor** `parseZone(rule, zoneMarker, this.zoneContext)`
- **method** `ZoneFileContext parseZone(@Nonnull String rule, int marker, @Nonnull ZoneFileContext context)`  
  _static_
- **ctor** `putFileMask(this.fileName, mask)`
- **ctor** `substring(0, marker)`
- **ctor** `substring(marker)`
- **ctor** `substring(nameStart, nameEnd)`
- **ctor** `valueOf(typeName)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String BIOME_TYPE_ANY_DISPLAY_NAME`  
  _final_
- `String ERROR_PARSE_RULE`  
  _final_
- `int NULL_BIOME_ID`  
  _final_
- `char TYPE_MARKER`  
  _final_
- `String WILDCARD_BIOME_NAME`  
  _final_
- `char ZONE_MARKER`  
  _final_

