# server/worldgen/cave/shape/CaveNodeShapeUtils.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/CaveNodeShapeUtils.java`

## Types

### class `CaveNodeShapeUtils`

```java
public class CaveNodeShapeUtils
```

#### Fields

- `int block`
- `BlockType blockType`
- `double dx`
- `double dy`
- `double dz`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `double fh`
- `double fv`
- `double fx`
- `double fx`
- `double fy`
- `double fy`
- `double fz`
- `double fz`
- `double height`
- `double invLen`
- `BiDoubleToDoubleFunction LEFT`  
  _final_
- `double len`
- `double len2`
- `BiDoubleToDoubleFunction MAX`  
  _final_
- `BiDoubleToDoubleFunction MIN`  
  _final_
- `double nx`
- `double ny`
- `double nz`
- `Vector3d offset`
- `return offset`
- `return offset`
- `int parent`
- `IBlockFluidCondition parentCondition`
- `int parentFluid`
- `int parentY`
- `byte priority`
- `double radius`
- `return radius`
- `double radius`
- `return radius`
- `double radius`
- `return radius`
- `BiDoubleToDoubleFunction RIGHT`  
  _final_
- `RequiredBlockFaceSupport[]> supportsMap`
- `return true`
- `return true`
- `double width`
- `double x`
- `double x`
- `double x`
- `double y`
- `double y`
- `double y`
- `double z`
- `double z`
- `double z`

#### Methods / Constructors

- **ctor** `apply(width, height)`
- **method** `new AssertionError("Not all cases covered!")`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **ctor** `assign(x, y, z)`
- **ctor** `clone()`
- **ctor** `containsKey(BlockFace.UP)`
- **ctor** `eval(parent, parentFluid)`
- **ctor** `fractionX(tx)`
- **ctor** `fractionY(ty)`
- **ctor** `fractionZ(tz)`
- **ctor** `get(x, y, z)`
- **ctor** `getAsset(block)`
- **ctor** `getBlock(cx, parentY, cz)`
- **ctor** `getBlock(x, y, z)`
- **ctor** `getBlockEntry()`
- **method** `Vector3d getBoxAnchor(@Nonnull Vector3d vector, @Nonnull IWorldBounds bounds, double tx, double ty, double tz)`  
  _static_
- **method** `int getCoverHeight(int lowest, int lowestPossible, int highest, int highestPossible, boolean heightLimited, @Nonnull CaveNodeType.CaveNodeCoverEntry cover, @Nonnull CaveNodeType.CaveNodeCoverEntry.Entry entry)`  
  _static_
- **method** `double getEndHeight(@Nullable CaveNode node, @Nonnull IDoubleRange range, Random random)`  
  _static_
- **method** `double getEndRadius(@Nullable CaveNode node, @Nonnull IDoubleRange range, Random random)`  
  _static_
- **method** `double getEndRadius(@Nonnull CaveNodeShape shape, @Nonnull BiDoubleToDoubleFunction widthHeightSelector)`  
  _static_
- **method** `double getEndWidth(@Nullable CaveNode node, @Nonnull IDoubleRange range, Random random)`  
  _static_
- **ctor** `getFilling(random)`
- **method** `BlockFluidEntry getFillingBlock(@Nonnull CaveType cave, @Nonnull CaveNodeType node, int y, @Nonnull Random random)`  
  _static_
- **ctor** `getFluid(cx, parentY, cz)`
- **ctor** `getHeightAt(1.0D)`
- **method** `Vector3d getLineAnchor(@Nonnull Vector3d vector, @Nonnull Vector3d o, @Nonnull Vector3d v, double t)`  
  _static_
- **method** `Vector3d getOffset(@Nullable CaveNode parent, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry)`  
  _static_
- **ctor** `getOffset()`
- **ctor** `getOffset()`
- **ctor** `getOffset()`
- **ctor** `getParentCondition()`
- **method** `Vector3d getPipeAnchor(@Nonnull Vector3d vector, @Nonnull Vector3d o, @Nonnull Vector3d v, double rx, double ry, double rz, double t, double tv, double th)`  
  _static_
- **method** `return getRadialProjection(vector, origin.x, origin.y, origin.z, rx, ry, rz, fx, fy, fz)`
- **method** `return getRadialProjection(vector, x, y, z, rx, ry, rz, fx, fy, fz)`
- **method** `Vector3d getRadialProjection(@Nonnull Vector3d vector, double x, double y, double z, double rx, double ry, double rz, double tx, double ty, double tz)`  
  _static_
- **ctor** `getRadius2()`
- **ctor** `getRadius2()`
- **method** `Vector3d getSphereAnchor(@Nonnull Vector3d vector, @Nonnull Vector3d origin, double rx, double ry, double rz, double tx, double ty, double tz)`  
  _static_
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getWidthAt(1.0D)`
- **ctor** `if(node != null)`
- **ctor** `if(radius != -1.0D)`
- **ctor** `if(node != null)`
- **ctor** `if(radius != -1.0D)`
- **ctor** `if(node != null)`
- **ctor** `if(radius != -1.0D)`
- **ctor** `if(shape instanceof CylinderCaveNodeShape)`
- **ctor** `if(shape instanceof PipeCaveNodeShape)`
- **ctor** `if(shape instanceof DistortedCaveNodeShape)`
- **method** `boolean invalidateCover(int x, int y, int z, CaveNodeType.CaveNodeCoverType type, @Nonnull ChunkGeneratorExecution execution, @Nonnull BlockTypeAssetMap<String, BlockType> blockTypeMap)`  
  _static_
- **method** `boolean isCoverMatchingParent(int cx, int cz, int y, @Nonnull ChunkGeneratorExecution execution, @Nonnull CaveNodeType.CaveNodeCoverEntry cover)`  
  _static_
- **ctor** `length()`
- **method** `new MatchException(null, null)`
- **ctor** `rotate(offset)`
- **ctor** `sqrt(1.0D / len2)`
- **ctor** `switch(type)`

