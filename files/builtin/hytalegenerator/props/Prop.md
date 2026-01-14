# builtin/hytalegenerator/props/Prop.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/Prop.java`

## Types

### class `Prop`

```java
abstract class Prop
```

#### Fields

- `ContextDependency contextDependency`  
  _final_
- `return contextDependency`
- `double distanceFromBiomeEdge`  
  _public_
- `EntityContainer entityBuffer`  
  _public_
- `VoxelSpace<Material> materialSpace`  
  _public_
- `ScanResult scanResult`  
  _final_
- `return scanResult`
- `ScanResult scanResult`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_
- `Bounds3i writeBounds_voxelGrid`  
  _final_
- `return writeBounds_voxelGrid`

#### Methods / Constructors

- **method** `new Bounds3i()`
- **method** `public Context(@Nonnull ScanResult scanResult, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull EntityContainer entityBuffer, WorkerIndexer.Id workerId, double distanceFromBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`
- **method** `ContextDependency getContextDependency()`  
  _abstract_
- **method** `ContextDependency getContextDependency()`  
  _public_
- **method** `Bounds3i getWriteBounds()`  
  _abstract_
- **method** `Bounds3i getWriteBounds()`  
  _public_
- **method** `boolean isNegative()`  
  _public_
- **method** `Prop noProp()`  
  _static_
- **method** `void place(@Nonnull Context paramContext)`  
  _abstract_
- **method** `void place(@Nonnull Prop.Context context)`  
  _public_
- **method** `ScanResult scan(@Nonnull Vector3i paramVector3i, @Nonnull VoxelSpace<Material> paramVoxelSpace, @Nonnull WorkerIndexer.Id paramId)`  
  _abstract_

### class `Context`

```java
static class Context
```

#### Fields

- `double distanceFromBiomeEdge`  
  _public_
- `EntityContainer entityBuffer`  
  _public_
- `VoxelSpace<Material> materialSpace`  
  _public_
- `ScanResult scanResult`  
  _public_
- `WorkerIndexer.Id workerId`  
  _public_

#### Methods / Constructors

- **method** `public Context(@Nonnull ScanResult scanResult, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull EntityContainer entityBuffer, WorkerIndexer.Id workerId, double distanceFromBiomeEdge)`
- **method** `public Context(@Nonnull Context other)`

