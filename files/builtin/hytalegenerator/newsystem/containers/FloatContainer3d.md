# builtin/hytalegenerator/newsystem/containers/FloatContainer3d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/containers/FloatContainer3d.java`

## Types

### class `FloatContainer3d`

```java
public class FloatContainer3d
```

#### Fields

- `Bounds3i bounds_voxelGrid`  
  _final_
- `float[] data`  
  _final_
- `int index`
- `int index`
- `Vector3i oldMin_voxelGrid`
- `float outOfBoundsValue`  
  _final_
- `Vector3i size_voxelGrid`  
  _final_

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `contains(position_voxelGrid)`
- **method** `public FloatContainer3d(@Nonnull Bounds3i bounds_voxelGrid, float outOfBoundsValue)`
- **method** `float get(@Nonnull Vector3i position_voxelGrid)`  
  _public_
- **method** `Bounds3i getBounds_voxelGrid()`  
  _public_
- **ctor** `getSize()`
- **method** `void moveMinTo(@Nonnull Vector3i min_voxelGrid)`  
  _public_
- **ctor** `offset(oldMin_voxelGrid)`
- **ctor** `offset(min_voxelGrid)`
- **ctor** `scale(-1)`
- **method** `void set(@Nonnull Vector3i position_voxelGrid, float value)`  
  _public_
- **ctor** `toIndexFromPositionYXZ(position_voxelGrid, this.bounds_voxelGrid)`
- **ctor** `toIndexFromPositionYXZ(position_voxelGrid, this.bounds_voxelGrid)`

