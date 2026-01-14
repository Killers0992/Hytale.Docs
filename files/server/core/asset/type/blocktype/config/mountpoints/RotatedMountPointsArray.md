# server/core/asset/type/blocktype/config/mountpoints/RotatedMountPointsArray.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blocktype/config/mountpoints/RotatedMountPointsArray.java`

## Types

### class `RotatedMountPointsArray`

```java
public class RotatedMountPointsArray
```

#### Fields

- `ArrayCodec<BlockMountPoint> CHILD`  
  _final_
- `Codec<RotatedMountPointsArray> CODEC`  
  _final_
- `ObjectArrayList<BlockMountPoint> objectArrayList`
- `BlockMountPoint[] raw`  
  _private_
- `BlockMountPoint[][] rotated`  
  _transient_
- `BlockMountPoint rotated`
- `RotationTuple rotation`
- `BlockMountPoint[] value`
- `return value`

#### Methods / Constructors

- **ctor** `add(rotated)`
- **ctor** `for(BlockMountPoint mountPoint : this.raw)`
- **ctor** `get(rotationIndex)`
- **method** `BlockMountPoint[] getRaw()`  
  _public_
- **method** `BlockMountPoint[] getRotated(int rotationIndex)`  
  _public_
- **ctor** `if(this.rotated == null)`
- **ctor** `if(value == null)`
- **method** `new ObjectArrayList()`
- **method** `public RotatedMountPointsArray()`
- **method** `public RotatedMountPointsArray(BlockMountPoint[] raw)`
- **method** `int size()`  
  _public_
- **ctor** `toArray(x$0 -> new BlockMountPoint[x$0])`

