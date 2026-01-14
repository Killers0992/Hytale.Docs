# builtin/hytalegenerator/props/prefab/PrefabProp.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/props/prefab/PrefabProp.java`

## Types

### class `PrefabProp`

```java
public class PrefabProp extends Prop /* */
```

#### Fields

- `ArrayVoxelSpace arrayVoxelSpace`
- `ArrayVoxelSpace arrayVoxelSpace1`
- `PrefabBufferCall callInstance`
- `PrefabProp child`
- `StaticDirectionality childDirectionality`
- `int childId`
- `String childPath`
- `RotatedPosition childPosition`
- `RotatedPosition childPosition`
- `List<RotatedPosition> childPositions`  
  _final_
- `List<PrefabBuffer> childPrefabBuffers`
- `List<PrefabBuffer>> childPrefabLoader`
- `PrefabBuffer.ChildPrefab[] childPrefabs`
- `PrefabProp childProp`
- `List<PrefabProp> childProps`  
  _final_
- `Vector3i childWriteRange`
- `ContextDependency contextDependency`  
  _private_
- `ContextDependency contextDependency`
- `Directionality directionality`  
  _final_
- `Holder<EntityStore> entityClone`
- `Vector3d entityPosition`
- `Vector3d entityWorldPosition`
- `FluidMaterial fluid`
- `int i`
- `int i`
- `int i`
- `List<PrefabBuffer> list`
- `boolean loadEntities`  
  _private_
- `Bounds3i localPrefabWriteBounds_voxelGrid`
- `Material material`
- `MaterialCache materialCache`  
  _final_
- `int materialHash`
- `BlockMask materialMask`  
  _final_
- `Vector3i max`
- `int maxRange`
- `Vector3i min`
- `boolean moldChildren`  
  _final_
- `MoldingDirection moldingDirection`  
  _final_
- `VoxelSpace<Integer> moldingOffsets`
- `Pattern moldingPattern`  
  _final_
- `Scanner moldingScanner`  
  _final_
- `String msg`
- `Integer offset`
- `Integer offset`
- `Integer offset`
- `Pattern.Context patternContext`
- `Vector3i patternPosition`
- `EntityPlacementData placementData`
- `Vector3i pointer`
- `Vector3i position`
- `List<RotatedPosition> positions`
- `PrefabBuffer prefab`
- `PrefabBuffer.PrefabBufferAccessor prefabAccess`
- `PrefabBuffer.PrefabBufferAccessor prefabAccess`
- `Bounds3i prefabBounds_voxelGrid`  
  _final_
- `int prefabId`  
  _final_
- `int prefabMaxX`
- `int prefabMaxZ`
- `int prefabMinX`
- `int prefabMinZ`
- `WeightedMap<List<PrefabBuffer>> prefabPool`  
  _final_
- `Vector3i prefabPositionVector`
- `int prefabSizeX`
- `int prefabSizeZ`
- `PrefabProp prop`
- `Random random`
- `int randomIndex`
- `Vector3i readRange`
- `Vector3i rotatedChildPositionVec`
- `PrefabRotation rotation`
- `Scanner scanner`  
  _final_
- `Scanner.Context scannerContext`
- `Scanner.Context scannerContext`
- `RotatedPositionsScanResult scanResult`
- `List<Vector3i> scanResult`
- `SeedGenerator seedGenerator`  
  _final_
- `SolidMaterial solid`
- `SpaceSize space`
- `TransformComponent transformComp`
- `List<Vector3i> validPositions`
- `WeightedMap<List<PrefabBuffer>> weightedChildPrefabs`
- `Material worldMaterial`
- `int worldMaterialHash`
- `int worldX`
- `int worldY`
- `int worldZ`
- `Bounds3i writeBounds_voxelGrid`  
  _final_
- `Vector3i writeRange`
- `Bounds3i writeSpaceBounds_voxelGrid`
- `int y`

#### Methods / Constructors

- **ctor** `add(childPrefabBuffers, 1.0D)`
- **ctor** `add(childProp)`
- **ctor** `add(childPosition)`
- **ctor** `add(Vector3i.ALL_ONES)`
- **ctor** `add(1, 1, 1)`
- **ctor** `add(prefabPositionVector)`
- **ctor** `addEntity(placementData)`
- **ctor** `apply(childPath)`
- **method** `new ArrayVoxelSpace(prefabSizeX, 1, prefabSizeZ)`
- **ctor** `assign(validPosition)`
- **method** `new Bounds3i()`
- **ctor** `catch(Exception e)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `Context(patternPosition, materialSpace, id)`
- **ctor** `Context(pointer, this.moldingPattern, materialSpace, id)`
- **method** `new ContextDependency()`
- **method** `new ContextDependency(readRange, writeRange)`
- **ctor** `for(PrefabBuffer prefab : prefabList)`
- **ctor** `for(PrefabBuffer.ChildPrefab child : childPrefabs)`
- **ctor** `for(int i = 0; i < this.childPositions.size()`
- **ctor** `for(Vector3i validPosition : validPositions)`
- **ctor** `for(RotatedPosition position : positions)`
- **ctor** `for(pointer.x = arrayVoxelSpace.minX()`
- **ctor** `for(pointer.z = arrayVoxelSpace.minZ()`
- **ctor** `for(int i = 0; i < entityWrappers.length; i++)`
- **ctor** `for(int i = 0; i < this.childProps.size()`
- **ctor** `get(i)`
- **ctor** `get(randomIndex)`
- **ctor** `get(i)`
- **ctor** `getBounds()`
- **ctor** `getChildPrefabs()`
- **ctor** `getContent(worldX, 0, worldZ)`
- **ctor** `getContent(worldX, worldY, worldZ)`
- **ctor** `getContent(childPosition.x, 0, childPosition.z)`
- **method** `ContextDependency getContextDependency()`  
  _public_
- **ctor** `getMaterial(solid, fluid)`
- **ctor** `getMax(prefabAccess, rotation)`
- **ctor** `getMaxX(position.rotation)`
- **ctor** `getMaxZ(position.rotation)`
- **ctor** `getMin(prefabAccess, rotation)`
- **ctor** `getMinX(position.rotation)`
- **ctor** `getMinZ(position.rotation)`
- **ctor** `getPosition()`
- **ctor** `getRange()`
- **ctor** `getReadRangeWith(scanner)`
- **ctor** `getRelativeTo(position)`
- **ctor** `getRotationAt(patternContext)`
- **ctor** `getTotalPropBounds_voxelGrid()`
- **method** `Bounds3i getWriteBounds()`  
  _public_
- **ctor** `getWriteRange(prefabAccess)`
- **ctor** `getWriteRange()`
- **method** `Vector3i getWriteRange(PrefabBuffer.PrefabBufferAccessor prefabAccess)`  
  _private_
- **ctor** `hashCode()`
- **ctor** `hashMaterialIds()`
- **ctor** `hashMaterialIds()`
- **ctor** `if(rotation == null)`
- **ctor** `if(this.moldingDirection != MoldingDirection.NONE)`
- **ctor** `if(this.moldingDirection == MoldingDirection.DOWN || this.moldingDirection == MoldingDirection.UP)`
- **ctor** `if(offset != null && this.moldingDirection == MoldingDirection.UP)`
- **ctor** `if(this.moldingDirection == MoldingDirection.DOWN || this.moldingDirection == MoldingDirection.UP)`
- **ctor** `if(transformComp != null)`
- **ctor** `if(transformComp != null)`
- **method** `new IllegalArgumentException("prefab pool contains empty list")`
- **method** `new IllegalArgumentException("prefab pool contains list with null element")`
- **ctor** `intValue()`
- **ctor** `intValue()`
- **ctor** `log(msg)`
- **ctor** `max(new int[] { position.x, position.y, position.z })`
- **ctor** `max(new int[] { childWriteRange.x, childWriteRange.y, childWriteRange.z })`
- **ctor** `max(writeRange.x, maxRange)`
- **ctor** `max(writeRange.y, maxRange)`
- **ctor** `max(writeRange.z, maxRange)`
- **ctor** `maxX()`
- **ctor** `maxZ()`
- **ctor** `mostOf(this.contextDependency, contextDependency)`
- **ctor** `newAccess()`
- **ctor** `newAccess()`
- **ctor** `pick(rand)`
- **method** `PrefabBuffer pickPrefab(Random rand)`  
  _private_
- **ctor** `pickPrefab(random)`
- **method** `void place(@Nonnull Prop.Context context)`  
  _public_
- **ctor** `place(position, context.materialSpace, context.entityBuffer, context.workerId)`
- **method** `void place(RotatedPosition position, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull EntityContainer entityBuffer, @Nonnull WorkerIndexer.Id id)`  
  _private_
- **ctor** `place(childPosition, materialSpace, entityBuffer, id)`
- **method** `new PrefabBufferCall(random, position.rotation)`
- **method** `public PrefabProp(@Nonnull WeightedMap<List<PrefabBuffer>> prefabPool, @Nonnull Scanner scanner, @Nonnull Directionality directionality, @Nonnull MaterialCache materialCache, @Nonnull BlockMask materialMask, @Nonnull PrefabMoldingConfiguration prefabMoldingConfiguration, @Nullable Function<String, List<PrefabBuffer>> childPrefabLoader, @Nonnull SeedBox seedBox, boolean loadEntities)`
- **ctor** `release()`
- **ctor** `release()`
- **ctor** `replace('.', '/')`
- **ctor** `replace("*", "")`
- **ctor** `rotate(entityPosition)`
- **ctor** `rotate(rotatedChildPositionVec)`
- **method** `new RotatedPosition(childPosition.x, y, childPosition.z, childPosition.rotation)`
- **ctor** `scale(-1)`
- **method** `ScanResult scan(@Nonnull Vector3i position, @Nonnull VoxelSpace<Material> materialSpace, @Nonnull WorkerIndexer.Id id)`  
  _public_
- **ctor** `scan(scannerContext)`
- **ctor** `scan(scannerContext)`
- **ctor** `set(offset, pointer.x, 0, pointer.z)`
- **ctor** `set(material, worldX, worldY, worldZ)`
- **ctor** `setOrigin(-position.x - prefabMinX, 0, -position.z - prefabMinZ)`
- **method** `new SpaceSize()`
- **ctor** `toVector3i()`
- **ctor** `toVector3i()`
- **method** `new Vector3i()`
- **method** `new Vector3i(0, position.y, 0)`
- **method** `new Vector3i(childPosition.x, childPosition.y, childPosition.z)`
- **method** `new WeightedMap()`

