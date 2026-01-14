# server/worldgen/loader/zone/UniqueZoneEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/zone/UniqueZoneEntryJsonLoader.java`

## Types

### class `UniqueZoneEntryJsonLoader`

```java
public class UniqueZoneEntryJsonLoader extends JsonLoader<SeedStringResource, Zone.UniqueEntry[]> /* */
```

#### Fields

- `JsonArray arr`
- `JsonArray arrayJson`
- `JsonArray arrayJson`
- `int color`
- `JsonElement colorJson`
- `int[] colors`
- `return colors`
- `int DEFAULT_PADDING`  
  _final_
- `int DEFAULT_RADIUS`  
  _final_
- `Zone.UniqueEntry[] entries`
- `return entries`
- `JsonElement entry`
- `JsonElement entry`
- `String ERROR_ENTRIES_TYPE`  
  _final_
- `String ERROR_ENTRY_TYPE`  
  _final_
- `String ERROR_MISSING_COLOR`  
  _final_
- `String ERROR_MISSING_PARENT`  
  _final_
- `String ERROR_MISSING_ZONE`  
  _final_
- `String ERROR_PARENT_TYPE`  
  _final_
- `int i`
- `int i`
- `int i`
- `String KEY_COLOR`  
  _final_
- `String KEY_PADDING`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `String KEY_ZONE`  
  _final_
- `int padding`
- `JsonElement paddingJson`
- `int[] parent`
- `JsonElement parentJson`
- `int radius`
- `JsonElement radiusJson`
- `Zone zone`
- `JsonElement zone`
- `JsonElement zoneJson`
- `Zone> zoneLookup`

#### Methods / Constructors

- **method** `void collectZones(Set<String> zoneSet, @Nullable JsonElement json)`  
  _static_
- **method** `new Error("Unexpected type for 'UniqueZones' field, expected array")`
- **method** `new Error("Unexpected type for unique zone entry: #" + i)`
- **method** `new Error("Missing 'Zone' field in unique zone entry: #" + index)`
- **method** `new Error("Missing 'Color' field in unique zone entry: #" + index)`
- **method** `new Error("Missing 'Parent' field in unique zone entry: #" + index)`
- **method** `new Error("Unexpected type for 'Parent' field in unique zone entry: #" + index)`
- **method** `new Error("Unexpected type for 'UniqueZones' field, expected array")`
- **method** `new Error("Unexpected type for unique zone entry: #" + i)`
- **method** `new Error("Missing 'Zone' field in unique zone entry: #" + i)`
- **ctor** `for(int i = 0; i < arrayJson.size()`
- **ctor** `for(int i = 0; i < arr.size()`
- **ctor** `for(int i = 0; i < arrayJson.size()`
- **ctor** `get(i)`
- **ctor** `get("Zone")`
- **ctor** `get("Color")`
- **ctor** `get("Parent")`
- **ctor** `get("Radius")`
- **ctor** `get("Padding")`
- **ctor** `get(i)`
- **ctor** `get("Zone")`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `if(this.json == null)`
- **ctor** `if(zoneJson == null)`
- **ctor** `if(colorJson == null)`
- **ctor** `if(parentJson == null)`
- **ctor** `if(zone == null)`
- **ctor** `if(json == null)`
- **ctor** `if(zone == null)`
- **method** `Zone.UniqueEntry[] load()`  
  _public_
- **method** `Zone.UniqueEntry loadEntry(int index, JsonObject json)`  
  _protected_
- **ctor** `loadParentColors(index, parentJson)`
- **method** `int[] loadParentColors(int index, JsonElement json)`  
  _static_
- **ctor** `super(seed, dataFolder, json)`
- **ctor** `UniqueEntry(zone, color, parent, radius, padding)`
- **method** `public UniqueZoneEntryJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, @Nullable JsonElement json, Map<String, Zone> zoneLookup)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `int DEFAULT_PADDING`  
  _final_
- `int DEFAULT_RADIUS`  
  _final_
- `String ERROR_ENTRIES_TYPE`  
  _final_
- `String ERROR_ENTRY_TYPE`  
  _final_
- `String ERROR_MISSING_COLOR`  
  _final_
- `String ERROR_MISSING_PARENT`  
  _final_
- `String ERROR_MISSING_ZONE`  
  _final_
- `String ERROR_PARENT_TYPE`  
  _final_
- `String KEY_COLOR`  
  _final_
- `String KEY_PADDING`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_RADIUS`  
  _final_
- `String KEY_ZONE`  
  _final_

