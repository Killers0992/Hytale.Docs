# builtin/hytalegenerator/newsystem/views/NPixelBufferView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/views/NPixelBufferView.java`

## Types

### class `NPixelBufferView`

```java
public class NPixelBufferView implements VoxelSpace<T> /* */
```

#### Fields

- `Bounds3i bounds_voxelGrid`  
  _final_
- `NPixelBuffer<T> buffer`
- `NPixelBuffer<T> buffer`
- `NBufferBundle.Access.View bufferAccess`  
  _final_
- `return false`
- `Vector3i localBufferPosition_bufferGrid`
- `Vector3i positionInBuffer_voxelGrid`
- `Vector3i positionInBuffer_voxelGrid`
- `Vector3i size_voxelGrid`  
  _final_
- `return true`
- `Class<T> voxelType`  
  _final_
- `int Y_LEVEL_BUFFER_GRID`  
  _final_
- `int Y_LEVEL_VOXEL_GRID`  
  _final_

#### Methods / Constructors

- **ctor** `buffer()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `contains(position_voxelGrid)`
- **ctor** `contains(position_voxelGrid)`
- **ctor** `contains(position_voxelGrid)`
- **ctor** `contains(position)`
- **method** `void forEach(VoxelConsumer<? super T> action)`  
  _public_
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBuffer(position_voxelGrid)`
- **ctor** `getBuffer(position_voxelGrid)`
- **method** `NPixelBuffer<T> getBuffer(@Nonnull Vector3i position_voxelGrid)`  
  _private_
- **method** `T getContent(int x, int y, int z)`  
  _public_
- **method** `T getContent(@Nonnull Vector3i position_voxelGrid)`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getOriginX()`  
  _public_
- **method** `int getOriginY()`  
  _public_
- **method** `int getOriginZ()`  
  _public_
- **ctor** `getPixelContent(positionInBuffer_voxelGrid)`
- **ctor** `getSize()`
- **method** `boolean isInsideSpace(int x, int y, int z)`  
  _public_
- **method** `boolean isInsideSpace(@Nonnull Vector3i position)`  
  _public_
- **method** `int maxX()`  
  _public_
- **method** `int maxY()`  
  _public_
- **method** `int maxZ()`  
  _public_
- **method** `int minX()`  
  _public_
- **method** `int minY()`  
  _public_
- **method** `int minZ()`  
  _public_
- **method** `public NPixelBufferView(@Nonnull NBufferBundle.Access.View bufferAccess, @Nonnull Class<T> pixelType)`
- **method** `void pasteFrom(@Nonnull VoxelSpace<T> source)`  
  _public_
- **method** `boolean replace(T replacement, int x, int y, int z, @Nonnull Predicate<T> mask)`  
  _public_
- **method** `boolean set(T content, int x, int y, int z)`  
  _public_
- **method** `boolean set(T value, @Nonnull Vector3i position_voxelGrid)`  
  _public_
- **method** `void set(T content)`  
  _public_
- **method** `void setOrigin(int x, int y, int z)`  
  _public_
- **ctor** `setPixelContent(positionInBuffer_voxelGrid, value)`
- **method** `int sizeX()`  
  _public_
- **method** `int sizeY()`  
  _public_
- **method** `int sizeZ()`  
  _public_
- **ctor** `toBufferGrid_fromVoxelGrid(localBufferPosition_bufferGrid)`
- **ctor** `toVoxelGrid_fromBufferGrid(this.bounds_voxelGrid)`
- **ctor** `toVoxelGridInsideBuffer_fromWorldGrid(positionInBuffer_voxelGrid)`
- **ctor** `toVoxelGridInsideBuffer_fromWorldGrid(positionInBuffer_voxelGrid)`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`
- **method** `new UnsupportedOperationException()`

