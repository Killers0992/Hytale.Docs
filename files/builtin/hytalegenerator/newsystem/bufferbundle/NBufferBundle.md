# builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/bufferbundle/NBufferBundle.java`

## Types

### class `NBufferBundle`

```java
public class NBufferBundle implements MemInstrument
```

### class `Grid`

```java
static class Grid implements MemInstrument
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

### class `TrackedBuffer`

```java
final class TrackedBuffer extends Record implements MemInstrument
```

### class `Tracker`

```java
static class Tracker implements MemInstrument
```

#### Fields

- `int INITIAL_STAGE_INDEX`  
  _final_
- `int stageIndex`  
  _public_

#### Methods / Constructors

- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **ctor** `Report(4L)`

### class `Access`

```java
static class Access implements MemInstrument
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

### class `MemoryReport`

```java
static class MemoryReport
```

#### Fields

- `int bufferCount`  
  _final_
- `int bufferCount`  
  _final_
- `NBufferType bufferType`  
  _final_
- `NBufferType bufferType`  
  _final_
- `StringBuilder builder`
- `StringBuilder builder`
- `StringBuilder builder`
- `int gridBufferCount`
- `List<GridEntry> gridEntries`  
  _final_
- `MemInstrument.Report gridUsage`
- `MemoryReport memoryReport`
- `return memoryReport`
- `MemInstrument.Report report`  
  _final_
- `MemInstrument.Report report`  
  _final_
- `long size_mb`
- `long size_mb`
- `long total_mb`

#### Methods / Constructors

- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **ctor** `append("Memory Usage Report\n")`
- **ctor** `append(" mb\n")`
- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **method** `int bufferCount()`  
  _public_
- **method** `int bufferCount()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `MemoryReport createMemoryReport()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **ctor** `getMemoryUsage()`
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `int hashCode()`  
  _final_
- **method** `int hashCode()`  
  _final_
- **method** `public MemoryReport()`
- **method** `new MemoryReport()`
- **method** `MemInstrument.Report report()`  
  _public_
- **method** `MemInstrument.Report report()`  
  _public_
- **ctor** `size()`
- **ctor** `size_bytes()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`

### class `GridEntry`

```java
final class GridEntry extends Record
```

#### Fields

- `int bufferCount`  
  _final_
- `NBufferType bufferType`  
  _final_
- `StringBuilder builder`
- `StringBuilder builder`
- `MemInstrument.Report report`  
  _final_
- `long size_mb`
- `long total_mb`

#### Methods / Constructors

- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **ctor** `append("Memory Usage Report\n")`
- **ctor** `append(" mb\n")`
- **method** `int bufferCount()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **ctor** `for(GridEntry entry : this.gridEntries)`
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `int hashCode()`  
  _final_
- **method** `public MemoryReport()`
- **method** `MemInstrument.Report report()`  
  _public_
- **ctor** `size_bytes()`
- **method** `new StringBuilder()`
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`
- **method** `String toString()`  
  _public_
- **ctor** `toString()`

### class `GridEntry`

```java
final class GridEntry extends Record
```

#### Fields

- `int bufferCount`  
  _final_
- `NBufferType bufferType`  
  _final_
- `StringBuilder builder`
- `MemInstrument.Report report`  
  _final_
- `long size_mb`

#### Methods / Constructors

- **ctor** `append(" mb\n")`
- **ctor** `append("\n")`
- **method** `int bufferCount()`  
  _public_
- **method** `NBufferType bufferType()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `public GridEntry(MemInstrument.Report report, int bufferCount, @Nonnull NBufferType bufferType)`
- **method** `int hashCode()`  
  _final_
- **method** `MemInstrument.Report report()`  
  _public_
- **method** `new StringBuilder()`
- **method** `String toString()`  
  _final_
- **method** `String toString(int indentation)`  
  _public_
- **ctor** `toString()`

