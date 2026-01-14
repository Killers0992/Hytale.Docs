# procedurallib/supplier/DoubleRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/supplier/DoubleRange.java`

## Types

### class `DoubleRange`

```java
public class DoubleRange
```

#### Fields

- `double alpha`
- `int i`
- `double max`
- `double min`  
  _final_
- `double min`
- `Constant ONE`  
  _final_
- `double range`  
  _final_
- `double range`
- `double result`  
  _final_
- `double[] thresholds`  
  _final_
- `double valueMax`
- `double valueMin`
- `double[] values`  
  _final_
- `Constant ZERO`  
  _final_

#### Methods / Constructors

- **method** `new Constant(0.0D)`
- **method** `new Constant(1.0D)`
- **method** `public Constant(double result)`
- **ctor** `for(int i = 0; i < this.thresholds.length; i++)`
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `getAsDouble()`
- **method** `double getMin()`  
  _public_
- **method** `double getRange()`  
  _public_
- **method** `double getResult()`  
  _public_
- **method** `double getValue(double v)`  
  _public_
- **method** `double getValue(DoubleSupplier supplier)`  
  _public_
- **method** `double getValue(Random random)`  
  _public_
- **method** `double getValue(int seed, double x, double y, IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `double getValue(int seed, double x, double y, double z, IDoubleCoordinateSupplier3d supplier)`  
  _public_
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
- **method** `public Normal(double min, double max)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Constant`

```java
static class Constant implements IDoubleRange
```

#### Fields

- `double result`  
  _final_

#### Methods / Constructors

- **method** `public Constant(double result)`
- **method** `double getResult()`  
  _public_
- **method** `double getValue(double v)`  
  _public_
- **method** `double getValue(DoubleSupplier supplier)`  
  _public_
- **method** `double getValue(Random random)`  
  _public_
- **method** `double getValue(int seed, double x, double y, IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `double getValue(int seed, double x, double y, double z, IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **method** `String toString()`  
  _public_

### class `Normal`

```java
static class Normal implements IDoubleRange
```

#### Fields

- `double min`  
  _final_
- `double range`  
  _final_

#### Methods / Constructors

- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `getAsDouble()`
- **method** `double getMin()`  
  _public_
- **method** `double getRange()`  
  _public_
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
- **method** `public Normal(double min, double max)`
- **method** `String toString()`  
  _public_

### class `Multiple`

```java
static class Multiple implements IDoubleRange /* */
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

