# server/worldgen/cave/shape/PrefabCaveNodeShape$PrefabCaveNodeShapeGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/PrefabCaveNodeShape$PrefabCaveNodeShapeGenerator.java`

## Types

### class `PrefabCaveNodeShapeGenerator`

```java
public class PrefabCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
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

