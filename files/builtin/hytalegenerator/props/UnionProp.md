# builtin/hytalegenerator/props/UnionProp.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/UnionProp.java`

## Types

### class `UnionProp`

```java
public class UnionProp extends Prop
```

#### Fields

- `Prop.Context childContext`
- `ContextDependency contextDependency`  
  _final_
- `int i`
- `Prop prop`
- `List<Prop> props`  
  _final_
- `Vector3i readRange`
- `ChainedScanResult scanResult`
- `return scanResult`
- `List<ScanResult> scanResults`
- `List<ScanResult> scanResults`
- `Bounds3i writeBounds_voxelGrid`  
  _final_
- `Vector3i writeRange`

#### Methods / Constructors

- **method** `ChainedScanResult cast(ScanResult scanResult)`  
  _static_
- **method** `new ChainedScanResult()`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `new ContextDependency(readRange, writeRange)`
- **ctor** `for(Prop prop : propChain)`
- **ctor** `for(Prop prop : this.props)`
- **ctor** `for(int i = 0; i < this.props.size()`
- **ctor** `get(i)`
- **ctor** `get(i)`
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
- **ctor** `place(childContext)`
- **method** `ScanResult scan(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id id)`  
  _public_
- **method** `public UnionProp(@Nonnull List<Prop> propChain)`
- **method** `new Vector3i()`
- **method** `new Vector3i()`

### class `ChainedScanResult`

```java
static class ChainedScanResult implements ScanResult
```

#### Fields

- `List<ScanResult> scanResults`

#### Methods / Constructors

- **method** `ChainedScanResult cast(ScanResult scanResult)`  
  _static_
- **method** `new IllegalArgumentException("The provided ScanResult isn't compatible with this prop.")`
- **method** `boolean isNegative()`  
  _public_

