# server/worldgen/cave/shape/EllipsoidCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/EllipsoidCaveNodeShape.java`

## Types

### class `EllipsoidCaveNodeShape`

```java
public class EllipsoidCaveNodeShape extends AbstractCaveNodeShape /* */ implements IWorldBounds /* */ implements IWorldBounds /* */
```

#### Fields

- `CaveType caveType`  
  _final_
- `double fx`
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
- `IDoubleRange radiusX`  
  _final_
- `IDoubleRange radiusY`  
  _final_
- `IDoubleRange radiusZ`  
  _final_
- `double rx`  
  _final_
- `double rx`
- `double ry`  
  _final_
- `double ry`
- `double rz`  
  _final_
- `double rz`
- `double t`
- `return this`
- `int y`
- `int y`

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `clone()`
- **method** `public EllipsoidCaveNodeShape(CaveType caveType, @Nonnull Vector3d o, double rx, double ry, double rz)`
- **method** `new EllipsoidCaveNodeShape(caveType, origin, rx, ry, rz)`
- **method** `public EllipsoidCaveNodeShapeGenerator(IDoubleRange radiusX, IDoubleRange radiusY, IDoubleRange radiusZ)`
- **ctor** `for(int y = getLowBoundY()`
- **ctor** `for(int y = getHighBoundY()`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double tx, double ty, double tz)`  
  _public_
- **method** `IWorldBounds getBounds()`  
  _public_
- **method** `double getCeilingPosition(int seed, double x, double z)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **method** `double getFloorPosition(int seed, double x, double z)`  
  _public_
- **ctor** `getHeightRadiusFactor(seed, x, z, y)`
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
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getSphereAnchor(vector, this.o, this.rx, this.ry, this.rz, tx, ty, tz)`
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `getValue(random)`
- **ctor** `return(fx * fx + fy * fy + fz * fz <= t * t)`
- **ctor** `return(y - 1)`
- **ctor** `return(y + 1)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(this.o.x, this.lowBoundY, this.o.z)`

### class `EllipsoidCaveNodeShapeGenerator`

```java
static class EllipsoidCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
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

