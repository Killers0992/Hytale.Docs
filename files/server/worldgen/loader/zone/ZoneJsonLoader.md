# server/worldgen/loader/zone/ZoneJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/ZoneJsonLoader.java`

## Types

### class `ZoneJsonLoader`

```java
public class ZoneJsonLoader extends JsonLoader<SeedStringResource, Zone> /* */
```

#### Fields

- `TileBiome[] biomes`
- `CustomBiome[] customBiomes`
- `JsonElement discoveryElement`
- `JsonObject discoveryObject`
- `Boolean display`
- `JsonElement displayElement`
- `Float duration`
- `JsonElement durationElement`
- `String ERROR_BIOME_GENERATOR`  
  _final_
- `String ERROR_CAVE_GENERATOR`  
  _final_
- `String ERROR_CUSTOM_BIOMES`  
  _final_
- `String ERROR_TILE_BIOMES`  
  _final_
- `String ERROR_UNIQUE_PREFABS`  
  _final_
- `Float fadeInDuration`
- `JsonElement fadeInElement`
- `Float fadeOutDuration`
- `JsonElement fadeOutElement`
- `String icon`
- `JsonElement iconElement`
- `String KEY_BIOME_GENERATOR`  
  _final_
- `String KEY_DISCOVERY`  
  _final_
- `String KEY_DISCOVERY_DISPLAY`  
  _final_
- `String KEY_DISCOVERY_DURATION`  
  _final_
- `String KEY_DISCOVERY_FADE_IN_DURATION`  
  _final_
- `String KEY_DISCOVERY_FADE_OUT_DURATION`  
  _final_
- `String KEY_DISCOVERY_ICON`  
  _final_
- `String KEY_DISCOVERY_MAJOR`  
  _final_
- `String KEY_DISCOVERY_SOUND_EVENT_ID`  
  _final_
- `String KEY_DISCOVERY_ZONE`  
  _final_
- `String KEY_UNIQUE_PREFABS`  
  _final_
- `Boolean major`
- `JsonElement majorElement`
- `String PATH_CAVE`  
  _final_
- `String SEED_ZONE_SUFFIX`  
  _final_
- `JsonElement soundElement`
- `String soundEventId`
- `IWeightedMap<TileBiome> tileBiomes`
- `ZoneFileContext zoneContext`  
  _final_
- `String zoneName`
- `JsonElement zoneNameElement`

#### Methods / Constructors

- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(Throwable e)`
- **method** `new Error("Error while loading biome generator.", e)`
- **method** `new Error("Error while loading tile biomes.", e)`
- **method** `new Error("Error while loading custom biomes.", e)`
- **method** `new Error("Error while loading cave generator.", e)`
- **method** `new Error("Error while loading unique prefabs.", e)`
- **ctor** `get("Discovery")`
- **ctor** `get("Display")`
- **ctor** `get("ZoneName")`
- **ctor** `get("SoundEventId")`
- **ctor** `get("Icon")`
- **ctor** `get("Major")`
- **ctor** `get("Duration")`
- **ctor** `get("FadeInDuration")`
- **ctor** `get("FadeOutDuration")`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **method** `Zone load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `BiomePatternGenerator loadBiomePatternGenerator()`  
  _protected_
- **ctor** `loadBiomes()`
- **method** `IWeightedMap<TileBiome> loadBiomes()`  
  _protected_
- **method** `CaveGenerator loadCaveGenerator()`  
  _protected_
- **method** `CustomBiome[] loadCustomBiomes(@Nonnull Biome[] tileBiomes)`  
  _protected_
- **method** `ZoneDiscoveryConfig loadDiscoveryConfig()`  
  _protected_
- **method** `UniquePrefabContainer loadUniquePrefabContainer()`  
  _protected_
- **ctor** `of(display, zoneName, soundEventId, icon, major, duration, fadeInDuration, fadeOutDuration)`
- **ctor** `toArray()`
- **method** `public ZoneJsonLoader(@Nonnull SeedString<SeedStringResource> seed, @Nonnull Path dataFolder, @Nonnull JsonElement json, @Nonnull ZoneFileContext zoneContext)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_BIOME_GENERATOR`  
  _final_
- `String ERROR_CAVE_GENERATOR`  
  _final_
- `String ERROR_CUSTOM_BIOMES`  
  _final_
- `String ERROR_TILE_BIOMES`  
  _final_
- `String ERROR_UNIQUE_PREFABS`  
  _final_
- `String KEY_BIOME_GENERATOR`  
  _final_
- `String KEY_DISCOVERY`  
  _final_
- `String KEY_DISCOVERY_DISPLAY`  
  _final_
- `String KEY_DISCOVERY_DURATION`  
  _final_
- `String KEY_DISCOVERY_FADE_IN_DURATION`  
  _final_
- `String KEY_DISCOVERY_FADE_OUT_DURATION`  
  _final_
- `String KEY_DISCOVERY_ICON`  
  _final_
- `String KEY_DISCOVERY_MAJOR`  
  _final_
- `String KEY_DISCOVERY_SOUND_EVENT_ID`  
  _final_
- `String KEY_DISCOVERY_ZONE`  
  _final_
- `String KEY_UNIQUE_PREFABS`  
  _final_
- `String PATH_CAVE`  
  _final_
- `String SEED_ZONE_SUFFIX`  
  _final_

