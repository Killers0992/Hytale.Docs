# server/worldgen/cave/shape/CylinderCaveNodeShape$CylinderCaveNodeShapeGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/CylinderCaveNodeShape$CylinderCaveNodeShapeGenerator.java`

## Types

### class `CylinderCaveNodeShapeGenerator`

```java
public class CylinderCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `Vector3d direction`
- `boolean inheritParentRadius`  
  _final_
- `IDoubleRange length`  
  _final_
- `IDoubleRange middleRadius`  
  _final_
- `Vector3d offset`
- `IDoubleRange radius`  
  _final_
- `double radius2`
- `double radius3`

#### Methods / Constructors

- **ctor** `add(offset)`
- **method** `new CylinderCaveNodeShape(caveType, origin, direction, radius1, radius2, radius3)`
- **method** `public CylinderCaveNodeShapeGenerator(IDoubleRange radius, IDoubleRange middleRadius, IDoubleRange length, boolean inheritParentRadius)`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **ctor** `getEndRadius(parentNode, this.radius, random)`
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `if(this.inheritParentRadius)`
- **ctor** `if(this.middleRadius != null)`
- **ctor** `scale(l)`

