# math/vector/Vector3d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector3d.java`

## Types

### class `Vector3d`

```java
public class Vector3d
```

#### Fields

- `Vector3d ALL_ONES`  
  _final_
- `Vector3dArrayCodec AS_ARRAY_CODEC`  
  _final_
- `Vector3d BACKWARD`  
  _final_
- `Vector3d[] BLOCK_CORNERS`  
  _final_
- `Vector3d[] BLOCK_EDGES`  
  _final_
- `Vector3d[][] BLOCK_PARTS`  
  _final_
- `Vector3d[] BLOCK_SIDES`  
  _final_
- `Vector3d[] CARDINAL_DIRECTIONS`  
  _final_
- `BuilderCodec<Vector3d> CODEC`  
  _final_
- `double cos`
- `double cos`
- `double cos`
- `double cx`
- `double cx`
- `double cy`
- `double cy`
- `double cz`
- `double cz`
- `Vector3d DOWN`  
  _final_
- `double dx`
- `double dy`
- `double dz`
- `return false`
- `return false`
- `Vector3d FORWARD`  
  _final_
- `int hash`  
  _transient_
- `Vector3d LEFT`  
  _final_
- `double len`
- `double length`
- `Vector3d MAX`  
  _final_
- `Vector3d MIN`  
  _final_
- `Vector3d NEG_X`  
  _final_
- `Vector3d NEG_Y`  
  _final_
- `Vector3d NEG_Z`  
  _final_
- `Vector3d POS_X`  
  _final_
- `Vector3d POS_Y`  
  _final_
- `Vector3d POS_Z`  
  _final_
- `Vector3d RIGHT`  
  _final_
- `double sin`
- `double sin`
- `double sin`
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
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return true`
- `Vector3d UP`  
  _final_
- `Vector3d vector3d`
- `double x`  
  _public_
- `double x`
- `double x0`
- `double x0`
- `double x0`
- `double y`  
  _public_
- `double y`
- `double y0`
- `double y0`
- `double y0`
- `double z`  
  _public_
- `double z`
- `double z0`
- `double z0`
- `double z0`
- `Vector3d ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector3d add(@Nonnull Vector3d v)`  
  _public_
- **method** `Vector3d add(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3d add(double x, double y, double z)`  
  _public_
- **method** `Vector3d add(double value)`  
  _public_
- **method** `Vector3d add(@Nonnull Vector3d one, @Nonnull Vector3d two)`  
  _static_
- **ctor** `add(two)`
- **method** `Vector3d add(@Nonnull Vector3d one, @Nonnull Vector3d two, @Nonnull Vector3d three)`  
  _static_
- **ctor** `add(three)`
- **method** `Vector3d addScaled(@Nonnull Vector3d v, double s)`  
  _public_
- **ctor** `assign(yaw, pitch)`
- **method** `Vector3d assign(@Nonnull Vector3d v)`  
  _public_
- **method** `Vector3d assign(double v)`  
  _public_
- **method** `Vector3d assign(@Nonnull double[] v)`  
  _public_
- **method** `Vector3d assign(@Nonnull float[] v)`  
  _public_
- **method** `Vector3d assign(double yaw, double pitch)`  
  _public_
- **method** `return assign(x, y, z)`
- **method** `Vector3d assign(double x, double y, double z)`  
  _public_
- **ctor** `assign(this.y * v.z - this.z * v.y, this.z * v.x - this.x * v.z, this.x * v.y - this.y * v.x)`
- **ctor** `build()`
- **method** `Vector3d ceil()`  
  _public_
- **method** `Vector3d clampLength(double maxLength)`  
  _public_
- **method** `Vector3d clipToZero(double epsilon)`  
  _public_
- **ctor** `clipToZero(this.x, epsilon)`
- **ctor** `clipToZero(this.y, epsilon)`
- **ctor** `clipToZero(this.z, epsilon)`
- **method** `Vector3d clone()`  
  _public_
- **method** `boolean closeToZero(double epsilon)`  
  _public_
- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **ctor** `cos(angle)`
- **ctor** `cos(angle)`
- **ctor** `cos(angle)`
- **method** `Vector3d cross(@Nonnull Vector3d v)`  
  _public_
- **method** `Vector3d cross(@Nonnull Vector3d v, @Nonnull Vector3d res)`  
  _public_
- **method** `Vector3d directionTo(@Nonnull Vector3d from, @Nonnull Vector3d to)`  
  _static_
- **method** `Vector3d directionTo(@Nonnull Vector3i from, @Nonnull Vector3d to)`  
  _static_
- **method** `double distanceSquaredTo(@Nonnull Vector3d v)`  
  _public_
- **method** `double distanceSquaredTo(@Nonnull Vector3i v)`  
  _public_
- **method** `double distanceSquaredTo(double x, double y, double z)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector3d v)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector3i v)`  
  _public_
- **method** `double distanceTo(double x, double y, double z)`  
  _public_
- **method** `double dot(@Nonnull Vector3d other)`  
  _public_
- **method** `Vector3d dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `boolean equals(@Nullable Vector3d o)`  
  _public_
- **ctor** `fastCeil(this.x)`
- **ctor** `fastCeil(this.y)`
- **ctor** `fastCeil(this.z)`
- **ctor** `fastFloor(this.x)`
- **ctor** `fastFloor(this.y)`
- **ctor** `fastFloor(this.z)`
- **method** `Vector3d floor()`  
  _public_
- **method** `String formatShortString(@Nullable Vector3d v)`  
  _static_
- **method** `double getX()`  
  _public_
- **method** `double getY()`  
  _public_
- **method** `double getZ()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `boolean isFinite()`  
  _public_
- **method** `boolean isInside(int x, int y, int z)`  
  _public_
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **method** `Vector3d lerp(@Nonnull Vector3d a, @Nonnull Vector3d b, double t)`  
  _static_
- **method** `Vector3d lerpUnclamped(@Nonnull Vector3d a, @Nonnull Vector3d b, double t)`  
  _static_
- **method** `Vector3d max(@Nonnull Vector3d a, @Nonnull Vector3d b)`  
  _static_
- **method** `Vector3d min(@Nonnull Vector3d a, @Nonnull Vector3d b)`  
  _static_
- **method** `Vector3d negate()`  
  _public_
- **method** `Vector3d normalize()`  
  _public_
- **ctor** `normalize()`
- **ctor** `normalize()`
- **ctor** `return(dx >= 0.0D && dx < 1.0D && dy >= 0.0D && dy < 1.0D && dz >= 0.0D && dz < 1.0D)`
- **ctor** `return(vector3d.x == this.x && vector3d.y == this.y && vector3d.z == this.z)`
- **ctor** `return(o.x == this.x && o.y == this.y && o.z == this.z)`
- **method** `Vector3d rotateX(float angle)`  
  _public_
- **method** `Vector3d rotateY(float angle)`  
  _public_
- **method** `Vector3d rotateZ(float angle)`  
  _public_
- **ctor** `scale(length)`
- **method** `Vector3d scale(double s)`  
  _public_
- **method** `Vector3d scale(@Nonnull Vector3d p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1.0D)`
- **method** `Vector3d setLength(double newLen)`  
  _public_
- **method** `void setX(double x)`  
  _public_
- **method** `void setY(double y)`  
  _public_
- **method** `void setZ(double z)`  
  _public_
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **ctor** `sin(angle)`
- **ctor** `sin(angle)`
- **ctor** `sin(angle)`
- **method** `double squaredLength()`  
  _public_
- **method** `Vector3d subtract(@Nonnull Vector3d v)`  
  _public_
- **method** `Vector3d subtract(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3d subtract(double x, double y, double z)`  
  _public_
- **method** `Vector3d subtract(double value)`  
  _public_
- **ctor** `this(0.0D, 0.0D, 0.0D)`
- **ctor** `this(v.x, v.y, v.z)`
- **ctor** `this(v.x, v.y, v.z)`
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `Vector3f toVector3f()`  
  _public_
- **method** `Vector3i toVector3i()`  
  _public_
- **method** `new Vector3d(0.0D, 0.0D, 0.0D)`
- **method** `new Vector3d(0.0D, 1.0D, 0.0D)`
- **method** `new Vector3d(0.0D, -1.0D, 0.0D)`
- **method** `new Vector3d(1.0D, 1.0D, 1.0D)`
- **method** `new Vector3d(-1.7976931348623157E308D, -1.7976931348623157E308D, -1.7976931348623157E308D)`
- **method** `new Vector3d(Double.MAX_VALUE, Double.MAX_VALUE, Double.MAX_VALUE)`
- **method** `public Vector3d()`
- **method** `public Vector3d(@Nonnull Vector3d v)`
- **method** `public Vector3d(@Nonnull Vector3i v)`
- **method** `public Vector3d(double x, double y, double z)`
- **method** `public Vector3d(float yaw, float pitch)`
- **method** `public Vector3d(@Nonnull Random random, double length)`
- **method** `new Vector3d(x0, y0, z0)`
- **method** `new Vector3d(this.x, this.y, this.z)`
- **method** `new Vector3dArrayCodec()`

