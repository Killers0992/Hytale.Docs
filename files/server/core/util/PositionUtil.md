# server/core/util/PositionUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/util/PositionUtil.java`

## Types

### class `PositionUtil`

```java
public class PositionUtil
```

#### Fields

- `return null`
- `Vector3d position`
- `Vector3f rotation`

#### Methods / Constructors

- **method** `void assign(@Nonnull Position position, @Nonnull Vector3d vector)`  
  _static_
- **method** `void assign(@Nonnull Direction direction, @Nonnull Vector3f vector)`  
  _static_
- **method** `void assign(@Nonnull Position position, @Nonnull Position other)`  
  _static_
- **method** `void assign(@Nonnull Direction direction, @Nonnull Direction other)`  
  _static_
- **method** `boolean equals(@Nonnull Vector3d vector, @Nonnull Position position)`  
  _static_
- **method** `boolean equals(@Nonnull Vector3f vector, @Nonnull Direction direction)`  
  _static_
- **ctor** `getPosition()`
- **ctor** `getRotation()`
- **method** `new Position(position.x, position.y, position.z)`
- **ctor** `return(vector.x == position.x && vector.y == position.y && vector.z == position.z)`
- **ctor** `return(vector.x == direction.pitch && vector.y == direction.yaw && vector.z == direction.roll)`
- **method** `Direction toDirectionPacket(@Nonnull Vector3f rotation)`  
  _static_
- **method** `Position toPositionPacket(@Nonnull Vector3d position)`  
  _static_
- **method** `Vector3f toRotation(@Nonnull Direction orientation)`  
  _static_
- **method** `Transform toTransform(@Nullable Transform transform)`  
  _static_
- **method** `Transform toTransformPacket(@Nonnull Transform transform)`  
  _static_
- **method** `Vector3d toVector3d(@Nonnull Position position_)`  
  _static_
- **method** `new Vector3d(position_.x, position_.y, position_.z)`
- **method** `new Vector3f(orientation.pitch, orientation.yaw, orientation.roll)`

