# math/iterator/BlockIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/iterator/BlockIterator.java`

## Types

### class `BlockIterator`

```java
final class BlockIterator
```

#### Fields

- `int bx`
- `int bx`
- `double dx`
- `double dx`
- `double dy`
- `double dy`
- `double dz`
- `double dz`
- `return false`
- `return false`
- `double maxDistance`
- `double maxDistance`
- `double pt`
- `double pt`
- `double px`
- `double px`
- `double qx`
- `double qx`
- `double qy`
- `double qy`
- `double qz`
- `double qz`
- `double ROUNDING_ERROR`  
  _final_
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double t`
- `double tFar`
- `return tFar`
- `return true`
- `return true`
- `double TWO_POWER_52`  
  _final_
- `double u`
- `double u`
- `double u`
- `double u`
- `double u`
- `double u`
- `double v`
- `double v`
- `double v`
- `double v`
- `double v`
- `double v`
- `long y`
- `return y`

#### Methods / Constructors

- **method** `double abs(double x)`  
  _static_
- **method** `boolean accept(int param1Int1, int param1Int2, int param1Int3, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6)`
- **method** `boolean accept(int param1Int1, int param1Int2, int param1Int3, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, T param1T)`
- **method** `private BlockIterator()`
- **ctor** `checkParameters(sx, sy, sz, dx, dy, dz)`
- **ctor** `checkParameters(sx, sy, sz, dx, dy, dz)`
- **method** `void checkParameters(double sx, double sy, double sz, double dx, double dy, double dz)`  
  _static_
- **method** `boolean eq(double a, double b)`  
  _static_
- **ctor** `fastFloor(sz)`
- **ctor** `fastFloor(sz)`
- **method** `long fastFloor(double x)`  
  _static_
- **method** `boolean gEq(double a, double b)`  
  _static_
- **ctor** `if(dx < 0.0D)`
- **method** `else if(dx > 0.0D)`
- **ctor** `if(dy < 0.0D)`
- **method** `else if(dy > 0.0D)`
- **ctor** `if(dz < 0.0D)`
- **method** `else if(dz > 0.0D)`
- **ctor** `if(x >= 4.503599627370496E15D || x <= -4.503599627370496E15D)`
- **ctor** `if(x < 0.0D && y != x)`
- **ctor** `if(y == 0L)`
- **method** `new IllegalArgumentException("sx is a non-valid number! Given: " + sx)`
- **method** `new IllegalArgumentException("sy is a non-valid number! Given: " + sy)`
- **method** `new IllegalArgumentException("sz is a non-valid number! Given: " + sz)`
- **method** `new IllegalArgumentException("dx is a non-valid number! Given: " + dx)`
- **method** `new IllegalArgumentException("dy is a non-valid number! Given: " + dy)`
- **method** `new IllegalArgumentException("dz is a non-valid number! Given: " + dz)`
- **ctor** `intersection(px, py, pz, dx, dy, dz)`
- **ctor** `intersection(px, py, pz, dx, dy, dz)`
- **method** `double intersection(double px, double py, double pz, double dx, double dy, double dz)`  
  _static_
- **method** `boolean isNonValidNumber(double d)`  
  _static_
- **method** `boolean isZeroDirection(double dx, double dy, double dz)`  
  _static_
- **method** `return iterate(sx, sy, sz, dx, dy, dz, maxDistance, procedure)`
- **method** `return iterate(sx, sy, sz, dx, dy, dz, maxDistance, procedure, t)`
- **method** `boolean iterate(@Nonnull Vector3d origin, @Nonnull Vector3d direction, double maxDistance, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `return iterate(origin.x, origin.y, origin.z, direction.x, direction.y, direction.z, maxDistance, procedure)`
- **method** `boolean iterate(double sx, double sy, double sz, double dx, double dy, double dz, double maxDistance, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `boolean iterate(double sx, double sy, double sz, double dx, double dy, double dz, double maxDistance, @Nonnull BlockIteratorProcedurePlus1<T> procedure, T obj1)`
- **method** `return iterate0(sx, sy, sz, dx, dy, dz, maxDistance, procedure)`
- **method** `boolean iterate0(double sx, double sy, double sz, double dx, double dy, double dz, double maxDistance, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `return iterate0(sx, sy, sz, dx, dy, dz, maxDistance, procedure, obj1)`
- **method** `boolean iterate0(double sx, double sy, double sz, double dx, double dy, double dz, double maxDistance, @Nonnull BlockIteratorProcedurePlus1<T> procedure, T obj1)`
- **method** `boolean iterateFromTo(@Nonnull Vector3d origin, @Nonnull Vector3d target, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `return iterateFromTo(origin.x, origin.y, origin.z, target.x, target.y, target.z, procedure)`
- **method** `boolean iterateFromTo(@Nonnull Vector3i origin, @Nonnull Vector3i target, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `return iterateFromTo(origin.x, origin.y, origin.z, target.x, target.y, target.z, procedure)`
- **method** `boolean iterateFromTo(double sx, double sy, double sz, double tx, double ty, double tz, @Nonnull BlockIteratorProcedure procedure)`  
  _static_
- **method** `boolean iterateFromTo(double sx, double sy, double sz, double tx, double ty, double tz, @Nonnull BlockIteratorProcedurePlus1<T> procedure, T t)`
- **ctor** `return(a <= b + 1.0E-15D)`
- **ctor** `return(a >= b - 1.0E-15D)`
- **method** `boolean sEq(double a, double b)`  
  _static_
- **ctor** `sqrt(dx * dx + dy * dy + dz * dz)`
- **ctor** `sqrt(dx * dx + dy * dy + dz * dz)`
- **ctor** `sqrt(dx * dx + dy * dy + dz * dz)`
- **ctor** `sqrt(dx * dx + dy * dy + dz * dz)`
- **method** `new UnsupportedOperationException("This is a utilitiy class. Do not instantiate.")`
- **ctor** `while(pt <= maxDistance)`
- **ctor** `while(pt <= maxDistance)`

### interface `BlockIteratorProcedure`

```java
static interface BlockIteratorProcedure
```

#### Methods / Constructors

- **method** `boolean accept(int param1Int1, int param1Int2, int param1Int3, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6)`

### interface `BlockIteratorProcedurePlus1`

```java
static interface BlockIteratorProcedurePlus1
```

#### Methods / Constructors

- **method** `boolean accept(int param1Int1, int param1Int2, int param1Int3, double param1Double1, double param1Double2, double param1Double3, double param1Double4, double param1Double5, double param1Double6, T param1T)`

### class `FastMath`

```java
static class FastMath
```

#### Fields

- `double ROUNDING_ERROR`  
  _final_
- `double TWO_POWER_52`  
  _final_
- `long y`
- `return y`

#### Methods / Constructors

- **method** `double abs(double x)`  
  _static_
- **method** `boolean eq(double a, double b)`  
  _static_
- **method** `long fastFloor(double x)`  
  _static_
- **method** `boolean gEq(double a, double b)`  
  _static_
- **ctor** `if(x >= 4.503599627370496E15D || x <= -4.503599627370496E15D)`
- **ctor** `if(x < 0.0D && y != x)`
- **ctor** `if(y == 0L)`
- **ctor** `return(a <= b + 1.0E-15D)`
- **ctor** `return(a >= b - 1.0E-15D)`
- **method** `boolean sEq(double a, double b)`  
  _static_

