# server/worldgen/cave/CaveNodeType$CaveNodeCoverEntry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/CaveNodeType$CaveNodeCoverEntry.java`

## Types

### class `CaveNodeCoverEntry`

```java
public class CaveNodeCoverEntry
```

#### Fields

- `ICoordinateCondition densityCondition`  
  _final_
- `CaveNodeCoverEntry[] EMPTY_ARRAY`  
  _final_
- `Entry[] EMPTY_ARRAY`  
  _final_
- `IWeightedMap<Entry> entries`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `int offset`  
  _final_
- `IBlockFluidCondition parentCondition`  
  _final_
- `CaveNodeType.CaveNodeCoverType type`  
  _final_

#### Methods / Constructors

- **method** `public CaveNodeCoverEntry(@Nonnull IWeightedMap<Entry> entries, @Nonnull ICoordinateRndCondition heightCondition, @Nonnull ICoordinateCondition mapCondition, @Nonnull ICoordinateCondition densityCondition, @Nonnull IBlockFluidCondition parentCondition, @Nonnull CaveNodeType.CaveNodeCoverType type)`
- **method** `public Entry(BlockFluidEntry entry, int offset)`
- **method** `Entry get(Random random)`  
  _public_
- **ctor** `get(random)`
- **method** `ICoordinateCondition getDensityCondition()`  
  _public_
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `ICoordinateRndCondition getHeightCondition()`  
  _public_
- **method** `ICoordinateCondition getMapCondition()`  
  _public_
- **method** `int getOffset()`  
  _public_
- **method** `IBlockFluidCondition getParentCondition()`  
  _public_
- **method** `CaveNodeType.CaveNodeCoverType getType()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Entry`

```java
static class Entry
```

#### Fields

- `Entry[] EMPTY_ARRAY`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `int offset`  
  _final_

#### Methods / Constructors

- **method** `public Entry(BlockFluidEntry entry, int offset)`
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `int getOffset()`  
  _public_
- **method** `String toString()`  
  _public_

