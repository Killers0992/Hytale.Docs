# component/spatial/MortonCode.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/MortonCode.java`

## Types

### class `MortonCode`

```java
public class MortonCode
```

#### Fields

- `int BITS_PER_AXIS`  
  _final_
- `long ix`
- `long iy`
- `long iz`
- `long MAX_COORD`  
  _final_
- `double nx`
- `double ny`
- `double nz`
- `return value`

#### Methods / Constructors

- **method** `long encode(double x, double y, double z, double minX, double minY, double minZ, double maxX, double maxY, double maxZ)`  
  _static_
- **ctor** `expandBits(x)`
- **ctor** `expandBits(y)`
- **ctor** `expandBits(z)`
- **method** `long expandBits(long value)`  
  _static_
- **method** `return interleaveBits(ix, iy, iz)`
- **method** `long interleaveBits(long x, long y, long z)`  
  _static_

