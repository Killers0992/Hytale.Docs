# math/vector/Vector3l.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector3l.java`

## Types

### class `Vector3l`

```java
public class Vector3l
```

#### Fields

- `Vector3l ALL_ONES`  
  _final_
- `Vector3l BACKWARD`  
  _final_
- `Vector3l[] BLOCK_CORNERS`  
  _final_
- `Vector3l[] BLOCK_EDGES`  
  _final_
- `Vector3l[][] BLOCK_PARTS`  
  _final_
- `Vector3l[] BLOCK_SIDES`  
  _final_
- `Vector3l[] CARDINAL_DIRECTIONS`  
  _final_
- `BuilderCodec<Vector3l> CODEC`  
  _final_
- `Vector3l DOWN`  
  _final_
- `long dx`
- `long dy`
- `long dz`
- `return false`
- `Vector3l FORWARD`  
  _final_
- `int hash`  
  _transient_
- `Vector3l LEFT`  
  _final_
- `double length`
- `Vector3l MAX`  
  _final_
- `Vector3l MIN`  
  _final_
- `Vector3l NEG_X`  
  _final_
- `Vector3l NEG_Y`  
  _final_
- `Vector3l NEG_Z`  
  _final_
- `Vector3l POS_X`  
  _final_
- `Vector3l POS_Y`  
  _final_
- `Vector3l POS_Z`  
  _final_
- `Vector3l RIGHT`  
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
- `return true`
- `Vector3l UP`  
  _final_
- `Vector3l vector3l`
- `long x`  
  _public_
- `long x0`
- `long x0`
- `long y`  
  _public_
- `long y0`
- `long y0`
- `long z`  
  _public_
- `long z0`
- `long z0`
- `Vector3l ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector3l add(@Nonnull Vector3l v)`  
  _public_
- **method** `Vector3l add(long x, long y, long z)`  
  _public_
- **method** `Vector3l add(@Nonnull Vector3l one, @Nonnull Vector3l two)`  
  _static_
- **ctor** `add(two)`
- **method** `Vector3l add(@Nonnull Vector3l one, @Nonnull Vector3l two, @Nonnull Vector3l three)`  
  _static_
- **ctor** `add(three)`
- **method** `Vector3l addScaled(@Nonnull Vector3l v, long s)`  
  _public_
- **method** `Vector3l assign(@Nonnull Vector3l v)`  
  _public_
- **method** `Vector3l assign(long v)`  
  _public_
- **method** `Vector3l assign(@Nonnull long[] v)`  
  _public_
- **method** `Vector3l assign(long x, long y, long z)`  
  _public_
- **ctor** `assign(this.y * v.z - this.z * v.y, this.z * v.x - this.x * v.z, this.x * v.y - this.y * v.x)`
- **ctor** `build()`
- **method** `Vector3l clampLength(long maxLength)`  
  _public_
- **method** `Vector3l clone()`  
  _public_
- **method** `Vector3l cross(@Nonnull Vector3l v)`  
  _public_
- **method** `Vector3l cross(@Nonnull Vector3l v, @Nonnull Vector3l res)`  
  _public_
- **method** `Vector3l directionTo(@Nonnull Vector3l from, @Nonnull Vector3l to)`  
  _static_
- **method** `long distanceSquaredTo(@Nonnull Vector3l v)`  
  _public_
- **method** `long distanceSquaredTo(long x, long y, long z)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector3l v)`  
  _public_
- **method** `double distanceTo(long x, long y, long z)`  
  _public_
- **method** `long dot(@Nonnull Vector3l other)`  
  _public_
- **method** `Vector3l dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `long getX()`  
  _public_
- **method** `long getY()`  
  _public_
- **method** `long getZ()`  
  _public_
- **ctor** `hash(this.x, this.y, this.z)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **method** `Vector3l max(@Nonnull Vector3l a, @Nonnull Vector3l b)`  
  _static_
- **method** `Vector3l min(@Nonnull Vector3l a, @Nonnull Vector3l b)`  
  _static_
- **method** `Vector3l negate()`  
  _public_
- **method** `Vector3l normalize()`  
  _public_
- **ctor** `normalize()`
- **ctor** `return(vector3l.x == this.x && vector3l.y == this.y && vector3l.z == this.z)`
- **method** `Vector3l scale(long s)`  
  _public_
- **method** `Vector3l scale(double s)`  
  _public_
- **method** `Vector3l scale(@Nonnull Vector3l p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1L)`
- **method** `Vector3l setLength(long newLen)`  
  _public_
- **method** `void setX(long x)`  
  _public_
- **method** `void setY(long y)`  
  _public_
- **method** `void setZ(long z)`  
  _public_
- **method** `long squaredLength()`  
  _public_
- **method** `Vector3l subtract(@Nonnull Vector3l v)`  
  _public_
- **method** `Vector3l subtract(long x, long y, long z)`  
  _public_
- **ctor** `this(0L, 0L, 0L)`
- **ctor** `this(v.x, v.y, v.z)`
- **method** `String toString()`  
  _public_
- **method** `Vector3d toVector3d()`  
  _public_
- **method** `Vector3i toVector3i()`  
  _public_
- **method** `new Vector3d(this.x, this.y, this.z)`
- **method** `new Vector3l(0L, 0L, 0L)`
- **method** `new Vector3l(0L, 1L, 0L)`
- **method** `new Vector3l(0L, -1L, 0L)`
- **method** `new Vector3l(1L, 1L, 1L)`
- **method** `new Vector3l(Long.MIN_VALUE, Long.MIN_VALUE, Long.MIN_VALUE)`
- **method** `new Vector3l(Long.MAX_VALUE, Long.MAX_VALUE, Long.MAX_VALUE)`
- **method** `public Vector3l()`
- **method** `public Vector3l(@Nonnull Vector3l v)`
- **method** `public Vector3l(long x, long y, long z)`
- **method** `new Vector3l(x0, y0, z0)`
- **method** `new Vector3l(this.x, this.y, this.z)`

