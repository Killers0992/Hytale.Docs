# server/worldgen/container/WaterContainer$Entry.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/container/WaterContainer$Entry.java`

## Types

### class `Entry`

```java
public class Entry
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

