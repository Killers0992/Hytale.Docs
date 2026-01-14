# server/worldgen/loader/zone/ZoneColorMappingJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/ZoneColorMappingJsonLoader.java`

## Types

### class `ZoneColorMappingJsonLoader`

```java
public class ZoneColorMappingJsonLoader extends JsonLoader<SeedStringResource, ZoneColorMapping> /* */
```

#### Fields

- `JsonArray arr`
- `ZoneColorMapping colorMapping`
- `return colorMapping`
- `int i`
- `JsonObject mappingObj`
- `JsonObject mappingObj`
- `int rgb`
- `String str`
- `Zone zone`
- `Zone zone1`
- `Zone[] zoneArr`
- `Zone> zoneLookup`
- `String zoneName`

#### Methods / Constructors

- **ctor** `add(rgb, zoneArr)`
- **ctor** `add(rgb, zone)`
- **method** `void collectZones(Set<String> zoneSet, @Nullable JsonElement json)`  
  _static_
- **ctor** `for(int i = 0; i < zoneArr.length; i++)`
- **ctor** `get(str)`
- **ctor** `get(zoneName)`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **method** `ZoneColorMapping load()`  
  _public_
- **ctor** `requireNonNull(zone1)`
- **ctor** `super(seed, dataFolder, json)`
- **method** `new ZoneColorMapping()`
- **method** `public ZoneColorMappingJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, Map<String, Zone> zoneLookup)`

