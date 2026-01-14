# builtin/hytalegenerator/conveyor/stagedconveyor/ContextDependency.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/conveyor/stagedconveyor/ContextDependency.java`

## Types

### class `ContextDependency`

```java
public class ContextDependency
```

#### Fields

- `ContextDependency EMPTY`  
  _static_
- `Vector3i externalDependencyRange`  
  _private_
- `ContextDependency> out`
- `return out`
- `ContextDependency> out`
- `return out`
- `ContextDependency out`
- `return out`
- `Vector3i pad`
- `return pad`
- `Vector3i positioningRange`  
  _private_
- `Vector3i r1`
- `Vector3i r2`
- `Vector3i read`
- `Bounds3i readBounds_voxelGrid`
- `Vector3i readMax_voxelGrid`
- `Vector3i readMin_voxelGrid`
- `Vector3i readRange`  
  _final_
- `Vector3i totalRead`
- `Vector3i totalWrite`
- `Vector3i trashRange`  
  _private_
- `Vector3i w1`
- `Vector3i w2`
- `Vector3i write`
- `Bounds3i writeBounds_voxelGrid`
- `return writeBounds_voxelGrid`
- `Vector3i writeMax_voxelGrid`
- `Vector3i writeMin_voxelGrid`
- `Vector3i writeRange`  
  _final_

#### Methods / Constructors

- **ctor** `add(Vector3i.ALL_ONES)`
- **ctor** `add(Vector3i.ALL_ONES)`
- **method** `new Bounds3i(readMin_voxelGrid, readMax_voxelGrid)`
- **method** `new Bounds3i(writeMin_voxelGrid, writeMax_voxelGrid)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `ContextDependency clone()`  
  _public_
- **method** `ContextDependency> cloneMap(@Nonnull Map<Integer, ContextDependency> map)`
- **method** `public ContextDependency(@Nonnull Vector3i readRange, @Nonnull Vector3i writeRange)`
- **method** `public ContextDependency()`
- **method** `new ContextDependency(totalRead, totalWrite)`
- **method** `new ContextDependency(read, write)`
- **method** `new ContextDependency(this.readRange, this.writeRange)`
- **ctor** `for(ContextDependency dependency : dependencies)`
- **ctor** `for(ContextDependency d : dependencies)`
- **method** `Vector3i getExternalDependencyRange()`  
  _public_
- **method** `Vector3i getPositioningRange()`  
  _public_
- **ctor** `getReadRange()`
- **ctor** `getReadRange()`
- **method** `Vector3i getReadRange()`  
  _public_
- **method** `Vector3i getRequiredPadOf(@Nonnull List<ContextDependency> dependencies)`  
  _static_
- **method** `Bounds3i getTotalPropBounds_voxelGrid()`  
  _public_
- **method** `Vector3i getTrashRange()`  
  _public_
- **ctor** `getWriteRange()`
- **ctor** `getWriteRange()`
- **method** `Vector3i getWriteRange()`  
  _public_
- **ctor** `max(a.readRange, b.readRange)`
- **ctor** `max(a.writeRange, b.writeRange)`
- **method** `ContextDependency mostOf(@Nonnull List<ContextDependency> dependencies)`  
  _static_
- **ctor** `mostOf(out, d)`
- **method** `ContextDependency mostOf(@Nonnull ContextDependency a, @Nonnull ContextDependency b)`  
  _static_
- **ctor** `scale(-1)`
- **ctor** `scale(-1)`
- **ctor** `stack(readBounds_voxelGrid)`
- **method** `ContextDependency> stackMaps(@Nonnull Map<Integer, ContextDependency> under, @Nonnull Map<Integer, ContextDependency> over)`
- **method** `ContextDependency stackOver(@Nonnull ContextDependency other)`  
  _public_
- **ctor** `update()`
- **method** `void update()`  
  _private_
- **method** `new Vector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

