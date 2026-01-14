# server/worldgen/container/WaterContainer.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/WaterContainer.java`

## Types

### class `WaterContainer`

```java
public class WaterContainer
```

#### Fields

- `int block`  
  _final_
- `Entry[] EMPTY_ARRAY`  
  _final_
- `Entry[] entries`  
  _final_
- `int fluid`  
  _final_
- `ICoordinateCondition mask`  
  _final_
- `int max`
- `IDoubleCoordinateSupplier max`  
  _final_
- `int min`
- `IDoubleCoordinateSupplier min`  
  _final_
- `int NO_WATER_AT_COORDINATED`  
  _final_
- `int totalMax`
- `return totalMax`

#### Methods / Constructors

- **method** `public Entry(int block, int fluid, IDoubleCoordinateSupplier min, IDoubleCoordinateSupplier max, ICoordinateCondition mask)`
- **ctor** `eval(seed, x, z)`
- **ctor** `for(Entry entry : this.entries)`
- **method** `int getBlock()`  
  _public_
- **method** `Entry[] getEntries()`  
  _public_
- **method** `int getFluid()`  
  _public_
- **ctor** `getMax(seed, x, z)`
- **method** `int getMax(int seed, int x, int z)`  
  _public_
- **method** `IDoubleCoordinateSupplier getMax()`  
  _public_
- **method** `int getMaxHeight(int seed, int x, int z)`  
  _public_
- **ctor** `getMin(seed, x, z)`
- **method** `int getMin(int seed, int x, int z)`  
  _public_
- **method** `IDoubleCoordinateSupplier getMin()`  
  _public_
- **method** `boolean hasEntries()`  
  _public_
- **method** `boolean isValidWaterHeight(int height)`  
  _static_
- **ctor** `return(height > 0)`
- **ctor** `return(this.entries.length != 0)`
- **method** `boolean shouldPopulate(int seed, int x, int z)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public WaterContainer(Entry[] entries)`

### class `Entry`

```java
static class Entry
```

#### Fields

- `int block`  
  _final_
- `Entry[] EMPTY_ARRAY`  
  _final_
- `int fluid`  
  _final_
- `ICoordinateCondition mask`  
  _final_
- `IDoubleCoordinateSupplier max`  
  _final_
- `IDoubleCoordinateSupplier min`  
  _final_

#### Methods / Constructors

- **method** `public Entry(int block, int fluid, IDoubleCoordinateSupplier min, IDoubleCoordinateSupplier max, ICoordinateCondition mask)`
- **ctor** `eval(seed, x, z)`
- **method** `int getBlock()`  
  _public_
- **method** `int getFluid()`  
  _public_
- **method** `int getMax(int seed, int x, int z)`  
  _public_
- **method** `IDoubleCoordinateSupplier getMax()`  
  _public_
- **method** `int getMin(int seed, int x, int z)`  
  _public_
- **method** `IDoubleCoordinateSupplier getMin()`  
  _public_
- **method** `boolean shouldPopulate(int seed, int x, int z)`  
  _public_
- **method** `String toString()`  
  _public_

