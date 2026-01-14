# math/vector/Vector3f.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector3f.java`

## Types

### class `Vector3f`

```java
public class Vector3f
```

#### Fields

- `Vector3f ALL_ONES`  
  _final_
- `Vector3f BACKWARD`  
  _final_
- `Vector3f[] BLOCK_CORNERS`  
  _final_
- `Vector3f[] BLOCK_EDGES`  
  _final_
- `Vector3f[][] BLOCK_PARTS`  
  _final_
- `Vector3f[] BLOCK_SIDES`  
  _final_
- `Vector3f[] CARDINAL_DIRECTIONS`  
  _final_
- `BuilderCodec<Vector3f> CODEC`  
  _final_
- `float cos`
- `float cos`
- `float cos`
- `float cx`
- `float cx`
- `float cy`
- `float cy`
- `float cz`
- `float cz`
- `Vector3f DOWN`  
  _final_
- `float dx`
- `float dx`
- `float dy`
- `float dy`
- `float dz`
- `float dz`
- `return false`
- `return false`
- `Vector3f FORWARD`  
  _final_
- `int hash`  
  _transient_
- `Vector3f LEFT`  
  _final_
- `float len`
- `float length`
- `double length`
- `Vector3f MAX`  
  _final_
- `Vector3f MIN`  
  _final_
- `Vector3f NaN`  
  _final_
- `Vector3f NEG_X`  
  _final_
- `Vector3f NEG_Y`  
  _final_
- `Vector3f NEG_Z`  
  _final_
- `float pitch`
- `Vector3f POS_X`  
  _final_
- `Vector3f POS_Y`  
  _final_
- `Vector3f POS_Z`  
  _final_
- `float rad`
- `return result`
- `Vector3f RIGHT`  
  _final_
- `BuilderCodec<Vector3f> ROTATION`  
  _final_
- `float sin`
- `float sin`
- `float sin`
- `return target`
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
- `return true`
- `return true`
- `Vector3f UP`  
  _final_
- `Vector3f vector3f`
- `float x`  
  _public_
- `float x`
- `float x0`
- `float x0`
- `float x0`
- `float y`  
  _public_
- `float y`
- `float y0`
- `float y0`
- `float y0`
- `float yaw`
- `float z`  
  _public_
- `float z`
- `float z0`
- `float z0`
- `float z0`
- `Vector3f ZERO`  
  _final_

#### Methods / Constructors

- **method** `Vector3f add(@Nonnull Vector3f v)`  
  _public_
- **method** `Vector3f add(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3f add(float x, float y, float z)`  
  _public_
- **method** `Vector3f add(@Nonnull Vector3f one, @Nonnull Vector3f two)`  
  _static_
- **ctor** `add(two)`
- **method** `Vector3f add(@Nonnull Vector3f one, @Nonnull Vector3f two, @Nonnull Vector3f three)`  
  _static_
- **ctor** `add(three)`
- **method** `void addPitch(float pitch)`  
  _public_
- **method** `void addRoll(float roll)`  
  _public_
- **method** `void addRotationOnAxis(@Nonnull Axis axis, int angle)`  
  _public_
- **ctor** `addRotationOnAxis(axis, 180)`
- **method** `Vector3f addScaled(@Nonnull Vector3f v, float s)`  
  _public_
- **method** `void addYaw(float yaw)`  
  _public_
- **ctor** `assign(yaw, pitch)`
- **method** `Vector3f assign(@Nonnull Vector3f v)`  
  _public_
- **method** `Vector3f assign(float v)`  
  _public_
- **method** `Vector3f assign(@Nonnull float[] v)`  
  _public_
- **method** `Vector3f assign(float yaw, float pitch)`  
  _public_
- **method** `return assign(x, y, z)`
- **method** `Vector3f assign(float x, float y, float z)`  
  _public_
- **ctor** `assign(this.y * v.z - this.z * v.y, this.z * v.x - this.x * v.z, this.x * v.y - this.y * v.x)`
- **ctor** `build()`
- **ctor** `build()`
- **method** `Vector3f ceil()`  
  _public_
- **method** `Vector3f clampLength(float maxLength)`  
  _public_
- **method** `Vector3f clipToZero(float epsilon)`  
  _public_
- **ctor** `clipToZero(this.x, epsilon)`
- **ctor** `clipToZero(this.y, epsilon)`
- **ctor** `clipToZero(this.z, epsilon)`
- **method** `Vector3f clone()`  
  _public_
- **method** `boolean closeToZero(float epsilon)`  
  _public_
- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **ctor** `cos(angle)`
- **ctor** `cos(angle)`
- **ctor** `cos(angle)`
- **method** `Vector3f cross(@Nonnull Vector3f v)`  
  _public_
- **method** `Vector3f cross(@Nonnull Vector3f v, @Nonnull Vector3f res)`  
  _public_
- **method** `Vector3f directionTo(@Nonnull Vector3f from, @Nonnull Vector3f to)`  
  _static_
- **method** `float distanceSquaredTo(@Nonnull Vector3f v)`  
  _public_
- **method** `float distanceSquaredTo(@Nonnull Vector3i v)`  
  _public_
- **method** `float distanceSquaredTo(float x, float y, float z)`  
  _public_
- **method** `float distanceTo(@Nonnull Vector3f v)`  
  _public_
- **method** `float distanceTo(@Nonnull Vector3i v)`  
  _public_
- **method** `float distanceTo(float x, float y, float z)`  
  _public_
- **method** `float dot(@Nonnull Vector3f other)`  
  _public_
- **method** `Vector3f dropHash()`  
  _public_
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `boolean equals(@Nullable Vector3f o)`  
  _public_
- **ctor** `fastCeil(this.x)`
- **ctor** `fastCeil(this.y)`
- **ctor** `fastCeil(this.z)`
- **ctor** `fastFloor(this.x)`
- **ctor** `fastFloor(this.y)`
- **ctor** `fastFloor(this.z)`
- **method** `void flipRotationOnAxis(@Nonnull Axis axis)`  
  _public_
- **method** `Vector3f floor()`  
  _public_
- **method** `float getPitch()`  
  _public_
- **method** `float getRoll()`  
  _public_
- **method** `float getX()`  
  _public_
- **method** `float getY()`  
  _public_
- **method** `float getYaw()`  
  _public_
- **method** `float getZ()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `if(vector3f.x == this.x && vector3f.y == this.y && vector3f.z == this.z)`
- **ctor** `if(o.x == this.x && o.y == this.y && o.z == this.z)`
- **ctor** `if(this.hash == 0)`
- **ctor** `if(length > 0.0D)`
- **method** `boolean isFinite()`  
  _public_
- **method** `boolean isInside(int x, int y, int z)`  
  _public_
- **method** `float length()`  
  _public_
- **ctor** `length()`
- **method** `Vector3f lerp(@Nonnull Vector3f a, @Nonnull Vector3f b, float t)`  
  _static_
- **method** `Vector3f lerpAngle(@Nonnull Vector3f a, @Nonnull Vector3f b, float t)`  
  _static_
- **method** `Vector3f lerpAngle(@Nonnull Vector3f a, @Nonnull Vector3f b, float t, @Nonnull Vector3f target)`  
  _static_
- **method** `Vector3f lerpUnclamped(@Nonnull Vector3f a, @Nonnull Vector3f b, float t)`  
  _static_
- **method** `Vector3f lookAt(@Nonnull Vector3d relative)`  
  _static_
- **method** `Vector3f lookAt(@Nonnull Vector3d relative, @Nonnull Vector3f result)`  
  _static_
- **method** `Vector3f max(@Nonnull Vector3f a, @Nonnull Vector3f b)`  
  _static_
- **method** `Vector3f min(@Nonnull Vector3f a, @Nonnull Vector3f b)`  
  _static_
- **method** `Vector3f negate()`  
  _public_
- **method** `Vector3f normalize()`  
  _public_
- **ctor** `normalize()`
- **ctor** `return(dx >= 0.0F && dx < 1.0F && dy >= 0.0F && dy < 1.0F && dz >= 0.0F && dz < 1.0F)`
- **method** `Vector3f rotateX(float angle)`  
  _public_
- **method** `Vector3f rotateY(float angle)`  
  _public_
- **method** `Vector3f rotateZ(float angle)`  
  _public_
- **ctor** `scale(length)`
- **method** `Vector3f scale(float s)`  
  _public_
- **method** `Vector3f scale(@Nonnull Vector3f p)`  
  _public_
- **method** `return scale(maxLength / length)`
- **method** `return setLength(1.0F)`
- **method** `Vector3f setLength(float newLen)`  
  _public_
- **method** `void setPitch(float pitch)`  
  _public_
- **method** `void setRoll(float roll)`  
  _public_
- **method** `void setX(float x)`  
  _public_
- **method** `void setY(float y)`  
  _public_
- **method** `void setYaw(float yaw)`  
  _public_
- **method** `void setZ(float z)`  
  _public_
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **ctor** `sin(angle)`
- **ctor** `sin(angle)`
- **ctor** `sin(angle)`
- **method** `float squaredLength()`  
  _public_
- **ctor** `squaredLength()`
- **method** `Vector3f subtract(@Nonnull Vector3f v)`  
  _public_
- **method** `Vector3f subtract(@Nonnull Vector3i v)`  
  _public_
- **method** `Vector3f subtract(float x, float y, float z)`  
  _public_
- **ctor** `switch(axis)`
- **ctor** `this(0.0F, 0.0F, 0.0F)`
- **ctor** `this(v.x, v.y, v.z)`
- **ctor** `this(v.x, v.y, v.z)`
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `Vector3d toVector3d()`  
  _public_
- **method** `new Vector3d(this.x, this.y, this.z)`
- **method** `new Vector3f(0.0F, 0.0F, 0.0F)`
- **method** `new Vector3f(0.0F, 1.0F, 0.0F)`
- **method** `new Vector3f(0.0F, -1.0F, 0.0F)`
- **method** `new Vector3f(1.0F, 1.0F, 1.0F)`
- **method** `new Vector3f(-3.4028235E38F, -3.4028235E38F, -3.4028235E38F)`
- **method** `new Vector3f(Float.MAX_VALUE, Float.MAX_VALUE, Float.MAX_VALUE)`
- **method** `new Vector3f(Float.NaN, Float.NaN, Float.NaN)`
- **method** `public Vector3f()`
- **method** `public Vector3f(@Nonnull Vector3f v)`
- **method** `public Vector3f(@Nonnull Vector3i v)`
- **method** `public Vector3f(float x, float y, float z)`
- **method** `public Vector3f(float yaw, float pitch)`
- **method** `public Vector3f(@Nonnull Random random, float length)`
- **method** `new Vector3f(x0, y0, z0)`
- **method** `new Vector3f(this.x, this.y, this.z)`

