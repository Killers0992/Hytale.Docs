# math/vector/Vector2l.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector2l.java`

## Types

### class `Vector2l`

```java
public class Vector2l
```

#### Fields

- `Vector2l ALL_ONES`  
  _final_
- `BuilderCodec<Vector2l> CODEC`  
  _final_
- `Vector2l[] DIRECTIONS`  
  _final_
- `Vector2l DOWN`  
  _final_
- `long dx`
- `long dy`
- `return false`
- `int hash`  
  _transient_
- `Vector2l LEFT`  
  _final_
- `double length`
- `Vector2l NEG_X`  
  _final_
- `Vector2l NEG_Y`  
  _final_
- `Vector2l POS_X`  
  _final_
- `Vector2l POS_Y`  
  _final_
- `Vector2l RIGHT`  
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
- `return true`
- `Vector2l UP`  
  _final_
- `Vector2l vector2l`
- `long x`  
  _public_
- `long x0`
- `long y`  
  _public_
- `long y0`
- `Vector2l ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector2l add(@Nonnull Vector2l v)`  
  _public_
- **method** `Vector2l add(long x, long y)`  
  _public_
- **method** `Vector2l addScaled(@Nonnull Vector2l v, long s)`  
  _public_
- **method** `Vector2l assign(@Nonnull Vector2l v)`  
  _public_
- **method** `Vector2l assign(long v)`  
  _public_
- **method** `Vector2l assign(@Nonnull long[] v)`  
  _public_
- **method** `Vector2l assign(long x, long y)`  
  _public_
- **ctor** `build()`
- **method** `Vector2l clampLength(long maxLength)`  
  _public_
- **method** `Vector2l clone()`  
  _public_
- **method** `long distanceSquaredTo(@Nonnull Vector2l v)`  
  _public_
- **method** `long distanceSquaredTo(long x, long y)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector2l v)`  
  _public_
- **method** `double distanceTo(long x, long y)`  
  _public_
- **method** `long dot(@Nonnull Vector2l other)`  
  _public_
- **method** `Vector2l dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `long getX()`  
  _public_
- **method** `long getY()`  
  _public_
- **ctor** `hash(this.x, this.y)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **method** `Vector2l max(@Nonnull Vector2l a, @Nonnull Vector2l b)`  
  _static_
- **method** `Vector2l min(@Nonnull Vector2l a, @Nonnull Vector2l b)`  
  _static_
- **method** `Vector2l negate()`  
  _public_
- **method** `Vector2l normalize()`  
  _public_
- **ctor** `return(vector2l.x == this.x && vector2l.y == this.y)`
- **method** `Vector2l scale(long s)`  
  _public_
- **method** `Vector2l scale(double s)`  
  _public_
- **method** `Vector2l scale(@Nonnull Vector2l p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1L)`
- **method** `Vector2l setLength(long newLen)`  
  _public_
- **method** `void setX(long x)`  
  _public_
- **method** `void setY(long y)`  
  _public_
- **method** `long squaredLength()`  
  _public_
- **method** `Vector2l subtract(@Nonnull Vector2l v)`  
  _public_
- **method** `Vector2l subtract(long x, long y)`  
  _public_
- **ctor** `this(0L, 0L)`
- **ctor** `this(v.x, v.y)`
- **method** `String toString()`  
  _public_
- **method** `new Vector2l(0L, 0L)`
- **method** `new Vector2l(0L, 1L)`
- **method** `new Vector2l(0L, -1L)`
- **method** `new Vector2l(1L, 0L)`
- **method** `new Vector2l(-1L, 0L)`
- **method** `new Vector2l(1L, 1L)`
- **method** `public Vector2l()`
- **method** `public Vector2l(@Nonnull Vector2l v)`
- **method** `public Vector2l(long x, long y)`
- **method** `new Vector2l(this.x, this.y)`

