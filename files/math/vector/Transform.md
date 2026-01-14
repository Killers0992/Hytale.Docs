# math/vector/Transform.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Transform.java`

## Types

### class `Transform`

```java
public class Transform
```

#### Fields

- `Vector3i axisDirection`
- `BuilderCodec<Transform> CODEC`  
  _final_
- `BuilderCodec<Transform> CODEC_DEGREES`  
  _final_
- `return false`
- `return false`
- `double len`
- `float len`
- `int PITCH_IS_RELATIVE`  
  _final_
- `Vector3d position`  
  _protected_
- `int RELATIVE_TO_BLOCK`  
  _final_
- `int result`
- `return result`
- `int ROLL_IS_RELATIVE`  
  _final_
- `Vector3f rotation`  
  _protected_
- `Transform transform`
- `return true`
- `double x`
- `float x`
- `int X_IS_RELATIVE`  
  _final_
- `double y`
- `float y`
- `int Y_IS_RELATIVE`  
  _final_
- `int YAW_IS_RELATIVE`  
  _final_
- `double z`
- `float z`
- `int Z_IS_RELATIVE`  
  _final_

#### Methods / Constructors

- **method** `void applyMaskedRelativeTransform(@Nonnull Transform transform, byte relativeMask, @Nonnull Vector3d sourcePosition, @Nonnull Vector3f sourceRotation, @Nonnull Vector3i blockPosition)`  
  _static_
- **method** `void assign(@Nonnull Transform transform)`  
  _public_
- **ctor** `build()`
- **ctor** `build()`
- **method** `Transform clone()`  
  _public_
- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **ctor** `equals(this.rotation, transform.rotation)`
- **method** `Axis getAxis()`  
  _public_
- **method** `Vector3i getAxisDirection()`  
  _public_
- **method** `Vector3i getAxisDirection(float pitch, float yaw)`  
  _public_
- **ctor** `getAxisDirection()`
- **method** `Vector3d getDirection()`  
  _public_
- **method** `Vector3d getDirection(float pitch, float yaw)`  
  _static_
- **method** `Vector3d getPosition()`  
  _public_
- **method** `Vector3f getRotation()`  
  _public_
- **method** `int hashCode()`  
  _public_
- **ctor** `hashCode()`
- **ctor** `hashCode()`
- **method** `new IllegalStateException("Pitch can't be NaN")`
- **method** `new IllegalStateException("Yaw can't be NaN")`
- **method** `new IllegalStateException("Pitch can't be NaN")`
- **method** `new IllegalStateException("Yaw can't be NaN")`
- **method** `void setPosition(@Nonnull Vector3d position)`  
  _public_
- **method** `void setRotation(@Nonnull Vector3f rotation)`  
  _public_
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **method** `String toString()`  
  _public_
- **method** `public Transform()`
- **method** `public Transform(@Nonnull Vector3i position)`
- **method** `public Transform(@Nonnull Vector3d position)`
- **method** `public Transform(double x, double y, double z)`
- **method** `public Transform(double x, double y, double z, float pitch, float yaw, float roll)`
- **method** `public Transform(@Nonnull Vector3d position, @Nonnull Vector3f rotation)`
- **method** `new Vector3d(x, y, z)`

