# procedurallib/supplier/DoubleRange$Multiple.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/supplier/DoubleRange$Multiple.java`

## Types

### class `Multiple`

```java
public class Multiple implements IDoubleRange /* */
```

#### Fields

- `double alpha`
- `int i`
- `double max`
- `double min`
- `double range`
- `double[] thresholds`  
  _final_
- `double valueMax`
- `double valueMin`
- `double[] values`  
  _final_

#### Methods / Constructors

- **ctor** `for(int i = 0; i < this.thresholds.length; i++)`
- **method** `double getValue(double v)`  
  _public_
- **method** `double getValue(@Nonnull DoubleSupplier supplier)`  
  _public_
- **method** `double getValue(@Nonnull Random random)`  
  _public_
- **method** `double getValue(int seed, double x, double y, @Nonnull IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `double getValue(int seed, double x, double y, double z, @Nonnull IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **ctor** `if(v < max)`
- **method** `public Multiple(double[] thresholds, double[] values)`
- **method** `String toString()`  
  _public_

