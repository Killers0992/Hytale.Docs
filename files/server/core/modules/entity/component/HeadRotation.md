# server/core/modules/entity/component/HeadRotation.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/component/HeadRotation.java`

## Types

### class `HeadRotation`

```java
public class HeadRotation implements Component<EntityStore> /* */
```

#### Fields

- `Vector3i axisDirection`
- `BuilderCodec<HeadRotation> CODEC`  
  _final_
- `double len`
- `float pitch`
- `float roll`
- `Vector3f rotation`  
  _final_
- `double x`
- `double y`
- `float yaw`
- `double z`

#### Methods / Constructors

- **ctor** `assign(rotation)`
- **ctor** `assign(rotation)`
- **ctor** `assign(yaw, pitch)`
- **ctor** `build()`
- **method** `HeadRotation clone()`  
  _public_
- **ctor** `cos(pitch)`
- **ctor** `cos(yaw)`
- **method** `Axis getAxis()`  
  _public_
- **method** `Vector3i getAxisDirection()`  
  _public_
- **method** `Vector3i getAxisDirection(@Nonnull Vector3i result)`  
  _public_
- **ctor** `getAxisDirection()`
- **method** `Vector3i getAxisDirection(float pitch, float yaw, @Nonnull Vector3i result)`  
  _static_
- **method** `HeadRotation> getComponentType()`
- **method** `Vector3d getDirection()`  
  _public_
- **method** `Vector3d getDirection(float pitch, float yaw, @Nonnull Vector3d result)`  
  _static_
- **ctor** `getHeadRotationComponentType()`
- **method** `Vector3i getHorizontalAxisDirection()`  
  _public_
- **ctor** `getPitch()`
- **ctor** `getRoll()`
- **method** `Vector3f getRotation()`  
  _public_
- **ctor** `getYaw()`
- **method** `public HeadRotation(@Nonnull Vector3f rotation)`
- **method** `new HeadRotation(this.rotation)`
- **method** `public HeadRotation()`
- **method** `new IllegalStateException("Pitch can't be NaN")`
- **method** `new IllegalStateException("Yaw can't be NaN")`
- **method** `new IllegalStateException("Pitch can't be NaN")`
- **method** `new IllegalStateException("Yaw can't be NaN")`
- **ctor** `setPitch(pitch)`
- **ctor** `setRoll(roll)`
- **method** `void setRotation(@Nonnull Vector3f rotation)`  
  _public_
- **ctor** `setYaw(yaw)`
- **ctor** `sin(yaw)`
- **ctor** `sin(pitch)`
- **method** `void teleportRotation(@Nonnull Vector3f rotation)`  
  _public_
- **method** `new Vector3f()`

