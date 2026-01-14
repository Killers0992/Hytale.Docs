# procedurallib/supplier/FloatRangeNoiseSupplier.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/supplier/FloatRangeNoiseSupplier.java`

## Types

### class `FloatRangeNoiseSupplier`

```java
public class FloatRangeNoiseSupplier implements IFloatCoordinateSupplier /* */
```

#### Fields

- `NoiseProperty noiseProperty`  
  _final_
- `IFloatRange range`  
  _final_
- `IDoubleCoordinateSupplier2d supplier2d`  
  _final_
- `IDoubleCoordinateSupplier3d supplier3d`  
  _final_

#### Methods / Constructors

- **method** `public FloatRangeNoiseSupplier(IFloatRange range, @Nonnull NoiseProperty noiseProperty)`
- **method** `float get(int seed, double x, double y)`  
  _public_
- **method** `float get(int seed, double x, double y, double z)`  
  _public_
- **ctor** `getValue(seed, x, y, this.supplier2d)`
- **ctor** `getValue(seed, x, y, z, this.supplier3d)`
- **ctor** `requireNonNull(noiseProperty)`
- **ctor** `requireNonNull(noiseProperty)`
- **method** `String toString()`  
  _public_

