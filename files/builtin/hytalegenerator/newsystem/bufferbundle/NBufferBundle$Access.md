# builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$Access.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$Access.java`

## Types

### class `Access`

```java
public class Access implements MemInstrument /* */
```

#### Fields

- `NBufferBundle.Access access`  
  _final_
- `Bounds3i bounds_bufferGrid`  
  _final_
- `Bounds3i bounds_bufferGrid`  
  _final_
- `Vector3i boundsSize_bufferGrid`
- `int bufferCount`
- `NBufferBundle.Grid.TrackedBuffer[] buffers`  
  _final_
- `NBufferBundle.Grid grid`  
  _final_
- `int i`
- `int index`
- `int index`
- `boolean isClosed`  
  _private_
- `Vector3i position_bufferGrid`
- `long size_bytes`
- `NBufferBundle.Grid.TrackedBuffer[] trackedBuffersOutput`

#### Methods / Constructors

- **method** `private Access(@Nonnull NBufferBundle.Grid grid, @Nonnull Bounds3i bounds_bufferGrid)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `void close()`  
  _public_
- **ctor** `contains(bounds_bufferGrid)`
- **ctor** `contains(position_bufferGrid)`
- **ctor** `contains(viewBounds_bufferGrid)`
- **ctor** `contains(position_bufferGrid)`
- **method** `View createView(@Nonnull Bounds3i viewBounds_bufferGrid)`  
  _public_
- **method** `View createView()`  
  _public_
- **ctor** `dropHash()`
- **ctor** `ensureBufferColumnExists(position_bufferGrid, trackedBuffersOutput)`
- **ctor** `for(position_bufferGrid.z = this.bounds_bufferGrid.min.z; position_bufferGrid.z < this.bounds_bufferGrid.max.z; position_bufferGrid.z++)`
- **ctor** `for(position_bufferGrid.x = this.bounds_bufferGrid.min.x; position_bufferGrid.x < this.bounds_bufferGrid.max.x; position_bufferGrid.x++)`
- **ctor** `for(position_bufferGrid.y = 0; position_bufferGrid.y < 40; position_bufferGrid.y++)`
- **method** `Bounds3i getBounds_bufferGrid()`  
  _public_
- **method** `Bounds3i getBounds_bufferGrid()`  
  _public_
- **method** `NBufferBundle.Grid.TrackedBuffer getBuffer(@Nonnull Vector3i position_bufferGrid)`  
  _public_
- **ctor** `getBuffer(position_bufferGrid)`
- **method** `NBufferBundle.Grid.TrackedBuffer getBuffer(@Nonnull Vector3i position_bufferGrid)`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **ctor** `getSize()`
- **ctor** `isCorrect()`
- **method** `void loadGrid()`  
  _private_
- **ctor** `remove(this)`
- **ctor** `Report(size_bytes)`
- **ctor** `setY(0)`
- **ctor** `setY(0)`
- **ctor** `size_bytes()`
- **ctor** `toIndexFromPositionYXZ(position_bufferGrid, this.bounds_bufferGrid)`
- **ctor** `toIndexFromPositionYXZ(position_bufferGrid, this.bounds_bufferGrid)`
- **method** `private View(@Nonnull NBufferBundle.Access access, @Nonnull Bounds3i bounds_bufferGrid)`
- **method** `new View(this, viewBounds_bufferGrid)`
- **method** `new View(this, this.bounds_bufferGrid)`

### class `View`

```java
static class View
```

#### Fields

- `NBufferBundle.Access access`  
  _final_
- `Bounds3i bounds_bufferGrid`  
  _final_

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `contains(bounds_bufferGrid)`
- **ctor** `contains(position_bufferGrid)`
- **method** `Bounds3i getBounds_bufferGrid()`  
  _public_
- **method** `NBufferBundle.Grid.TrackedBuffer getBuffer(@Nonnull Vector3i position_bufferGrid)`  
  _public_
- **ctor** `getBuffer(position_bufferGrid)`
- **method** `private View(@Nonnull NBufferBundle.Access access, @Nonnull Bounds3i bounds_bufferGrid)`

