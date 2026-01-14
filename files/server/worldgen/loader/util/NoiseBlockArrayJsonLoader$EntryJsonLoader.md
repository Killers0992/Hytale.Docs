# server/worldgen/loader/util/NoiseBlockArrayJsonLoader$EntryJsonLoader.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/loader/util/NoiseBlockArrayJsonLoader$EntryJsonLoader.java`

## Types

### class `EntryJsonLoader`

```java
public class EntryJsonLoader extends JsonLoader<SeedStringResource, NoiseBlockArray.Entry> /* */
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

