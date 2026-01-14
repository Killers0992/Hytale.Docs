# builtin/hytalegenerator/newsystem/views/NEntityBufferView.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/views/NEntityBufferView.java`

## Types

### class `NEntityBufferView`

```java
public class NEntityBufferView implements EntityContainer
```

#### Fields

- `NBufferBundle.Access.View access`  
  _final_
- `Bounds3i bounds_bufferGrid`  
  _final_
- `Bounds3i bounds_voxelGrid`  
  _final_
- `NEntityBuffer buffer`
- `NEntityBuffer buffer`
- `NEntityBuffer destinationBuffer`
- `Vector3d entityPosition_voxelGrid`
- `Vector3d holderPosition_voxelGrid`
- `Vector3i pos_bufferGrid`
- `Vector3i position_bufferGrid`
- `Vector3i position_bufferGrid`
- `NEntityBuffer sourceBuffer`
- `Bounds3i thisBounds_bufferGrid`
- `TransformComponent transform`

#### Methods / Constructors

- **ctor** `add(holderPosition_voxelGrid)`
- **method** `void addEntity(@Nonnull EntityPlacementData entityPlacementData)`  
  _public_
- **ctor** `addEntity(entityPlacementData)`
- **ctor** `buffer()`
- **ctor** `buffer()`
- **ctor** `clone()`
- **ctor** `contains(this.bounds_voxelGrid)`
- **ctor** `contains(position_bufferGrid)`
- **method** `void copyFrom(@Nonnull NEntityBufferView source)`  
  _public_
- **ctor** `copyFrom(sourceBuffer)`
- **method** `void forEach(@Nonnull Consumer<EntityPlacementData> consumer)`  
  _public_
- **ctor** `forEach(consumer)`
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBounds_bufferGrid()`
- **ctor** `getBuffer_fromBufferGrid(position_bufferGrid)`
- **method** `NEntityBuffer getBuffer_fromBufferGrid(@Nonnull Vector3i position_bufferGrid)`  
  _private_
- **ctor** `getBuffer_fromBufferGrid(pos_bufferGrid)`
- **ctor** `getBuffer_fromBufferGrid(pos_bufferGrid)`
- **ctor** `getPosition()`
- **method** `boolean isInsideBuffer(int x, int y, int z)`  
  _public_
- **method** `public NEntityBufferView(@Nonnull NBufferBundle.Access.View bufferAccess)`
- **ctor** `setX(this.bounds_bufferGrid.min.x)`
- **ctor** `setX(thisBounds_bufferGrid.min.x)`
- **ctor** `setY(this.bounds_bufferGrid.min.y)`
- **ctor** `setY(thisBounds_bufferGrid.min.y)`
- **ctor** `setZ(this.bounds_bufferGrid.min.z)`
- **ctor** `setZ(thisBounds_bufferGrid.min.z)`
- **ctor** `toBufferGrid_fromVoxelGrid(position_bufferGrid)`
- **ctor** `toIntegerGrid_fromDecimalGrid(entityPosition_voxelGrid)`
- **ctor** `toVector3d()`
- **ctor** `toVoxelGrid_fromBufferGrid(this.bounds_voxelGrid)`
- **method** `new Vector3i()`

