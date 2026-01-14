# server/worldgen/loader/container/CoverContainerJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/container/CoverContainerJsonLoader.java`

## Types

### class `CoverContainerJsonLoader`

```java
public class CoverContainerJsonLoader extends JsonLoader<SeedStringResource, CoverContainer> /* */
```

#### Fields

- `LongSet biomeSet`
- `ResolvedBlockArray blockArray`
- `BlockFluidEntry blockEntry`
- `WeightedMap.Builder<CoverContainer.CoverContainerEntry.CoverContainerEntryPart> builder`
- `ConstantBlockFluidCondition constantBlockFluidCondition`
- `CoverContainer.CoverContainerEntry[] coverContainerEntries`
- `JsonArray coversArray`
- `JsonObject coversObject`
- `JsonObject coversObject`
- `DefaultCoordinateRndCondition defaultCoordinateRndCondition`
- `double density`
- `return density`
- `CoverContainer.CoverContainerEntry.CoverContainerEntryPart entry`
- `String ERROR_NO_ENTRIES`  
  _final_
- `String ERROR_NO_TYPE`  
  _final_
- `String ERROR_OFFSETS_ARRAY_SIZE`  
  _final_
- `String ERROR_WEIGHTS_ARRAY_SIZE`  
  _final_
- `HashSetBlockFluidCondition hashSetBlockFluidCondition`
- `HeightCondition heightCondition`
- `int i`
- `int i`
- `int i`
- `String KEY_ENTRY_DENSITY`  
  _final_
- `String KEY_ENTRY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_
- `String KEY_ENTRY_OFFSET`  
  _final_
- `String KEY_ENTRY_ON_WATER`  
  _final_
- `String KEY_ENTRY_PARENT`  
  _final_
- `String KEY_ENTRY_TYPE`  
  _final_
- `String KEY_ENTRY_WEIGHT`  
  _final_
- `< length`
- `int offset`
- `int offset`
- `JsonArray offsetArray`
- `JsonElement offsetElement`
- `int[] offsets`
- `int[] offsets`
- `return offsets`
- `ResolvedBlockArray types`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **method** `new CoverContainer(coverContainerEntries)`
- **method** `public CoverContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `CoverContainerEntryPart(blockEntry, offset)`
- **method** `public CoverContainerJsonLoader(SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `fill(offsets, 0)`
- **ctor** `fill(offsets, offset)`
- **ctor** `for(int i = 0; i < coverContainerEntries.length; i++)`
- **ctor** `for(int i = 0; i < types.size()`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `get("Offset")`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsJsonObject()`
- **ctor** `getAsJsonObject()`
- **ctor** `getEntrySet()`
- **method** `new HashSetBlockFluidCondition(biomeSet)`
- **method** `new IllegalArgumentException("Could not find type array for cover container! Keyword: Type")`
- **method** `new IllegalArgumentException("Weight array size does not equal size of types array")`
- **method** `new IllegalArgumentException("There are no blocks in this cover container!")`
- **method** `new IllegalArgumentException("Offset array size does not equal size of types array")`
- **method** `CoverContainer load()`  
  _public_
- **ctor** `load()`
- **method** `CoverContainer.CoverContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `double loadDensity()`  
  _protected_
- **method** `IWeightedMap<CoverContainer.CoverContainerEntry.CoverContainerEntryPart> loadEntries()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightCondition()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `int[] loadOffsetArray(int length)`  
  _protected_
- **method** `boolean loadOnWater()`  
  _protected_
- **method** `IBlockFluidCondition loadParents()`  
  _protected_
- **ctor** `put(entry, weight)`
- **ctor** `super(seed, dataFolder, json)`

### class `CoverContainerEntryJsonLoader`

```java
static class CoverContainerEntryJsonLoader extends JsonLoader<SeedStringResource, CoverContainer.CoverContainerEntry>
```

#### Fields

- `LongSet biomeSet`
- `ResolvedBlockArray blockArray`
- `BlockFluidEntry blockEntry`
- `WeightedMap.Builder<CoverContainer.CoverContainerEntry.CoverContainerEntryPart> builder`
- `ConstantBlockFluidCondition constantBlockFluidCondition`
- `DefaultCoordinateRndCondition defaultCoordinateRndCondition`
- `double density`
- `return density`
- `CoverContainer.CoverContainerEntry.CoverContainerEntryPart entry`
- `HashSetBlockFluidCondition hashSetBlockFluidCondition`
- `HeightCondition heightCondition`
- `int i`
- `int i`
- `< length`
- `int offset`
- `int offset`
- `JsonArray offsetArray`
- `JsonElement offsetElement`
- `int[] offsets`
- `int[] offsets`
- `return offsets`
- `ResolvedBlockArray types`
- `double weight`
- `JsonArray weights`

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CoverContainerEntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `CoverContainerEntryPart(blockEntry, offset)`
- **ctor** `fill(offsets, 0)`
- **ctor** `fill(offsets, offset)`
- **ctor** `for(int i = 0; i < types.size()`
- **ctor** `for(int i = 0; i < length; i++)`
- **ctor** `get("Offset")`
- **ctor** `getAsDouble()`
- **ctor** `getAsDouble()`
- **ctor** `getAsInt()`
- **ctor** `getAsInt()`
- **ctor** `getAsJsonArray()`
- **ctor** `getEntrySet()`
- **method** `new HashSetBlockFluidCondition(biomeSet)`
- **method** `new IllegalArgumentException("Could not find type array for cover container! Keyword: Type")`
- **method** `new IllegalArgumentException("Weight array size does not equal size of types array")`
- **method** `new IllegalArgumentException("There are no blocks in this cover container!")`
- **method** `new IllegalArgumentException("Offset array size does not equal size of types array")`
- **method** `CoverContainer.CoverContainerEntry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `load()`
- **method** `double loadDensity()`  
  _protected_
- **method** `IWeightedMap<CoverContainer.CoverContainerEntry.CoverContainerEntryPart> loadEntries()`  
  _protected_
- **method** `ICoordinateRndCondition loadHeightCondition()`  
  _protected_
- **method** `ICoordinateCondition loadMapCondition()`  
  _protected_
- **method** `int[] loadOffsetArray(int length)`  
  _protected_
- **method** `boolean loadOnWater()`  
  _protected_
- **method** `IBlockFluidCondition loadParents()`  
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
- `String ERROR_OFFSETS_ARRAY_SIZE`  
  _final_
- `String ERROR_WEIGHTS_ARRAY_SIZE`  
  _final_
- `String KEY_ENTRY_DENSITY`  
  _final_
- `String KEY_ENTRY_HEIGHT_THRESHOLD`  
  _final_
- `String KEY_ENTRY_NOISE_MASK`  
  _final_
- `String KEY_ENTRY_OFFSET`  
  _final_
- `String KEY_ENTRY_ON_WATER`  
  _final_
- `String KEY_ENTRY_PARENT`  
  _final_
- `String KEY_ENTRY_TYPE`  
  _final_
- `String KEY_ENTRY_WEIGHT`  
  _final_

