# server/core/asset/type/blocktype/config/mountpoints/BlockMountPoint.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/mountpoints/BlockMountPoint.java`

## Types

### class `BlockMountPoint`

```java
public class BlockMountPoint
```

#### Fields

- `BuilderCodec<BlockMountPoint> CODEC`  
  _final_
- `BlockMountPoint[] EMPTY_ARRAY`  
  _final_
- `Vector3f offset`  
  _private_
- `Vector3f rotatedOffset`
- `Vector3f rotation`
- `return rotation`
- `RotationTuple rotationTuple`
- `float yawOffSetDegrees`  
  _private_

#### Methods / Constructors

- **ctor** `add(this.offset.x, this.offset.y, this.offset.z)`
- **ctor** `addYaw(3.1415927F)`
- **method** `public BlockMountPoint()`
- **method** `public BlockMountPoint(Vector3f offset, float yawOffSetDegrees)`
- **method** `new BlockMountPoint(rotatedOffset, this.yawOffSetDegrees)`
- **ctor** `build()`
- **method** `Vector3f computeRotationEuler(@Nonnull int rotationIndex)`  
  _public_
- **method** `Vector3f computeWorldSpacePosition(@Nonnull Vector3i blockLoc)`  
  _public_
- **ctor** `get(rotationIndex)`
- **method** `Vector3f getOffset()`  
  _public_
- **method** `float getYawOffSetDegrees()`  
  _public_
- **method** `BlockMountPoint rotate(@Nonnull Rotation yaw, @Nonnull Rotation pitch, @Nonnull Rotation roll)`  
  _public_
- **ctor** `rotate(this.offset, yaw, pitch, roll)`

