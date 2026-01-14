# math/hitdetection/view/DirectionViewProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/hitdetection/view/DirectionViewProvider.java`

## Types

### class `DirectionViewProvider`

```java
public class DirectionViewProvider implements MatrixProvider /* */
```

#### Fields

- `BuilderCodec<DirectionViewProvider> CODEC`  
  _final_
- `Vector3d DEFAULT_UP`  
  _final_
- `Vector3d direction`  
  _final_
- `boolean invalid`  
  _protected_
- `Matrix4d matrix`  
  _final_
- `double pitch`  
  _protected_
- `double pitchOffset`  
  _protected_
- `Vector3d position`  
  _final_
- `return this`
- `return this`
- `return this`
- `return this`
- `Vector3d up`  
  _final_
- `double yaw`  
  _protected_
- `double yawOffset`  
  _protected_

#### Methods / Constructors

- **ctor** `assign(x, y, z)`
- **ctor** `assign(yaw, pitch)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **ctor** `build()`
- **method** `public DirectionViewProvider()`
- **method** `public DirectionViewProvider(Matrix4d matrix, Vector3d position, Vector3d direction, Vector3d up)`
- **method** `Vector3d getDirection()`  
  _public_
- **method** `Matrix4d getMatrix()`  
  _public_
- **method** `Vector3d getPosition()`  
  _public_
- **ctor** `if(this.invalid)`
- **method** `DirectionViewProvider setDirection(@Nonnull Vector3d vec)`  
  _public_
- **method** `return setDirection(vec.x, vec.y, vec.z)`
- **method** `DirectionViewProvider setDirection(double yaw, double pitch)`  
  _public_
- **method** `DirectionViewProvider setDirection(double x, double y, double z)`  
  _public_
- **method** `DirectionViewProvider setPosition(@Nonnull Vector3d vec)`  
  _public_
- **method** `return setPosition(vec, 0.0D, 0.0D, 0.0D)`
- **method** `DirectionViewProvider setPosition(@Nonnull Vector3d vec, double offsetX, double offsetY, double offsetZ)`  
  _public_
- **method** `return setPosition(vec.x, vec.y, vec.z, offsetX, offsetY, offsetZ)`
- **method** `DirectionViewProvider setPosition(double x, double y, double z)`  
  _public_
- **method** `DirectionViewProvider setPosition(double x, double y, double z, double offsetX, double offsetY, double offsetZ)`  
  _public_
- **method** `return setPosition(x + offsetX, y + offsetY, z + offsetZ)`
- **method** `DirectionViewProvider setUp(double x, double y, double z)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(0.0D, 1.0D, 0.0D)`
- **ctor** `viewDirection(this.position.x, this.position.y, this.position.z, this.direction.x, this.direction.y, this.direction.z, this.up.x, this.up.y, this.up.z)`

