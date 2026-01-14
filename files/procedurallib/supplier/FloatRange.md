# procedurallib/supplier/FloatRange.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/procedurallib/supplier/FloatRange.java`

## Types

### class `FloatRange`

```java
public class FloatRange
```

#### Fields

- `float min`  
  _final_
- `Constant ONE`  
  _final_
- `float range`  
  _final_
- `float result`  
  _final_
- `Constant ZERO`  
  _final_

#### Methods / Constructors

- **method** `new Constant(0.0F)`
- **method** `new Constant(1.0F)`
- **method** `public Constant(float result)`
- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `getAsFloat()`
- **method** `float getMin()`  
  _public_
- **method** `float getRange()`  
  _public_
- **method** `float getResult()`  
  _public_
- **method** `float getValue(float v)`  
  _public_
- **method** `float getValue(FloatSupplier supplier)`  
  _public_
- **method** `float getValue(Random random)`  
  _public_
- **method** `float getValue(int seed, double x, double y, IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `float getValue(int seed, double x, double y, double z, IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **method** `float getValue(float v)`  
  _public_
- **method** `float getValue(@Nonnull FloatSupplier supplier)`  
  _public_
- **method** `float getValue(@Nonnull Random random)`  
  _public_
- **method** `float getValue(int seed, double x, double y, @Nonnull IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `float getValue(int seed, double x, double y, double z, @Nonnull IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **method** `public Normal(float min, float max)`
- **method** `String toString()`  
  _public_
- **method** `String toString()`  
  _public_

### class `Constant`

```java
static class Constant implements IFloatRange
```

#### Fields

- `float result`  
  _final_

#### Methods / Constructors

- **method** `public Constant(float result)`
- **method** `float getResult()`  
  _public_
- **method** `float getValue(float v)`  
  _public_
- **method** `float getValue(FloatSupplier supplier)`  
  _public_
- **method** `float getValue(Random random)`  
  _public_
- **method** `float getValue(int seed, double x, double y, IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `float getValue(int seed, double x, double y, double z, IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **method** `String toString()`  
  _public_

### class `Normal`

```java
static class Normal implements IFloatRange
```

#### Fields

- `float min`  
  _final_
- `float range`  
  _final_

#### Methods / Constructors

- **ctor** `get(seed, x, y)`
- **ctor** `get(seed, x, y, z)`
- **ctor** `getAsFloat()`
- **method** `float getMin()`  
  _public_
- **method** `float getRange()`  
  _public_
- **method** `float getValue(float v)`  
  _public_
- **method** `float getValue(@Nonnull FloatSupplier supplier)`  
  _public_
- **method** `float getValue(@Nonnull Random random)`  
  _public_
- **method** `float getValue(int seed, double x, double y, @Nonnull IDoubleCoordinateSupplier2d supplier)`  
  _public_
- **method** `float getValue(int seed, double x, double y, double z, @Nonnull IDoubleCoordinateSupplier3d supplier)`  
  _public_
- **method** `public Normal(float min, float max)`
- **method** `String toString()`  
  _public_

