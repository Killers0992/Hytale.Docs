# server/core/universe/world/connectedblocks/Rotation3D.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/connectedblocks/Rotation3D.java`

## Types

### class `Rotation3D`

```java
public class Rotation3D
```

#### Fields

- `Rotation rotationPitch`  
  _public_
- `Rotation rotationRoll`  
  _public_
- `Rotation rotationYaw`  
  _public_
- `return this`
- `Vector3f vector3f`

#### Methods / Constructors

- **method** `void add(@Nonnull Rotation3D toAdd)`  
  _public_
- **ctor** `add(toAdd.rotationYaw)`
- **ctor** `add(toAdd.rotationPitch)`
- **ctor** `add(toAdd.rotationRoll)`
- **method** `void assign(Rotation yaw, Rotation pitch, Rotation roll)`  
  _public_
- **method** `void assign(@Nonnull RotationTuple rotation)`  
  _public_
- **method** `void negate()`  
  _public_
- **ctor** `rotate(vector3f, rotationYawToRotate, rotationPitchToRotate, rotationRollToRotate)`
- **method** `Rotation3D rotateSelfBy(@Nonnull Rotation rotationYawToRotate, @Nonnull Rotation rotationPitchToRotate, @Nonnull Rotation rotationRollToRotate)`  
  _public_
- **method** `void rotateSelfBy(@Nonnull Rotation3D rotation)`  
  _public_
- **ctor** `rotateSelfBy(rotation.rotationYaw, rotation.rotationPitch, rotation.rotationRoll)`
- **method** `public Rotation3D(Rotation rotationYaw, Rotation rotationPitch, Rotation rotationRoll)`
- **method** `void subtract(@Nonnull Rotation3D toSubtract)`  
  _public_
- **ctor** `subtract(toSubtract.rotationYaw)`
- **ctor** `subtract(toSubtract.rotationPitch)`
- **ctor** `subtract(toSubtract.rotationRoll)`

