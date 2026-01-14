# builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$Grid.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle$Grid.java`

## Types

### class `Grid`

```java
public class Grid implements MemInstrument
```

### class `TrackedBuffer`

```java
final class TrackedBuffer extends Record implements MemInstrument
```

#### Fields

- `NBufferBundle.Access access`
- `return access`
- `NBufferBundle.Access access`
- `NBuffer buffer`  
  _final_
- `TrackedBuffer buffer`
- `NBuffer buffer`
- `return false`
- `return false`
- `Vector3i finalPosition_bufferGrid`
- `int i`
- `int i`
- `int i`
- `int i`
- `int i`
- `Vector3i oldest_bufferGrid`
- `Vector3i positionClone_bufferGrid`
- `Vector3i removalPosition_bufferGrid`
- `long size_bytes`
- `long size_bytes`
- `int surplusColumnsCount`
- `< surplusColumnsCount`
- `int surplusCount`
- `Vector3i tilePosition_bufferGrid`
- `NBufferBundle.Tracker tracker`  
  _final_
- `NBufferBundle.Tracker tracker`
- `return true`
- `return true`
- `int y`
- `int y`

#### Methods / Constructors

- **ctor** `Access(this, bounds_bufferGrid)`
- **ctor** `add(access)`
- **ctor** `addLast(tilePosition_bufferGrid)`
- **ctor** `addLast(oldest_bufferGrid)`
- **method** `NBuffer buffer()`  
  _public_
- **ctor** `close()`
- **method** `void closeAllAccesses()`  
  _public_
- **ctor** `containsKey(position_bufferGrid)`
- **ctor** `createBufferColumn(position_bufferGrid, trackedBuffersOut)`
- **method** `void createBufferColumn(@Nonnull Vector3i position_bufferGrid, @Nonnull TrackedBuffer[] trackedBuffersOut)`  
  _private_
- **method** `boolean destroyOldestBufferColumn()`  
  _private_
- **method** `void ensureBufferColumnExists(@Nonnull Vector3i position_bufferGrid, @Nonnull TrackedBuffer[] trackedBuffersOut)`  
  _private_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(NBufferBundle.Access access : this.accessors)`
- **ctor** `for(int i = 0; i < trackedBuffersOut.length; i++)`
- **ctor** `for(int y = 0; y < 40; y++)`
- **ctor** `for(int i = 0; i < surplusColumnsCount; i++)`
- **ctor** `for(int i = 0; i < this.oldestColumnEntryDeque_bufferGrid.size()`
- **ctor** `for(int y = 0; y < 40; y++)`
- **ctor** `for(NBufferBundle.Access access : this.accessors)`
- **ctor** `get(i)`
- **ctor** `get(position_bufferGrid)`
- **ctor** `get(positionClone_bufferGrid)`
- **ctor** `get()`
- **method** `NBufferType getBufferType()`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **method** `private Grid(@Nonnull NBufferType bufferType, int capacity)`
- **method** `int hashCode()`  
  _final_
- **ctor** `if(buffer == null)`
- **method** `boolean isBufferColumnInAccess(@Nonnull Vector3i position_bufferGrid)`  
  _private_
- **ctor** `isEmpty()`
- **ctor** `isValid(buffer)`
- **ctor** `loadGrid()`
- **ctor** `max(capacity, 0)`
- **method** `NBufferBundle.Access openAccess(@Nonnull Bounds3i bounds_bufferGrid)`  
  _public_
- **ctor** `put(finalPosition_bufferGrid, trackedBuffersOut[i])`
- **ctor** `remove(removalPosition_bufferGrid)`
- **ctor** `removeBufferColumn(oldest_bufferGrid)`
- **method** `void removeBufferColumn(@Nonnull Vector3i position_bufferGrid)`  
  _private_
- **ctor** `removeFirst()`
- **ctor** `Report(size_bytes)`
- **ctor** `Report(size_bytes)`
- **ctor** `setY(i + 0)`
- **ctor** `setY(y)`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `size_bytes()`
- **ctor** `size_bytes()`
- **ctor** `size_bytes()`
- **method** `String toString()`  
  _final_
- **method** `public TrackedBuffer(@Nonnull NBufferBundle.Tracker tracker, @Nonnull NBuffer buffer)`
- **method** `new TrackedBuffer(tracker, buffer)`
- **method** `NBufferBundle.Tracker tracker()`  
  _public_
- **ctor** `Tracker()`
- **ctor** `tryTrimSurplus(40)`
- **method** `void tryTrimSurplus(int extraRoom)`  
  _private_
- **method** `new Vector3i(position_bufferGrid)`
- **method** `new Vector3i(position_bufferGrid.x, y, position_bufferGrid.z)`
- **method** `new Vector3i(position_bufferGrid.x, 0, position_bufferGrid.z)`
- **method** `new Vector3i(position_bufferGrid)`

