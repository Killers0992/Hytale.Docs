# builtin/hytalegenerator/props/QueueProp.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/QueueProp.java`

## Types

### class `QueueProp`

```java
public class QueueProp extends Prop
```

#### Fields

- `QueueScanResult conditionalScanResult`
- `ContextDependency contextDependency`  
  _final_
- `Prop prop`
- `List<Prop> props`  
  _final_
- `ScanResult propScanResult`
- `ScanResult propScanResult`
- `QueueScanResult queueScanResult`
- `return queueScanResult`
- `return queueScanResult`
- `Vector3i readRange`
- `Bounds3i writeBounds_voxelGrid`  
  _final_
- `Vector3i writeRange`

#### Methods / Constructors

- **ctor** `cast(context.scanResult)`
- **method** `QueueScanResult cast(ScanResult scanResult)`  
  _static_
- **ctor** `clone()`
- **method** `new ContextDependency(readRange, writeRange)`
- **ctor** `for(Prop prop : propsQueue)`
- **ctor** `for(Prop prop : this.props)`
- **method** `ContextDependency getContextDependency()`  
  _public_
- **ctor** `getTotalPropBounds_voxelGrid()`
- **method** `Bounds3i getWriteBounds()`  
  _public_
- **method** `new IllegalArgumentException("The provided ScanResult isn't compatible with this prop.")`
- **method** `boolean isNegative()`  
  _public_
- **method** `void place(@Nonnull Prop.Context context)`  
  _public_
- **ctor** `place(context)`
- **method** `public QueueProp(@Nonnull List<Prop> propsQueue)`
- **method** `new QueueScanResult()`
- **method** `ScanResult scan(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `scan(position, materialSpace, id)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

### class `QueueScanResult`

```java
static class QueueScanResult implements ScanResult
```

#### Fields

- `Prop prop`
- `ScanResult propScanResult`

#### Methods / Constructors

- **method** `QueueScanResult cast(ScanResult scanResult)`  
  _static_
- **method** `new IllegalArgumentException("The provided ScanResult isn't compatible with this prop.")`
- **method** `boolean isNegative()`  
  _public_

