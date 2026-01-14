# builtin/hytalegenerator/newsystem/GridUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/GridUtils.java`

## Types

### class `GridUtils`

```java
public class GridUtils
```

#### Fields

- `int bits`
- `int BUFFER_COUNT_IN_CHUNK_Y`  
  _final_
- `int distance_bufferGrid`
- `return distance_bufferGrid`
- `Vector3i max`
- `Vector3i max`
- `Vector3i max`
- `Vector3i max`
- `Vector3i max`
- `Vector3i max`
- `Vector3i max`
- `Vector3i min`
- `Vector3i min`
- `Vector3i min`
- `Vector3i min`
- `Vector3i min`
- `Vector3i min`
- `Vector3i min`
- `int mod`
- `Vector3i position`
- `return position`
- `int sizeX`
- `int sizeY`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(NVoxelBuffer.SIZE)`
- **ctor** `add(Vector3i.ALL_ONES)`
- **ctor** `add(32, 320, 32)`
- **ctor** `add(Vector3i.ALL_ONES)`
- **ctor** `bitShiftLeft(3, min)`
- **ctor** `bitShiftLeft(3, bounds_bufferGrid.min)`
- **ctor** `bitShiftLeft(3, bounds_bufferGrid.max)`
- **ctor** `bitShiftLeft(3, position_voxelGrid)`
- **ctor** `bitShiftRight(3, bounds_voxelGrid.min)`
- **ctor** `bitShiftRight(3, worldPosition_voxelGrid)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **method** `new Bounds3i(min, max)`
- **ctor** `ceil(max.x, NVoxelBuffer.SIZE.x)`
- **ctor** `ceil(max.y, NVoxelBuffer.SIZE.y)`
- **ctor** `ceil(max.z, NVoxelBuffer.SIZE.z)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `contains(position)`
- **method** `Bounds3i createBounds_fromRadius_originVoxelInclusive(int radius)`  
  _static_
- **method** `Bounds3i createBounds_fromVector_originVoxelInclusive(@Nonnull Vector3i range)`  
  _static_
- **method** `Bounds3i createBufferBoundsInclusive_fromVoxelBounds(@Nonnull Bounds3i bounds_voxelGrid)`  
  _static_
- **method** `Bounds3i createChunkBounds_bufferGrid(int x_chunkGrid, int z_chunkGrid)`  
  _static_
- **method** `Bounds3i createChunkBounds_voxelGrid(int x_chunkGrid, int z_chunkGrid)`  
  _static_
- **method** `Bounds3i createColumnBounds_bufferGrid(@Nonnull Vector3i position_bufferGrid, int minY_bufferGrid, int maxY_bufferGrid)`  
  _static_
- **method** `Bounds3i createColumnBounds_voxelGrid(@Nonnull Vector3i position_bufferGrid, int minY_voxelSpace, int maxY_voxelSpace)`  
  _static_
- **method** `Bounds3i createUnitBounds3i(@Nonnull Vector3i position)`  
  _static_
- **ctor** `dropHash()`
- **ctor** `dropHash()`
- **ctor** `floor(min.x, NVoxelBuffer.SIZE.x)`
- **ctor** `floor(min.y, NVoxelBuffer.SIZE.y)`
- **ctor** `floor(min.z, NVoxelBuffer.SIZE.z)`
- **ctor** `if(mod == 0)`
- **ctor** `if(mod == 0)`
- **ctor** `if(mod == 0)`
- **ctor** `isCorrect()`
- **ctor** `isCorrect()`
- **ctor** `isCorrect()`
- **ctor** `isCorrect()`
- **ctor** `isCorrect()`
- **ctor** `scale(-1)`
- **method** `void setBoundsYToWorldHeight_bufferGrid(@Nonnull Bounds3i bounds_bufferGrid)`  
  _static_
- **method** `void setBoundsYToWorldHeight_voxelGrid(@Nonnull Bounds3i bounds_voxelGrid)`  
  _static_
- **ctor** `setY(0)`
- **ctor** `setY(40)`
- **ctor** `setY(0)`
- **ctor** `setY(320)`
- **method** `int toBufferDistanceInclusive_fromVoxelDistance(int distance_voxelGrid)`  
  _static_
- **method** `void toBufferGrid_fromVoxelGrid(@Nonnull Vector3i worldPosition_voxelGrid)`  
  _static_
- **method** `void toBufferGrid_fromVoxelGridOverlap(@Nonnull Bounds3i bounds_voxelGrid)`  
  _static_
- **method** `int toIndexFromPositionYXZ(@Nonnull Vector3i position, @Nonnull Bounds3i bounds)`  
  _static_
- **method** `Vector3i toIntegerGrid_fromDecimalGrid(@Nonnull Vector3d worldPosition_decimalGrid)`  
  _static_
- **ctor** `toIntFloored(worldPosition_decimalGrid.x)`
- **ctor** `toIntFloored(worldPosition_decimalGrid.y)`
- **ctor** `toIntFloored(worldPosition_decimalGrid.z)`
- **method** `void toVoxelGrid_fromBufferGrid(@Nonnull Bounds3i bounds_bufferGrid)`  
  _static_
- **method** `void toVoxelGrid_fromBufferGrid(@Nonnull Vector3i position_voxelGrid)`  
  _static_
- **method** `void toVoxelGridInsideBuffer_fromWorldGrid(@Nonnull Vector3i worldPosition_voxelGrid)`  
  _static_
- **method** `void toVoxelPosition_fromChunkPosition(@Nonnull Vector3i chunkPosition_voxelGrid)`  
  _static_
- **method** `new Vector3i(x_chunkGrid << 5, 0, z_chunkGrid << 5)`
- **method** `new Vector3i(-radius, -radius, -radius)`
- **method** `new Vector3i(radius + 1, radius + 1, radius + 1)`
- **method** `new Vector3i(x_chunkGrid << 2, 0, z_chunkGrid << 2)`
- **method** `new Vector3i(x_chunkGrid + 1 << 2, 40, z_chunkGrid + 1 << 2)`
- **method** `new Vector3i()`
- **ctor** `wrap(max.x, NVoxelBuffer.SIZE.x)`
- **ctor** `wrap(max.y, NVoxelBuffer.SIZE.y)`
- **ctor** `wrap(max.z, NVoxelBuffer.SIZE.z)`
- **ctor** `wrap(worldPosition_voxelGrid.x, NVoxelBuffer.SIZE.x)`
- **ctor** `wrap(worldPosition_voxelGrid.y, NVoxelBuffer.SIZE.y)`
- **ctor** `wrap(worldPosition_voxelGrid.z, NVoxelBuffer.SIZE.z)`

