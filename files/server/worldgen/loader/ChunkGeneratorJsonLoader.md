# server/worldgen/loader/ChunkGeneratorJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/ChunkGeneratorJsonLoader.java`

## Types

### class `ChunkGeneratorJsonLoader`

```java
public class ChunkGeneratorJsonLoader extends Loader<SeedStringResource, ChunkGenerator> /* */
```

#### Fields

- `JsonArray arr`
- `WeightedMap.Builder<String> builder`
- `return dataFolder`
- `String ERROR_WORLD_FILE_EXIST`  
  _final_
- `String ERROR_WORLD_FILE_READ`  
  _final_
- `String ERROR_WORLD_JSON_CORRUPT`  
  _final_
- `String ERROR_ZONE_FILE`  
  _final_
- `String FILE_MASK_JSON`  
  _final_
- `String FILE_MASK_PNG`  
  _final_
- `String FILE_WORLD_JSON`  
  _final_
- `String FILE_ZONES_JSON`  
  _final_
- `int i`
- `String KEY_HEIGHT`  
  _final_
- `String KEY_MASKS`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_PREFAB_STORE`  
  _final_
- `String KEY_RANDOMIZER`  
  _final_
- `String KEY_WIDTH`  
  _final_
- `ZonePatternProviderJsonLoader loader`
- `FileLoadingContext loadingContext`
- `Path maskFile`
- `MaskProvider maskProvider`
- `JsonElement masks`
- `JsonObject obj`
- `int offsetX`
- `String OVERRIDE_DATA_FOLDER`  
  _final_
- `Path overrideDataFolder`
- `Path overrideFolder`
- `return overrideFolder`
- `Path parent`
- `PrefabStoreRoot prefabStore`
- `JsonReader reader`
- `JsonReader reader`
- `String store`
- `JsonElement storeJson`
- `throw throwable`
- `throw throwable`
- `IWeightedMap<String> weightedMap`
- `int width`
- `Path worldFile`
- `JsonObject worldJson`
- `JsonObject worldJson`
- `return worldJson`
- `Vector2i worldSize`
- `Path zoneFile`
- `JsonObject zoneJson`
- `ZonePatternProviderJsonLoader zonePatternProviderJsonLoader`
- `return zonePatternProviderJsonLoader`
- `Zone[] zones`

#### Methods / Constructors

- **ctor** `addSuppressed(throwable1)`
- **ctor** `addSuppressed(throwable1)`
- **ctor** `build()`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `catch(Throwable throwable)`
- **ctor** `catch(Throwable throwable1)`
- **method** `public ChunkGeneratorJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder)`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **ctor** `close()`
- **method** `new Error("Expected 'PrefabStore' to be a string")`
- **method** `new Error("Invalid PrefabStore name: " + store, e)`
- **ctor** `for(int i = 0; i < arr.size()`
- **ctor** `get("Masks")`
- **ctor** `get("PrefabStore")`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **ctor** `getParent()`
- **ctor** `if(masks == null)`
- **method** `ChunkGenerator load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadMaskProvider(worldJson, worldSize, worldOffset)`
- **method** `MaskProvider loadMaskProvider(@Nonnull JsonObject worldJson, Vector2i worldSize, Vector2i worldOffset)`  
  _protected_
- **ctor** `loadOverrideDataFolderPath(worldJson, this.dataFolder)`
- **method** `Path loadOverrideDataFolderPath(@Nonnull JsonObject worldJson, @Nonnull Path dataFolder)`  
  _private_
- **ctor** `loadPrefabStore(worldJson)`
- **method** `PrefabStoreRoot loadPrefabStore(@Nonnull JsonObject worldJson)`  
  _protected_
- **ctor** `loadWorldJson(worldFile)`
- **method** `JsonObject loadWorldJson(@Nonnull Path file)`  
  _protected_
- **ctor** `loadWorldOffset(worldJson)`
- **method** `Vector2i loadWorldOffset(@Nonnull JsonObject worldJson)`  
  _protected_
- **method** `Vector2i loadWorldSize(@Nonnull JsonObject worldJson)`  
  _protected_
- **ctor** `loadZonePatternGenerator(maskProvider)`
- **method** `ZonePatternProviderJsonLoader loadZonePatternGenerator(MaskProvider maskProvider)`  
  _protected_
- **ctor** `normalize()`
- **ctor** `put("Mask.png", 1.0D)`
- **ctor** `put("Mask.png", 1.0D)`
- **ctor** `put("Mask.png", 1.0D)`
- **ctor** `resolve("Zones.json")`
- **ctor** `setDataFolder(overrideDataFolder)`
- **ctor** `setPrefabStore(prefabStore)`
- **ctor** `setZones(zones)`
- **ctor** `super(seed, dataFolder)`
- **ctor** `toAbsolutePath()`
- **ctor** `valueOf(store)`
- **method** `new Vector2i(width, height)`
- **method** `new Vector2i(offsetX, offsetY)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_WORLD_FILE_EXIST`  
  _final_
- `String ERROR_WORLD_FILE_READ`  
  _final_
- `String ERROR_WORLD_JSON_CORRUPT`  
  _final_
- `String ERROR_ZONE_FILE`  
  _final_
- `String FILE_MASK_JSON`  
  _final_
- `String FILE_MASK_PNG`  
  _final_
- `String FILE_WORLD_JSON`  
  _final_
- `String FILE_ZONES_JSON`  
  _final_
- `String KEY_HEIGHT`  
  _final_
- `String KEY_MASKS`  
  _final_
- `String KEY_OFFSET_X`  
  _final_
- `String KEY_OFFSET_Y`  
  _final_
- `String KEY_PREFAB_STORE`  
  _final_
- `String KEY_RANDOMIZER`  
  _final_
- `String KEY_WIDTH`  
  _final_
- `String OVERRIDE_DATA_FOLDER`  
  _final_

