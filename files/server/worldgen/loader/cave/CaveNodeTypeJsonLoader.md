# server/worldgen/loader/cave/CaveNodeTypeJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveNodeTypeJsonLoader.java`

## Types

### class `CaveNodeTypeJsonLoader`

```java
public class CaveNodeTypeJsonLoader extends JsonLoader<SeedStringResource, CaveNodeType> /* */
```

#### Fields

- `JsonArray blockArray`
- `JsonArray blockArray`
- `ResolvedBlockArray blocks`
- `ResolvedBlockArray blocks`
- `IDoubleRange bounds`
- `return bounds`
- `WeightedMap.Builder<BlockFluidEntry> builder`
- `CaveNodeType caveNodeType`
- `return caveNodeType`
- `CaveNodeType.CaveNodeChildEntry[] children`
- `return children`
- `CaveNodeType.CaveNodeChildEntry[] children`
- `return children`
- `JsonArray childrenArray`
- `JsonElement childrenElement`
- `CavePrefabContainer container`
- `return container`
- `ZoneFileContext context`
- `JsonArray coverArray`
- `JsonElement coverElement`
- `DefaultCoordinateCondition defaultCoordinateCondition`
- `CaveNodeType.CaveNodeCoverEntry[] entries`
- `return entries`
- `int environment`
- `return environment`
- `String environmentId`
- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_UNKNOWN_SHAPE_NAME`  
  _final_
- `String ERROR_UNKOWN_CONSTRUCTOR_NODE_SHAPE`  
  _final_
- `JsonElement fillingElement`
- `JsonObject fillingObject`
- `HeightThresholdCoordinateCondition heightThresholdCoordinateCondition`
- `int i`
- `int i`
- `int i`
- `int i`
- `int index`
- `IHeightThresholdInterpreter interpreter`
- `BlockPattern.BlockEntry key`
- `String KEY_CHILD_COUNT_BOUNDS`  
  _final_
- `String KEY_CHILDREN`  
  _final_
- `String KEY_COVER`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FILLING`  
  _final_
- `String KEY_FILLING_TYPES`  
  _final_
- `String KEY_FILLING_WEIGHT`  
  _final_
- `String KEY_HEIGHT_THRESHOLDS`  
  _final_
- `String KEY_PREFABS`  
  _final_
- `String KEY_PRIORITY`  
  _final_
- `String KEY_TYPE`  
  _final_
- `String name`  
  _final_
- `int priority`
- `return priority`
- `String SEED_CHILD_ENTRY_SUFFIX`  
  _final_
- `String SEED_COVER_SUFFIX`  
  _final_
- `CaveNodeTypeStorage storage`  
  _final_
- `JsonElement typeElement`
- `String typeString`
- `JsonArray weightArray`
- `ZoneFileContext zoneContext`  
  _final_

#### Methods / Constructors

- **ctor** `add(this.name, caveNodeType)`
- **ctor** `build()`
- **ctor** `catch(Throwable e)`
- **method** `public CaveNodeTypeJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json, String name, CaveNodeTypeStorage storage, ZoneFileContext zoneContext)`
- **ctor** `for(int i = 0; i < childrenArray.size()`
- **ctor** `for(int i = 0; i < blockArray.size()`
- **ctor** `for(int i = 0; i < blockArray.size()`
- **ctor** `for(int i = 0; i < entries.length; i++)`
- **ctor** `get("Children")`
- **ctor** `get("Filling")`
- **ctor** `get("Type")`
- **ctor** `get("Cover")`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray("Types")`
- **ctor** `getAsJsonArray("Weight")`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(environmentId)`
- **method** `new HeightThresholdCoordinateCondition(interpreter)`
- **method** `CaveNodeType load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `IDoubleRange loadChildCountBounds()`  
  _protected_
- **method** `CaveNodeType.CaveNodeChildEntry[] loadChildren()`  
  _protected_
- **method** `CaveNodeType.CaveNodeCoverEntry[] loadCovers()`  
  _protected_
- **method** `int loadEnvironment()`  
  _protected_
- **method** `IWeightedMap<BlockFluidEntry> loadFillings()`  
  _protected_
- **method** `ICoordinateCondition loadHeightCondition()`  
  _protected_
- **method** `CavePrefabContainer loadPrefabs()`  
  _protected_
- **method** `int loadPriority()`  
  _protected_
- **method** `CaveNodeShapeEnum.CaveNodeShapeGenerator loadShapeGenerator()`  
  _protected_
- **ctor** `matchContext(this.json, "Prefabs")`
- **method** `new MatchException(null, null)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_LOADING_ENVIRONMENT`  
  _final_
- `String ERROR_UNKNOWN_SHAPE_NAME`  
  _final_
- `String ERROR_UNKOWN_CONSTRUCTOR_NODE_SHAPE`  
  _final_
- `String KEY_CHILD_COUNT_BOUNDS`  
  _final_
- `String KEY_CHILDREN`  
  _final_
- `String KEY_COVER`  
  _final_
- `String KEY_ENVIRONMENT`  
  _final_
- `String KEY_FILLING`  
  _final_
- `String KEY_FILLING_TYPES`  
  _final_
- `String KEY_FILLING_WEIGHT`  
  _final_
- `String KEY_HEIGHT_THRESHOLDS`  
  _final_
- `String KEY_PREFABS`  
  _final_
- `String KEY_PRIORITY`  
  _final_
- `String KEY_TYPE`  
  _final_
- `String SEED_CHILD_ENTRY_SUFFIX`  
  _final_
- `String SEED_COVER_SUFFIX`  
  _final_

