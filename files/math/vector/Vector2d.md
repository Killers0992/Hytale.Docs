# math/vector/Vector2d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector2d.java`

## Types

### class `Vector2d`

```java
public class Vector2d
```

#### Fields

- `Vector2d ALL_ONES`  
  _final_
- `Vector2dArrayCodec AS_ARRAY_CODEC`  
  _final_
- `BuilderCodec<Vector2d> CODEC`  
  _final_
- `Vector2d[] DIRECTIONS`  
  _final_
- `Vector2d DOWN`  
  _final_
- `return false`
- `int hash`  
  _transient_
- `Vector2d LEFT`  
  _final_
- `double length`
- `Vector2d NEG_X`  
  _final_
- `Vector2d NEG_Y`  
  _final_
- `float pitch`
- `Vector2d POS_X`  
  _final_
- `Vector2d POS_Y`  
  _final_
- `Vector2d RIGHT`  
  _final_
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return true`
- `Vector2d UP`  
  _final_
- `Vector2d vector2d`
- `double x`  
  _public_
- `double x0`
- `double y`  
  _public_
- `double y0`
- `float yaw`
- `Vector2d ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector2d add(@Nonnull Vector2d v)`  
  _public_
- **method** `Vector2d add(double x, double y)`  
  _public_
- **method** `Vector2d addScaled(@Nonnull Vector2d v, double s)`  
  _public_
- **method** `Vector2d assign(@Nonnull Vector2d v)`  
  _public_
- **method** `Vector2d assign(double v)`  
  _public_
- **method** `Vector2d assign(@Nonnull double[] v)`  
  _public_
- **method** `Vector2d assign(@Nonnull float[] v)`  
  _public_
- **method** `Vector2d assign(double x, double y)`  
  _public_
- **ctor** `build()`
- **method** `Vector2d ceil()`  
  _public_
- **ctor** `ceil(this.x)`
- **ctor** `ceil(this.y)`
- **method** `Vector2d clampLength(double maxLength)`  
  _public_
- **method** `Vector2d clipToZero(double epsilon)`  
  _public_
- **ctor** `clipToZero(this.x, epsilon)`
- **ctor** `clipToZero(this.y, epsilon)`
- **method** `Vector2d clone()`  
  _public_
- **method** `boolean closeToZero(double epsilon)`  
  _public_
- **ctor** `cos(pitch)`
- **method** `double distance(double x1, double y1, double x2, double y2)`  
  _static_
- **method** `double distanceSquared(double x1, double y1, double x2, double y2)`  
  _static_
- **method** `double distanceSquaredTo(@Nonnull Vector2d v)`  
  _public_
- **method** `double distanceSquaredTo(double x, double y)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector2d v)`  
  _public_
- **method** `double distanceTo(double x, double y)`  
  _public_
- **method** `double dot(@Nonnull Vector2d other)`  
  _public_
- **method** `Vector2d dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `Vector2d floor()`  
  _public_
- **ctor** `floor(this.x)`
- **ctor** `floor(this.y)`
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `boolean isFinite()`  
  _public_
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **method** `Vector2d lerp(@Nonnull Vector2d a, @Nonnull Vector2d b, double t)`  
  _static_
- **method** `Vector2d lerpUnclamped(@Nonnull Vector2d a, @Nonnull Vector2d b, double t)`  
  _static_
- **method** `Vector2d max(@Nonnull Vector2d a, @Nonnull Vector2d b)`  
  _static_
- **method** `Vector2d min(@Nonnull Vector2d a, @Nonnull Vector2d b)`  
  _static_
- **method** `Vector2d negate()`  
  _public_
- **method** `Vector2d normalize()`  
  _public_
- **ctor** `return(vector2d.x == this.x && vector2d.y == this.y)`
- **ctor** `scale(length)`
- **method** `Vector2d scale(double s)`  
  _public_
- **method** `Vector2d scale(@Nonnull Vector2d p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1.0D)`
- **method** `Vector2d setLength(double newLen)`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `double squaredLength()`  
  _public_
- **method** `Vector2d subtract(@Nonnull Vector2d v)`  
  _public_
- **method** `Vector2d subtract(double x, double y)`  
  _public_
- **ctor** `this(0.0D, 0.0D)`
- **ctor** `this(v.x, v.y)`
- **method** `String toString()`  
  _public_
- **method** `new Vector2d(0.0D, 0.0D)`
- **method** `new Vector2d(0.0D, 1.0D)`
- **method** `new Vector2d(0.0D, -1.0D)`
- **method** `new Vector2d(1.0D, 0.0D)`
- **method** `new Vector2d(-1.0D, 0.0D)`
- **method** `new Vector2d(1.0D, 1.0D)`
- **method** `public Vector2d()`
- **method** `public Vector2d(@Nonnull Vector2d v)`
- **method** `public Vector2d(double x, double y)`
- **method** `public Vector2d(@Nonnull Random random, double length)`
- **method** `new Vector2d(this.x, this.y)`
- **method** `new Vector2dArrayCodec()`

