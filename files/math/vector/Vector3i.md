# math/vector/Vector3i.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector3i.java`

## Types

### class `Vector3i`

```java
public class Vector3i
```

#### Fields

- `Vector3i ALL_ONES`  
  _final_
- `Vector3i BACKWARD`  
  _final_
- `Vector3i[] BLOCK_CORNERS`  
  _final_
- `Vector3i[] BLOCK_EDGES`  
  _final_
- `Vector3i[][] BLOCK_PARTS`  
  _final_
- `Vector3i[] BLOCK_SIDES`  
  _final_
- `Vector3i[] CARDINAL_DIRECTIONS`  
  _final_
- `BuilderCodec<Vector3i> CODEC`  
  _final_
- `Vector3i DOWN`  
  _final_
- `int dx`
- `int dy`
- `int dz`
- `return false`
- `Vector3i FORWARD`  
  _final_
- `int hash`  
  _transient_
- `Vector3i LEFT`  
  _final_
- `double length`
- `Vector3i MAX`  
  _final_
- `Vector3i MIN`  
  _final_
- `Vector3i NEG_X`  
  _final_
- `Vector3i NEG_Y`  
  _final_
- `Vector3i NEG_Z`  
  _final_
- `Vector3i POS_X`  
  _final_
- `Vector3i POS_Y`  
  _final_
- `Vector3i POS_Z`  
  _final_
- `Vector3i RIGHT`  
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
- `Vector3i UP`  
  _final_
- `Vector3i vector3i`
- `int x`  
  _public_
- `int x0`
- `int x0`
- `int y`  
  _public_
- `int y0`
- `int y0`
- `int z`  
  _public_
- `int z0`
- `int z0`
- `Vector3i ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector3i add(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3i add(int x, int y, int z)`  
  _public_
- **method** `Vector3i add(@Nonnull Vector3i one, @Nonnull Vector3i two)`  
  _static_
- **ctor** `add(two)`
- **method** `Vector3i add(@Nonnull Vector3i one, @Nonnull Vector3i two, @Nonnull Vector3i three)`  
  _static_
- **ctor** `add(three)`
- **method** `Vector3i addScaled(@Nonnull Vector3i v, int s)`  
  _public_
- **method** `Vector3i assign(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3i assign(int v)`  
  _public_
- **method** `Vector3i assign(@Nonnull int[] v)`  
  _public_
- **method** `Vector3i assign(int x, int y, int z)`  
  _public_
- **ctor** `assign(this.y * v.z - this.z * v.y, this.z * v.x - this.x * v.z, this.x * v.y - this.y * v.x)`
- **ctor** `build()`
- **method** `Vector3i clampLength(int maxLength)`  
  _public_
- **method** `Vector3i clone()`  
  _public_
- **method** `Vector3i cross(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3i cross(@Nonnull Vector3i v, @Nonnull Vector3i res)`  
  _public_
- **method** `Vector3i directionTo(@Nonnull Vector3i from, @Nonnull Vector3i to)`  
  _static_
- **method** `int distanceSquaredTo(@Nonnull Vector3i v)`  
  _public_
- **method** `int distanceSquaredTo(int x, int y, int z)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector3i v)`  
  _public_
- **method** `double distanceTo(int x, int y, int z)`  
  _public_
- **method** `int dot(@Nonnull Vector3i other)`  
  _public_
- **method** `Vector3i dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **method** `int getZ()`  
  _public_
- **ctor** `hash(this.x, this.y, this.z)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **method** `Vector3i max(@Nonnull Vector3i a, @Nonnull Vector3i b)`  
  _static_
- **method** `Vector3i min(@Nonnull Vector3i a, @Nonnull Vector3i b)`  
  _static_
- **method** `Vector3i negate()`  
  _public_
- **method** `Vector3i normalize()`  
  _public_
- **ctor** `normalize()`
- **ctor** `return(vector3i.x == this.x && vector3i.y == this.y && vector3i.z == this.z)`
- **method** `Vector3i scale(int s)`  
  _public_
- **method** `Vector3i scale(double s)`  
  _public_
- **method** `Vector3i scale(@Nonnull Vector3i p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1)`
- **method** `Vector3i setLength(int newLen)`  
  _public_
- **method** `void setX(int x)`  
  _public_
- **method** `void setY(int y)`  
  _public_
- **method** `void setZ(int z)`  
  _public_
- **method** `int squaredLength()`  
  _public_
- **method** `Vector3i subtract(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3i subtract(int x, int y, int z)`  
  _public_
- **ctor** `this(0, 0, 0)`
- **ctor** `this(v.x, v.y, v.z)`
- **method** `String toString()`  
  _public_
- **method** `Vector3d toVector3d()`  
  _public_
- **method** `Vector3f toVector3f()`  
  _public_
- **method** `Vector3l toVector3l()`  
  _public_
- **method** `new Vector3d(this.x, this.y, this.z)`
- **method** `new Vector3f(this.x, this.y, this.z)`
- **method** `new Vector3i(0, 0, 0)`
- **method** `new Vector3i(0, 1, 0)`
- **method** `new Vector3i(0, -1, 0)`
- **method** `new Vector3i(1, 1, 1)`
- **method** `new Vector3i(-2147483648, -2147483648, -2147483648)`
- **method** `new Vector3i(2147483647, 2147483647, 2147483647)`
- **method** `public Vector3i()`
- **method** `public Vector3i(@Nonnull Vector3i v)`
- **method** `public Vector3i(int x, int y, int z)`
- **method** `new Vector3i(x0, y0, z0)`
- **method** `new Vector3i(this.x, this.y, this.z)`
- **method** `new Vector3l(this.x, this.y, this.z)`

