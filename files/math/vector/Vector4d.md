# math/vector/Vector4d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/Vector4d.java`

## Types

### class `Vector4d`

```java
public class Vector4d
```

#### Fields

- `int COMPONENT_W`  
  _final_
- `int COMPONENT_X`  
  _final_
- `int COMPONENT_Y`  
  _final_
- `int COMPONENT_Z`  
  _final_
- `double invW`
- `return target`
- `return this`
- `return this`
- `return this`
- `double w`  
  _public_
- `double x`  
  _public_
- `double y`  
  _public_
- `double z`  
  _public_

#### Methods / Constructors

- **method** `Vector4d assign(@Nonnull Vector4d v)`  
  _public_
- **method** `return assign(v.x, v.y, v.z, v.w)`
- **method** `Vector4d assign(double x, double y, double z, double w)`  
  _public_
- **method** `double get(int component)`  
  _public_
- **method** `new IllegalArgumentException("Invalid component: " + component)`
- **method** `boolean isInsideFrustum()`  
  _public_
- **method** `Vector4d lerp(@Nonnull Vector4d dest, double lerpFactor, @Nonnull Vector4d target)`  
  _public_
- **method** `Vector4d newDirection(double x, double y, double z)`  
  _static_
- **method** `Vector4d newPosition(double x, double y, double z)`  
  _static_
- **method** `Vector4d newPosition(@Nonnull Vector3d v)`  
  _static_
- **method** `void perspectiveTransform()`  
  _public_
- **method** `Vector4d setDirection()`  
  _public_
- **method** `Vector4d setPosition()`  
  _public_
- **ctor** `switch(component)`
- **ctor** `this(0.0D, 0.0D, 0.0D, 0.0D)`
- **method** `String toString()`  
  _public_
- **method** `public Vector4d()`
- **method** `public Vector4d(double x, double y, double z, double w)`
- **method** `new Vector4d(x, y, z, 1.0D)`
- **method** `new Vector4d(v.x, v.y, v.z, 1.0D)`
- **method** `new Vector4d(x, y, z, 0.0D)`

