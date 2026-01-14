# server/worldgen/loader/util/NoiseBlockArrayJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/util/NoiseBlockArrayJsonLoader.java`

## Types

### class `NoiseBlockArrayJsonLoader`

```java
public class NoiseBlockArrayJsonLoader extends JsonLoader<SeedStringResource, NoiseBlockArray> /* */
```

#### Fields

- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `String blockName`
- `String blockName`
- `NoiseBlockArray.Entry[] entries`
- `JsonArray entriesArray`
- `JsonElement entriesElement`
- `String ERROR_ENTRY_FAIL`  
  _final_
- `String ERROR_NO_ENTRIES`  
  _final_
- `int i`
- `int i`
- `int index`
- `BlockPattern.BlockEntry key`
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_REPEAT`  
  _final_
- `String KEY_ENTRY_REPEAT_NOISE`  
  _final_
- `String KEY_ENTRY_TYPE`  
  _final_
- `NoiseProperty noise`
- `NoiseProperty noise`
- `return noise`
- `String[] parts`
- `int repetitions`
- `IDoubleRange repetitions`
- `String str`

#### Methods / Constructors

- **method** `new BlockFluidEntry(0, 0, i)`
- **ctor** `catch(Throwable e)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `decode(name)`
- **ctor** `Entry(blockName, blockEntry, repetitions, noise)`
- **method** `public EntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `new Error("BlockLayer does not exist in BlockTypes", e)`
- **ctor** `for(int i = 0; i < entriesArray.size()`
- **ctor** `get("Entries")`
- **ctor** `getAsJsonArray()`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(str)`
- **method** `new IllegalArgumentException("Could not find entries in block array. Keyword: Entries")`
- **method** `new IllegalArgumentException("Unknown key! " + str)`
- **method** `NoiseBlockArray load()`  
  _public_
- **ctor** `load()`
- **method** `NoiseBlockArray.Entry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **method** `NoiseBlockArray.Entry loadEntry(JsonElement element, int i)`  
  _protected_
- **ctor** `loadNoise()`
- **method** `NoiseProperty loadNoise()`  
  _protected_
- **ctor** `loadRepetitions()`
- **method** `IDoubleRange loadRepetitions()`  
  _protected_
- **method** `new NoiseBlockArray(entries)`
- **method** `public NoiseBlockArrayJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **ctor** `parseInt(parts[1])`
- **ctor** `resolveBlockId(blockName)`
- **ctor** `resolveBlockId(blockName)`
- **method** `BlockFluidEntry resolveBlockId(@Nonnull String name)`  
  _protected_
- **ctor** `split(":")`

### interface `Constants`

```java
static interface Constants
```

#### Fields

- `String ERROR_ENTRY_FAIL`  
  _final_
- `String ERROR_NO_ENTRIES`  
  _final_
- `String KEY_ENTRIES`  
  _final_
- `String KEY_ENTRY_REPEAT`  
  _final_
- `String KEY_ENTRY_REPEAT_NOISE`  
  _final_
- `String KEY_ENTRY_TYPE`  
  _final_

### class `EntryJsonLoader`

```java
static class EntryJsonLoader extends JsonLoader<SeedStringResource, NoiseBlockArray.Entry>
```

#### Fields

- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `String blockName`
- `String blockName`
- `int i`
- `int index`
- `BlockPattern.BlockEntry key`
- `NoiseProperty noise`
- `NoiseProperty noise`
- `return noise`
- `String[] parts`
- `int repetitions`
- `IDoubleRange repetitions`
- `String str`

#### Methods / Constructors

- **method** `new BlockFluidEntry(0, 0, i)`
- **ctor** `catch(IllegalArgumentException e)`
- **ctor** `decode(name)`
- **ctor** `Entry(blockName, blockEntry, repetitions, noise)`
- **method** `public EntryJsonLoader(@Nonnull SeedString<SeedStringResource> seed, Path dataFolder, JsonElement json)`
- **method** `new Error("BlockLayer does not exist in BlockTypes", e)`
- **ctor** `getAsString()`
- **ctor** `getAsString()`
- **ctor** `getIndex(str)`
- **method** `new IllegalArgumentException("Unknown key! " + str)`
- **method** `NoiseBlockArray.Entry load()`  
  _public_
- **ctor** `load()`
- **ctor** `load()`
- **ctor** `loadNoise()`
- **method** `NoiseProperty loadNoise()`  
  _protected_
- **ctor** `loadRepetitions()`
- **method** `IDoubleRange loadRepetitions()`  
  _protected_
- **ctor** `parseInt(parts[1])`
- **ctor** `resolveBlockId(blockName)`
- **ctor** `resolveBlockId(blockName)`
- **method** `BlockFluidEntry resolveBlockId(@Nonnull String name)`  
  _protected_
- **ctor** `split(":")`

