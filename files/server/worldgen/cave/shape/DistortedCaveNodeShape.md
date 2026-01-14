# server/worldgen/cave/shape/DistortedCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/DistortedCaveNodeShape.java`

## Types

### class `DistortedCaveNodeShape`

```java
public class DistortedCaveNodeShape implements CaveNodeShape /* */
```

#### Fields

- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `BlockFluidEntry blockEntry`
- `BlockType> blockTypeMap`
- `CaveNodeType caveNodeType`
- `CaveType caveType`  
  _final_
- `CaveType caveType`
- `int ceiling`
- `int ceilingY`
- `double ceilingY`
- `double centerY`
- `double centerY`
- `double centerY`
- `double centerY`
- `GeneratedBlockChunk chunk`
- `int chunkHeight`
- `int chunkHighX`
- `int chunkHighZ`
- `int chunkLowX`
- `int chunkLowZ`
- `CaveNodeType.CaveNodeCoverEntry[] covers`
- `int current`
- `int currentFluid`
- `int cx`
- `int cz`
- `Vector3d direction`
- `ShapeDistortion distortion`  
  _final_
- `ShapeDistortion distortion`  
  _final_
- `double endHeight`
- `double endWidth`
- `CaveNodeType.CaveNodeCoverEntry.Entry entry`
- `int environment`
- `return false`
- `return false`
- `int floor`
- `int floorY`
- `double floorY`
- `boolean heightLimited`
- `IDoubleRange heightRange`  
  _final_
- `int highest`
- `int highestPossible`
- `int i`
- `boolean inheritParentRadius`  
  _final_
- `GeneralNoise.InterpolationFunction interpolation`  
  _final_
- `boolean isCandidateBlock`
- `double length`
- `IDoubleRange lengthRange`  
  _final_
- `int lowest`
- `int lowestPossible`
- `int maximumY`
- `int maxX`
- `int maxY`
- `int maxY`
- `int maxY`
- `int maxZ`
- `double midHeight`
- `IDoubleRange midHeightRange`  
  _final_
- `double midWidth`
- `IDoubleRange midWidthRange`  
  _final_
- `int minX`
- `int minY`
- `int minY`
- `int minY`
- `int minZ`
- `Vector3d offset`
- `Vector3d origin`
- `return origin`
- `DistortedShape shape`  
  _final_
- `DistortedShape shape`
- `IWorldBounds shapeBounds`
- `DistortedShape.Factory shapeFactory`  
  _final_
- `double shapeHeight`
- `double shapeHeight`
- `double shapeHeight`
- `double shapeHeight`
- `double startHeight`
- `double startWidth`
- `boolean surfaceLimited`
- `double t`
- `double t`
- `double t`
- `double t`
- `IDoubleRange widthRange`  
  _final_
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `add(offset)`
- **ctor** `clampPitch(pitch)`
- **ctor** `create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, this.interpolation)`
- **method** `public DistortedCaveNodeShape(CaveType caveType, DistortedShape shape, ShapeDistortion distortion)`
- **method** `new DistortedCaveNodeShape(caveType, shape, this.distortion)`
- **method** `public DistortedCaveNodeShapeGenerator(DistortedShape.Factory shapeFactory, IDoubleRange widthRange, IDoubleRange heightRange, @Nullable IDoubleRange midWidthRange, @Nullable IDoubleRange midHeightRange, @Nullable IDoubleRange lengthRange, boolean inheritParentRadius, ShapeDistortion distortion, @Nullable GeneralNoise.InterpolationFunction interpolation)`
- **ctor** `for(int x = minX; x <= maxX; x++)`
- **ctor** `for(int z = minZ; z <= maxZ; z++)`
- **ctor** `for(int y = floorY; y <= ceilingY; y++)`
- **ctor** `for(CaveNodeType.CaveNodeCoverEntry cover : covers)`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d position, float yaw, float pitch)`  
  _public_
- **ctor** `get(random)`
- **method** `Vector3d getAnchor(Vector3d vector, double tx, double ty, double tz)`  
  _public_
- **ctor** `getAnchor(vector, tx, ty, tz)`
- **ctor** `getAssetMap()`
- **ctor** `getBlock(cx, y, cz)`
- **method** `IWorldBounds getBounds()`  
  _public_
- **ctor** `getBounds()`
- **ctor** `getCaveNodeType()`
- **ctor** `getCaveType()`
- **ctor** `getCeiling(seed, x, z, centerY, shapeHeight, maxY)`
- **ctor** `getCeiling(seed, x, z, centerY, shapeHeight, maximumY)`
- **method** `int getCeiling(int seed, double x, double z, double centerY, double height, int maxY)`  
  _private_
- **ctor** `getCeiling(x, z, centerY, height)`
- **ctor** `getCeilingFactor(seed, x, z)`
- **method** `double getCeilingPosition(int seed, double x, double z)`  
  _public_
- **ctor** `getChunk()`
- **ctor** `getCoverHeight(lowest, lowestPossible, highest, highestPossible, heightLimited, cover, entry)`
- **ctor** `getCovers()`
- **ctor** `getDirection(yaw, pitch, length)`
- **method** `Vector3d getDirection(double yaw, double pitch, double length)`  
  _static_
- **method** `Vector3d getEnd()`  
  _public_
- **ctor** `getEnd()`
- **ctor** `getEndHeight(parentNode, fallback, random)`
- **ctor** `getEndWidth(parentNode, fallback, random)`
- **ctor** `getEnvironment()`
- **ctor** `getFillingBlock(caveType, caveNodeType, y, random)`
- **ctor** `getFillingBlock(caveType, caveNodeType, lowest - 1, random)`
- **ctor** `getFillingBlock(caveType, caveNodeType, highest + 1, random)`
- **ctor** `getFloor(seed, x, z, centerY, shapeHeight, minY)`
- **ctor** `getFloor(seed, x, z, centerY, shapeHeight, minY)`
- **method** `int getFloor(int seed, double x, double z, double centerY, double height, int minY)`  
  _private_
- **ctor** `getFloor(x, z, centerY, height)`
- **ctor** `getFloorFactor(seed, x, z)`
- **method** `double getFloorPosition(int seed, double x, double z)`  
  _public_
- **ctor** `getFluid(cx, y, cz)`
- **ctor** `getHeight(cx, cz)`
- **ctor** `getHeightAtProjection(seed, x, z, t, centerY, this.caveType, this.distortion)`
- **ctor** `getHeightAtProjection(seed, x, z, t, centerY, this.caveType, this.distortion)`
- **ctor** `getHeightAtProjection(seed, x, z, t, centerY, this.caveType, this.distortion)`
- **ctor** `getHeightAtProjection(seed, x, z, t, centerY, caveType, this.distortion)`
- **ctor** `getHighBoundY()`
- **ctor** `getHighBoundY()`
- **ctor** `getHighBoundY()`
- **ctor** `getLength(this.lengthRange, random)`
- **method** `double getLength(@Nullable IDoubleRange lengthRange, Random random)`  
  _static_
- **ctor** `getLowBoundY()`
- **ctor** `getLowBoundY()`
- **ctor** `getLowBoundY()`
- **ctor** `getMiddleRadius(startWidth, endWidth, this.midWidthRange, random)`
- **ctor** `getMiddleRadius(startHeight, endHeight, this.midHeightRange, random)`
- **method** `double getMiddleRadius(double start, double end, @Nullable IDoubleRange range, Random random)`  
  _static_
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getOrigin(position, parentNode, childEntry)`
- **method** `Vector3d getOrigin(@Nonnull Vector3d origin, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry)`  
  _static_
- **ctor** `getProjection(x, z)`
- **ctor** `getProjection(x, z)`
- **ctor** `getProjection(x, z)`
- **ctor** `getProjection(x, z)`
- **method** `DistortedShape getShape()`  
  _public_
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `getStart()`
- **ctor** `getStartHeight(this.inheritParentRadius, parentNode, this.heightRange, random)`
- **method** `double getStartHeight(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getStartWidth(this.inheritParentRadius, parentNode, this.widthRange, random)`
- **method** `double getStartWidth(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getYAt(t)`
- **ctor** `getYAt(t)`
- **ctor** `getYAt(t)`
- **ctor** `getYAt(t)`
- **method** `boolean hasGeometry()`  
  _public_
- **ctor** `hasGeometry()`
- **ctor** `if(shapeHeight > 0.0D)`
- **ctor** `if(y < floor)`
- **ctor** `if(shapeHeight > 0.0D)`
- **ctor** `if(shapeHeight > 0.0D)`
- **ctor** `if(surfaceLimited)`
- **ctor** `if(maximumY >= chunkHeight)`
- **ctor** `if(shapeHeight > 0.0D)`
- **ctor** `if(isCandidateBlock)`
- **ctor** `if(parentNode == null)`
- **ctor** `if(lengthRange == null)`
- **ctor** `if(length == 0.0D)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `isSurfaceLimited()`
- **method** `void populateChunk(int seed, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode node, @Nonnull Random random)`  
  _public_
- **ctor** `return(y <= ceiling)`
- **ctor** `scale(length)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_

### class `DistortedCaveNodeShapeGenerator`

```java
static class DistortedCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `Vector3d direction`
- `ShapeDistortion distortion`  
  _final_
- `double endHeight`
- `double endWidth`
- `IDoubleRange heightRange`  
  _final_
- `boolean inheritParentRadius`  
  _final_
- `GeneralNoise.InterpolationFunction interpolation`  
  _final_
- `double length`
- `IDoubleRange lengthRange`  
  _final_
- `double midHeight`
- `IDoubleRange midHeightRange`  
  _final_
- `double midWidth`
- `IDoubleRange midWidthRange`  
  _final_
- `Vector3d offset`
- `Vector3d origin`
- `return origin`
- `DistortedShape shape`
- `DistortedShape.Factory shapeFactory`  
  _final_
- `double startHeight`
- `double startWidth`
- `IDoubleRange widthRange`  
  _final_

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `add(offset)`
- **ctor** `clampPitch(pitch)`
- **ctor** `create(origin, direction, length, startWidth, startHeight, midWidth, midHeight, endWidth, endHeight, this.interpolation)`
- **method** `new DistortedCaveNodeShape(caveType, shape, this.distortion)`
- **method** `public DistortedCaveNodeShapeGenerator(DistortedShape.Factory shapeFactory, IDoubleRange widthRange, IDoubleRange heightRange, @Nullable IDoubleRange midWidthRange, @Nullable IDoubleRange midHeightRange, @Nullable IDoubleRange lengthRange, boolean inheritParentRadius, ShapeDistortion distortion, @Nullable GeneralNoise.InterpolationFunction interpolation)`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d position, float yaw, float pitch)`  
  _public_
- **ctor** `getDirection(yaw, pitch, length)`
- **method** `Vector3d getDirection(double yaw, double pitch, double length)`  
  _static_
- **ctor** `getEndHeight(parentNode, fallback, random)`
- **ctor** `getEndWidth(parentNode, fallback, random)`
- **ctor** `getLength(this.lengthRange, random)`
- **method** `double getLength(@Nullable IDoubleRange lengthRange, Random random)`  
  _static_
- **ctor** `getMiddleRadius(startWidth, endWidth, this.midWidthRange, random)`
- **ctor** `getMiddleRadius(startHeight, endHeight, this.midHeightRange, random)`
- **method** `double getMiddleRadius(double start, double end, @Nullable IDoubleRange range, Random random)`  
  _static_
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getOrigin(position, parentNode, childEntry)`
- **method** `Vector3d getOrigin(@Nonnull Vector3d origin, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry)`  
  _static_
- **ctor** `getStartHeight(this.inheritParentRadius, parentNode, this.heightRange, random)`
- **method** `double getStartHeight(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getStartWidth(this.inheritParentRadius, parentNode, this.widthRange, random)`
- **method** `double getStartWidth(boolean inheritParentRadius, @Nullable CaveNode parentNode, @Nonnull IDoubleRange fallback, Random random)`  
  _static_
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `if(parentNode == null)`
- **ctor** `if(lengthRange == null)`
- **ctor** `if(length == 0.0D)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `if(inheritParentRadius)`
- **ctor** `scale(length)`

