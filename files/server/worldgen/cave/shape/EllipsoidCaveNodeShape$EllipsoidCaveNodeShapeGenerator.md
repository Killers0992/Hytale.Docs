# server/worldgen/cave/shape/EllipsoidCaveNodeShape$EllipsoidCaveNodeShapeGenerator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/EllipsoidCaveNodeShape$EllipsoidCaveNodeShapeGenerator.java`

## Types

### class `EllipsoidCaveNodeShapeGenerator`

```java
public class EllipsoidCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `Vector3d offset`
- `IDoubleRange radiusX`  
  _final_
- `IDoubleRange radiusY`  
  _final_
- `IDoubleRange radiusZ`  
  _final_
- `double rx`
- `double ry`
- `double rz`

#### Methods / Constructors

- **ctor** `add(offset)`
- **method** `new EllipsoidCaveNodeShape(caveType, origin, rx, ry, rz)`
- **method** `public EllipsoidCaveNodeShapeGenerator(IDoubleRange radiusX, IDoubleRange radiusY, IDoubleRange radiusZ)`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`

