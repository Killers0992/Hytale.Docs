# builtin/hytalegenerator/newsystem/views/NVoxelBufferView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/views/NVoxelBufferView.java`

## Types

### class `NVoxelBufferView`

```java
public class NVoxelBufferView implements VoxelSpace<T>
```

#### Fields

- `Bounds3i bounds_voxelGrid`  
  _final_
- `NVoxelBuffer<T> buffer`
- `NVoxelBuffer<T> buffer`
- `NBufferBundle.Access.View bufferAccess`  
  _final_
- `NVoxelBuffer<T> destinationBuffer`
- `return false`
- `Vector3i localBufferPosition_bufferGrid`
- `Vector3i pos_bufferGrid`
- `Vector3i positionInBuffer_voxelGrid`
- `Vector3i positionInBuffer_voxelGrid`
- `Vector3i size_voxelGrid`  
  _final_
- `NVoxelBuffer<T> sourceBuffer`
- `Bounds3i thisBounds_bufferGrid`
- `return true`
- `Class<T> voxelType`  
  _final_

#### Methods / Constructors

- **ctor** `buffer()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `contains(this.bounds_voxelGrid)`
- **ctor** `contains(position_voxelGrid)`
- **ctor** `contains(position_voxelGrid)`
- **ctor** `contains(position)`
- **method** `void copyFrom(@Nonnull NVoxelBufferView<T> source)`  
  _public_
- **method** `void forEach(VoxelConsumer<? super T> action)`  
  _public_
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBuffer_fromBufferGrid(pos_bufferGrid)`
- **ctor** `getBuffer_fromBufferGrid(pos_bufferGrid)`
- **method** `return getBuffer_fromBufferGrid(localBufferPosition_bufferGrid)`
- **method** `NVoxelBuffer<T> getBuffer_fromBufferGrid(@Nonnull Vector3i position_bufferGrid)`  
  _private_
- **ctor** `getBuffer_fromVoxelGrid(position_voxelGrid)`
- **ctor** `getBuffer_fromVoxelGrid(position_voxelGrid)`
- **method** `NVoxelBuffer<T> getBuffer_fromVoxelGrid(@Nonnull Vector3i position_voxelGrid)`  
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
- **ctor** `getSize()`
- **ctor** `getVoxelContent(positionInBuffer_voxelGrid)`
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
- **method** `public NVoxelBufferView(@Nonnull NBufferBundle.Access.View bufferAccess, @Nonnull Class<T> voxelType)`
- **method** `void pasteFrom(@Nonnull VoxelSpace<T> source)`  
  _public_
- **ctor** `reference(sourceBuffer)`
- **method** `boolean replace(T replacement, int x, int y, int z, @Nonnull Predicate<T> mask)`  
  _public_
- **method** `boolean set(T content, int x, int y, int z)`  
  _public_
- **method** `boolean set(T content, @Nonnull Vector3i position_voxelGrid)`  
  _public_
- **method** `void set(T content)`  
  _public_
- **method** `void setOrigin(int x, int y, int z)`  
  _public_
- **ctor** `setVoxelContent(positionInBuffer_voxelGrid, content)`
- **ctor** `setX(thisBounds_bufferGrid.min.x)`
- **ctor** `setY(thisBounds_bufferGrid.min.y)`
- **ctor** `setZ(thisBounds_bufferGrid.min.z)`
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
- **method** `new Vector3i()`

