# procedurallib/supplier/DoubleRangeNoiseSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/supplier/DoubleRangeNoiseSupplier.java`

## Types

### class `DoubleRangeNoiseSupplier`

```java
public class DoubleRangeNoiseSupplier implements IDoubleCoordinateSupplier /* */
```

#### Fields

- `NoiseProperty noiseProperty`  
  _final_
- `IDoubleRange range`  
  _final_
- `IDoubleCoordinateSupplier2d supplier2d`  
  _final_
- `IDoubleCoordinateSupplier3d supplier3d`  
  _final_

#### Methods / Constructors

- **method** `public DoubleRangeNoiseSupplier(IDoubleRange range, @Nonnull NoiseProperty noiseProperty)`
- **method** `double get(int seed, double x, double y)`  
  _public_
- **method** `double get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `getValue(seed, x, y, this.supplier2d)`
- **ctor** `getValue(seed, x, y, z, this.supplier3d)`
- **ctor** `requireNonNull(noiseProperty)`
- **ctor** `requireNonNull(noiseProperty)`
- **method** `String toString()`  
  _public_

