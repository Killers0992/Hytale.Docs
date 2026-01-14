# server/worldgen/util/NoiseBlockArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/util/NoiseBlockArray.java`

## Types

### class `NoiseBlockArray`

```java
public class NoiseBlockArray
```

#### Fields

- `BlockFluidEntry blockEntry`  
  _final_
- `String blockName`  
  _final_
- `NoiseBlockArray EMPTY`  
  _final_
- `Entry[] entries`  
  _final_
- `Entry entry`
- `Entry entry`
- `Entry entry`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int i`
- `int i`
- `NoiseProperty noise`  
  _final_
- `IDoubleCoordinateSupplier2d noiseSupplier`  
  _final_
- `int repetitions`
- `int repetitions`
- `IDoubleRange repetitions`  
  _final_
- `int result`
- `return result`
- `NoiseBlockArray that`
- `return true`
- `return true`

#### Methods / Constructors

- **method** `public Entry(String blockName, BlockFluidEntry blockEntry, IDoubleRange repetitions, @Nonnull NoiseProperty noise)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(entry.noiseSupplier)`
- **ctor** `for(int i = 0; i < this.entries.length; i++)`
- **ctor** `for(int i = this.entries.length - 1; i >= 0; i--)`
- **method** `BlockFluidEntry getBlockEntry()`  
  _public_
- **method** `String getBlockName()`  
  _public_
- **method** `BlockFluidEntry getBottomBlockAt(int seed, double x, double z)`  
  _public_
- **method** `Entry[] getEntries()`  
  _public_
- **ctor** `getRepetitions(seed, x, z)`
- **ctor** `getRepetitions(seed, x, z)`
- **method** `int getRepetitions(int seed, double x, double z)`  
  _public_
- **method** `BlockFluidEntry getTopBlockAt(int seed, double x, double z)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `if(repetitions > 0)`
- **ctor** `if(repetitions > 0)`
- **method** `new NoiseBlockArray(new Entry[0])`
- **method** `public NoiseBlockArray(Entry[] entries)`
- **ctor** `requireNonNull(noise)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Entry`

```java
static class Entry
```

#### Fields

- `BlockFluidEntry blockEntry`  
  _final_
- `String blockName`  
  _final_
- `Entry entry`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `NoiseProperty noise`  
  _final_
- `IDoubleCoordinateSupplier2d noiseSupplier`  
  _final_
- `IDoubleRange repetitions`  
  _final_
- `int result`
- `return result`
- `return true`

#### Methods / Constructors

- **method** `public Entry(String blockName, BlockFluidEntry blockEntry, IDoubleRange repetitions, @Nonnull NoiseProperty noise)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(entry.noiseSupplier)`
- **method** `BlockFluidEntry getBlockEntry()`  
  _public_
- **method** `String getBlockName()`  
  _public_
- **method** `int getRepetitions(int seed, double x, double z)`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **ctor** `requireNonNull(noise)`
- **method** `String toString()`  
  _public_

