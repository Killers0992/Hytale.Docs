# server/worldgen/loader/cave/CaveNodeCoverEntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/cave/CaveNodeCoverEntryJsonLoader.java`

## Types

### class `CaveNodeCoverEntryJsonLoader`

```java
public class CaveNodeCoverEntryJsonLoader extends JsonLoader<SeedStringResource, CaveNodeType.CaveNodeCoverEntry> /* */
```

#### Fields

- `CaveNodeType.CaveNodeCoverType anchorType`
- `return anchorType`
- `ResolvedBlockArray blockArray`
- `BlockFluidEntry blockEntry`
- `LongSet blockSet`
- `WeightedMap.Builder<CaveNodeType.CaveNodeCoverEntry.Entry> builder`
- `IBlockFluidCondition DEFAULT_PARENT_MASK`  
  _final_
- `DefaultCoordinateCondition defaultCoordinateCondition`
- `DefaultCoordinateRndCondition defaultCoordinateRndCondition`
- `CaveNodeType.CaveNodeCoverEntry.Entry entry`
- `String ERROR_NO_ENTRIES`  
  _final_
- `String ERROR_NO_TYPE`  
  _final_
- `String ERROR_WEIGHTS_ARRAY_SIZE`  
  _final_
- `HashSetBlockFluidCondition hashSetBlockFluidCondition`
- `HeightCondition heightCondition`
- `int i`
- `String KEY_ANCHOR_TYPE`  
  _final_
- `String KEY_DENSITY`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_TYPE`  
  _final_
- `String KEY_WEIGHT`  
  _final_
- `int offset`
- `int offset`
- `return offset`
- `IBlockFluidCondition parentMask`
- `RandomCoordinateCondition randomCoordinateCondition`
- `ResolvedBlockArray types`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CaveNodeCoverEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `Entry(blockEntry, offset)`
- **ctor** `for(int i = 0; i < types.size()`
- **ctor** `getAsDouble()`
- **ctor** `getAsInt()`
- **ctor** `getEntrySet()`
- **method** `new HashSetBlockFluidCondition(blockSet)`
- **method** `new IllegalArgumentException("Could not find type array for cave cover container! Keyword: Type")`
- **method** `new IllegalArgumentException("Weight array size does not equal size of types array")`
- **method** `new IllegalArgumentException("There are no blocks in this cover container!")`
- **method** `CaveNodeType.CaveNodeCoverEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `CaveNodeType.CaveNodeCoverType loadAnchorType()`  
  _protected_
- **method** `ICoordinateCondition loadDensityCondition()`  
  _protected_
- **method** `IWeightedMap<CaveNodeType.CaveNodeCoverEntry.Entry> loadEntries()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightCondition()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **ctor** `loadOffset()`
- **method** `int loadOffset()`  
  _protected_
- **method** `IBlockFluidCondition loadParentCondition()`  
  _protected_
- **ctor** `put(entry, weight)`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_NO_ENTRIES`  
  _final_
- `String ERROR_NO_TYPE`  
  _final_
- `String ERROR_WEIGHTS_ARRAY_SIZE`  
  _final_
- `String KEY_ANCHOR_TYPE`  
  _final_
- `String KEY_DENSITY`  
  _final_
- `String KEY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_NOISE_MASK`  
  _final_
- `String KEY_OFFSET`  
  _final_
- `String KEY_PARENT`  
  _final_
- `String KEY_TYPE`  
  _final_
- `String KEY_WEIGHT`  
  _final_

