# server/worldgen/container/CoverContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/CoverContainer.java`

## Types

### class `CoverContainer`

```java
public class CoverContainer
```

#### Fields

- `double coverDensity`  
  _final_
- `CoverContainerEntryPart[] EMPTY_ARRAY`  
  _final_
- `CoverContainerEntryPart[] EMPTY_ARRAY`  
  _final_
- `CoverContainerEntry[] entries`  
  _final_
- `IWeightedMap<CoverContainerEntryPart> entries`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `int offset`  
  _final_
- `int offset`  
  _final_
- `boolean onWater`  
  _final_
- `IBlockFluidCondition parentCondition`  
  _final_

#### Methods / Constructors

- **method** `public CoverContainer(CoverContainerEntry[] entries)`
- **method** `public CoverContainerEntry(IWeightedMap<CoverContainerEntryPart> entries, ICoordinateCondition mapCondition, ICoordinateRndCondition heightCondition, IBlockFluidCondition parentCondition, double coverDensity, boolean onWater)`
- **method** `public CoverContainerEntryPart(BlockFluidEntry entry, int offset)`
- **method** `public CoverContainerEntryPart(BlockFluidEntry entry, int offset)`
- **method** `CoverContainerEntryPart get(Random random)`  
  _public_
- **ctor** `get(random)`
- **method** `double getCoverDensity()`  
  _public_
- **method** `CoverContainerEntry[] getEntries()`  
  _public_
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `ICoordinateRndCondition getHeightCondition()`  
  _public_
- **method** `ICoordinateCondition getMapCondition()`  
  _public_
- **method** `int getOffset()`  
  _public_
- **method** `int getOffset()`  
  _public_
- **method** `IBlockFluidCondition getParentCondition()`  
  _public_
- **method** `boolean isOnWater()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `CoverContainerEntry`

```java
static class CoverContainerEntry
```

#### Fields

- `double coverDensity`  
  _final_
- `CoverContainerEntryPart[] EMPTY_ARRAY`  
  _final_
- `IWeightedMap<CoverContainerEntryPart> entries`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `ICoordinateRndCondition heightCondition`  
  _final_
- `ICoordinateCondition mapCondition`  
  _final_
- `int offset`  
  _final_
- `boolean onWater`  
  _final_
- `IBlockFluidCondition parentCondition`  
  _final_

#### Methods / Constructors

- **method** `public CoverContainerEntry(IWeightedMap<CoverContainerEntryPart> entries, ICoordinateCondition mapCondition, ICoordinateRndCondition heightCondition, IBlockFluidCondition parentCondition, double coverDensity, boolean onWater)`
- **method** `public CoverContainerEntryPart(BlockFluidEntry entry, int offset)`
- **method** `CoverContainerEntryPart get(Random random)`  
  _public_
- **ctor** `get(random)`
- **method** `double getCoverDensity()`  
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
- **method** `boolean isOnWater()`  
  _public_
- **method** `String toString()`  
  _public_

### class `CoverContainerEntryPart`

```java
static class CoverContainerEntryPart
```

#### Fields

- `CoverContainerEntryPart[] EMPTY_ARRAY`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `int offset`  
  _final_

#### Methods / Constructors

- **method** `public CoverContainerEntryPart(BlockFluidEntry entry, int offset)`
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `int getOffset()`  
  _public_

### class `CoverContainerEntryPart`

```java
static class CoverContainerEntryPart
```

#### Fields

- `CoverContainerEntryPart[] EMPTY_ARRAY`  
  _final_
- `BlockFluidEntry entry`  
  _final_
- `int offset`  
  _final_

#### Methods / Constructors

- **method** `public CoverContainerEntryPart(BlockFluidEntry entry, int offset)`
- **method** `BlockFluidEntry getEntry()`  
  _public_
- **method** `int getOffset()`  
  _public_
- **method** `String toString()`  
  _public_

