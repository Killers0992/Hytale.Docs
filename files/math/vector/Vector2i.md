# math/vector/Vector2i.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector2i.java`

## Types

### class `Vector2i`

```java
public class Vector2i
```

#### Fields

- `Vector2i ALL_ONES`  
  _final_
- `BuilderCodec<Vector2i> CODEC`  
  _final_
- `Vector2i[] DIRECTIONS`  
  _final_
- `Vector2i DOWN`  
  _final_
- `return false`
- `int hash`  
  _transient_
- `Vector2i LEFT`  
  _final_
- `double length`
- `Vector2i NEG_X`  
  _final_
- `Vector2i NEG_Y`  
  _final_
- `Vector2i POS_X`  
  _final_
- `Vector2i POS_Y`  
  _final_
- `Vector2i RIGHT`  
  _final_
- `double scale`
- `double scale`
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
- `Vector2i UP`  
  _final_
- `Vector2i vector2i`
- `int x`  
  _public_
- `int x0`
- `int y`  
  _public_
- `int y0`
- `Vector2i ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector2i add(@Nonnull Vector2i v)`  
  _public_
- **method** `Vector2i add(int x, int y)`  
  _public_
- **method** `Vector2i addScaled(@Nonnull Vector2i v, int s)`  
  _public_
- **method** `Vector2i assign(@Nonnull Vector2i v)`  
  _public_
- **method** `Vector2i assign(int v)`  
  _public_
- **method** `Vector2i assign(@Nonnull int[] v)`  
  _public_
- **method** `Vector2i assign(int x, int y)`  
  _public_
- **ctor** `build()`
- **method** `Vector2i clampLength(int maxLength)`  
  _public_
- **method** `Vector2i clone()`  
  _public_
- **method** `int distanceSquaredTo(@Nonnull Vector2i v)`  
  _public_
- **method** `int distanceSquaredTo(int x, int y)`  
  _public_
- **method** `double distanceTo(@Nonnull Vector2i v)`  
  _public_
- **method** `double distanceTo(int x, int y)`  
  _public_
- **method** `int dot(@Nonnull Vector2i other)`  
  _public_
- **method** `Vector2i dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `int getX()`  
  _public_
- **method** `int getY()`  
  _public_
- **ctor** `hash(this.x, this.y)`
- **method** `int hashCode()`  
  _public_
- **ctor** `if(this.hash == 0)`
- **method** `double length()`  
  _public_
- **ctor** `length()`
- **ctor** `length()`
- **method** `Vector2i max(@Nonnull Vector2i a, @Nonnull Vector2i b)`  
  _static_
- **method** `Vector2i min(@Nonnull Vector2i a, @Nonnull Vector2i b)`  
  _static_
- **method** `Vector2i negate()`  
  _public_
- **method** `Vector2i normalize()`  
  _public_
- **ctor** `return(this.x * this.x + this.y * this.y)`
- **ctor** `return(vector2i.x == this.x && vector2i.y == this.y)`
- **method** `Vector2i scale(int s)`  
  _public_
- **method** `Vector2i scale(@Nonnull Vector2i p)`  
  _public_
- **method** `return setLength(1)`
- **method** `Vector2i setLength(int newLen)`  
  _public_
- **method** `void setX(int x)`  
  _public_
- **method** `void setY(int y)`  
  _public_
- **method** `double squaredLength()`  
  _public_
- **method** `Vector2i subtract(@Nonnull Vector2i v)`  
  _public_
- **method** `Vector2i subtract(int x, int y)`  
  _public_
- **ctor** `this(0, 0)`
- **ctor** `this(v.x, v.y)`
- **method** `String toString()`  
  _public_
- **method** `new Vector2i(0, 0)`
- **method** `new Vector2i(0, 1)`
- **method** `new Vector2i(0, -1)`
- **method** `new Vector2i(1, 0)`
- **method** `new Vector2i(-1, 0)`
- **method** `new Vector2i(1, 1)`
- **method** `public Vector2i()`
- **method** `public Vector2i(@Nonnull Vector2i v)`
- **method** `public Vector2i(int x, int y)`
- **method** `new Vector2i(this.x, this.y)`

