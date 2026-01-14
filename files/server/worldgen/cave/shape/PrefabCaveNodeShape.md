# server/worldgen/cave/shape/PrefabCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/PrefabCaveNodeShape.java`

## Types

### class `PrefabCaveNodeShape`

```java
public class PrefabCaveNodeShape implements CaveNodeShape, IWorldBounds /* */
```

#### Fields

- `Vector3d anchor`
- `IChunkBounds bounds`
- `PrefabPasteUtil.PrefabPasteBuffer buffer`
- `CaveNodeShape caveNodeShape`
- `CaveType caveType`  
  _final_
- `BlockMaskCondition configuration`  
  _final_
- `BlockMaskCondition configuration`  
  _final_
- `int cx`
- `int cz`
- `Vector3d e`  
  _final_
- `long externalSeed`
- `return false`
- `int highBoundX`  
  _final_
- `int highBoundY`  
  _final_
- `int highBoundZ`  
  _final_
- `int lowBoundX`  
  _final_
- `int lowBoundY`  
  _final_
- `int lowBoundZ`  
  _final_
- `Vector3d o`  
  _final_
- `Vector3d offset`
- `PrefabRotation parentRotation`
- `PrefabCaveNodeShape parentShape`
- `IPrefabBuffer prefab`
- `WorldGenPrefabSupplier prefab`
- `PrefabRotation prefabRotation`
- `List<WorldGenPrefabSupplier> prefabs`  
  _final_
- `WorldGenPrefabSupplier prefabSupplier`  
  _final_
- `PrefabRotation rotation`  
  _final_
- `PrefabRotation rotation`
- `return this`
- `double x`
- `int x`
- `double y`
- `int y`
- `double z`
- `int z`

#### Methods / Constructors

- **ctor** `add(this.e)`
- **ctor** `add(parentRotation)`
- **ctor** `add(offset)`
- **ctor** `assign(x, y, z)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `floor(this.o.x)`
- **ctor** `floor(this.o.y)`
- **ctor** `floor(this.o.z)`
- **ctor** `generate(buffer, this.rotation, this.prefabSupplier, x, y, z, cx, cz)`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **ctor** `get()`
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double tx, double ty, double tz)`  
  _public_
- **ctor** `getBounds(prefab)`
- **method** `IWorldBounds getBounds()`  
  _public_
- **ctor** `getBoxAnchor(vector, this, tx, ty, tz)`
- **method** `CaveType getCaveType()`  
  _public_
- **method** `double getCeilingPosition(int seed, double x, double z)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **ctor** `getEnvironment()`
- **method** `double getFloorPosition(int seed, double x, double z)`  
  _public_
- **method** `int getHighBoundX()`  
  _public_
- **method** `int getHighBoundY()`  
  _public_
- **method** `int getHighBoundZ()`  
  _public_
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **method** `int getLowBoundZ()`  
  _public_
- **method** `Vector3d getO()`  
  _public_
- **method** `PrefabRotation getPrefabRotation()`  
  _public_
- **ctor** `getPrefabRotation()`
- **ctor** `getRotation(random)`
- **ctor** `getShape()`
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `if(parentNode == null)`
- **ctor** `if(caveNodeShape instanceof PrefabCaveNodeShape)`
- **method** `void populateChunk(int seed, @Nonnull ChunkGeneratorExecution execution, @Nonnull Cave cave, @Nonnull CaveNode node, Random random)`  
  _public_
- **method** `public PrefabCaveNodeShape(CaveType caveType, @Nonnull Vector3d o, Vector3d e, @Nonnull WorldGenPrefabSupplier prefabSupplier, @Nonnull PrefabRotation rotation, BlockMaskCondition configuration)`
- **method** `new PrefabCaveNodeShape(caveType, origin, Vector3d.ZERO, prefab, prefabRotation, this.configuration)`
- **method** `new PrefabCaveNodeShape(caveType, origin, Vector3d.ZERO, prefab, rotation, this.configuration)`
- **method** `public PrefabCaveNodeShapeGenerator(List<WorldGenPrefabSupplier> prefabs, BlockMaskCondition configuration)`
- **ctor** `rotate(offset)`
- **ctor** `setSeed(seed, externalSeed)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_
- **method** `String toString()`  
  _public_

### class `PrefabCaveNodeShapeGenerator`

```java
static class PrefabCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `CaveNodeShape caveNodeShape`
- `BlockMaskCondition configuration`  
  _final_
- `Vector3d offset`
- `PrefabRotation parentRotation`
- `PrefabCaveNodeShape parentShape`
- `WorldGenPrefabSupplier prefab`
- `PrefabRotation prefabRotation`
- `List<WorldGenPrefabSupplier> prefabs`  
  _final_
- `PrefabRotation rotation`

#### Methods / Constructors

- **ctor** `add(parentRotation)`
- **ctor** `add(offset)`
- **ctor** `clone()`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, @Nullable CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **ctor** `getPrefabRotation()`
- **ctor** `getRotation(random)`
- **ctor** `getShape()`
- **ctor** `if(parentNode == null)`
- **ctor** `if(caveNodeShape instanceof PrefabCaveNodeShape)`
- **method** `new PrefabCaveNodeShape(caveType, origin, Vector3d.ZERO, prefab, prefabRotation, this.configuration)`
- **method** `new PrefabCaveNodeShape(caveType, origin, Vector3d.ZERO, prefab, rotation, this.configuration)`
- **method** `public PrefabCaveNodeShapeGenerator(List<WorldGenPrefabSupplier> prefabs, BlockMaskCondition configuration)`
- **ctor** `rotate(offset)`

