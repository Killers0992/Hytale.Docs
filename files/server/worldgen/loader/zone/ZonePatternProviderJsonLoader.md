# server/worldgen/loader/zone/ZonePatternProviderJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/ZonePatternProviderJsonLoader.java`

## Types

### class `ZonePatternProviderJsonLoader`

```java
public class ZonePatternProviderJsonLoader extends JsonLoader<SeedStringResource, ZonePatternProvider> /* */
```

#### Fields

- `ClimateMaskProvider climateMask`
- `ClimateMaskProvider climateMask`
- `ZoneColorMapping colorMapping`
- `return colorMapping`
- `String ERROR_NO_MAPPING`  
  _final_
- `String ERROR_UNMAPPED_COLOR`  
  _final_
- `String KEY_GRID_GENERATOR`  
  _final_
- `String KEY_MASK_MAPPING`  
  _final_
- `String KEY_UNIQUE_ZONES`  
  _final_
- `MaskProvider maskProvider`  
  _final_
- `MaskProvider maskProvider`
- `MaskProvider maskProvider`
- `int UNIQUE_ZONE_CANDIDATE_POS_LIMIT`  
  _final_
- `Zone.UniqueEntry[] uniqueZones`
- `Zone> zoneLookup`
- `Zone[] zones`  
  _protected_

#### Methods / Constructors

- **ctor** `ensureMaskIntegrity(colorMapping)`
- **method** `void ensureMaskIntegrity(@Nonnull ZoneColorMapping zoneColorMapping)`  
  _protected_
- **method** `new Error(prefix + "Color is not mapped in climate type: " + prefix)`
- **method** `new Error(prefix + "Shore is not mapped in climate type: " + prefix)`
- **method** `new Error(prefix + "Ocean is not mapped in climate type: " + prefix)`
- **method** `new Error(prefix + "ShallowOcean is not mapped in climate type: " + prefix)`
- **ctor** `for(Zone zone : zones)`
- **ctor** `for(ClimateType child : parent.children)`
- **ctor** `generateUniqueZoneCandidates(uniqueZones, 100)`
- **ctor** `getUniqueZoneCandidates(this.zoneLookup)`
- **ctor** `if(maskProvider instanceof ClimateMaskProvider)`
- **ctor** `if(parent.children.length == 0)`
- **ctor** `if(maskProvider instanceof ClimateMaskProvider)`
- **method** `new IllegalArgumentException("Could not find mappings for colors in mask file. Keyword: MaskMapping")`
- **method** `ZonePatternProvider load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `ZoneColorMapping loadColorMapping()`  
  _protected_
- **method** `IPointGenerator loadGridGenerator()`  
  _protected_
- **method** `Zone.UniqueCandidate[] loadUniqueZoneCandidates()`  
  _protected_
- **method** `Set<String> loadZoneRequirement()`  
  _public_
- **ctor** `of()`
- **method** `void setZones(Zone[] zones)`  
  _public_
- **ctor** `validateMapping(parent, parent, parent.color, zoneColorMapping, "")`
- **ctor** `validateMapping(parent, parent, parent.island, zoneColorMapping, "Island")`
- **ctor** `validateMapping(parent, child, child.color, zoneColorMapping, "")`
- **ctor** `validateMapping(parent, child, child.island, zoneColorMapping, "Island.")`
- **method** `void validateMapping(@Nullable ClimateType parent, @Nonnull ClimateType type, @Nonnull ClimateColor color, ZoneColorMapping mapping, String prefix)`  
  _static_
- **method** `public ZonePatternProviderJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, MaskProvider maskProvider)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_MAPPING`  
  _final_
- `String ERROR_UNMAPPED_COLOR`  
  _final_
- `String KEY_GRID_GENERATOR`  
  _final_
- `String KEY_MASK_MAPPING`  
  _final_
- `String KEY_UNIQUE_ZONES`  
  _final_
- `int UNIQUE_ZONE_CANDIDATE_POS_LIMIT`  
  _final_

