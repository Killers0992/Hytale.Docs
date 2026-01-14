# builtin/hytalegenerator/props/ColumnProp.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/ColumnProp.java`

## Types

### class `ColumnProp`

```java
public class ColumnProp extends Prop /* */
```

#### Fields

- `BlockMask blockMask`  
  _final_
- `Material[] blocks`
- `Material[] blocks0`  
  _final_
- `Material[] blocks180`  
  _final_
- `Material[] blocks270`  
  _final_
- `Material[] blocks90`  
  _final_
- `ContextDependency contextDependency`  
  _final_
- `Directionality directionality`  
  _final_
- `int i`
- `int i`
- `Pattern.Context patternContext`
- `Vector3i patternPosition`
- `List<RotatedPosition> positions`
- `Material propBlock`
- `Vector3i readRange`
- `PrefabRotation rotation`
- `PrefabRotation rotation`
- `Scanner scanner`  
  _final_
- `Scanner.Context scannerContext`
- `RotatedPositionsScanResult scanResult`
- `List<Vector3i> validPositions`
- `Material worldMaterial`
- `int worldMaterialHash`
- `Bounds3i writeBounds_voxelGrid`  
  _final_
- `Vector3i writeRange`
- `SpaceSize writeSpace`
- `int y`
- `int[] yPositions`  
  _final_

#### Methods / Constructors

- **ctor** `assign(validPosition)`
- **ctor** `clone()`
- **method** `public ColumnProp(@Nonnull List<Integer> propYPositions, @Nonnull List<Material> blocks, @Nonnull BlockMask blockMask, @Nonnull Scanner scanner, @Nonnull Directionality directionality, @Nonnull MaterialCache materialCache)`
- **ctor** `Context(patternPosition, materialSpace, id)`
- **method** `new ContextDependency(readRange, writeRange)`
- **ctor** `for(int i = 0; i < this.yPositions.length; i++)`
- **ctor** `for(Vector3i validPosition : validPositions)`
- **ctor** `for(RotatedPosition position : positions)`
- **ctor** `for(int i = 0; i < this.yPositions.length; i++)`
- **ctor** `get(i)`
- **ctor** `getContent(position.x, y, position.z)`
- **method** `ContextDependency getContextDependency()`  
  _public_
- **ctor** `getRange()`
- **ctor** `getReadRangeWith(scanner)`
- **ctor** `getRotationAt(patternContext)`
- **ctor** `getTotalPropBounds_voxelGrid()`
- **method** `Bounds3i getWriteBounds()`  
  _public_
- **ctor** `hashMaterialIds()`
- **ctor** `if(rotation == null)`
- **method** `new IllegalArgumentException("blocks and positions sizes don't match")`
- **ctor** `intValue()`
- **method** `new MatchException(null, null)`
- **method** `void place(@Nonnull Prop.Context context)`  
  _public_
- **ctor** `place(position, context.materialSpace)`
- **method** `void place(@Nonnull RotatedPosition position, @Nonnull VoxelSpace<Material> materialSpace)`  
  _private_
- **method** `ScanResult scan(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `scan(scannerContext)`
- **ctor** `set(propBlock, position.x, y, position.z)`
- **ctor** `switch(rotation)`
- **method** `new Vector3i()`

