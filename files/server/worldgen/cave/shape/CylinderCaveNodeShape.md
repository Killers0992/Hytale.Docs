# server/worldgen/cave/shape/CylinderCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/CylinderCaveNodeShape.java`

## Types

### class `CylinderCaveNodeShape`

```java
public class CylinderCaveNodeShape extends AbstractCaveNodeShape implements IWorldBounds
```

#### Fields

- `CaveType caveType`  
  _final_
- `Vector3d direction`
- `double dx`
- `double dy`
- `double dz`
- `return false`
- `int highBoundX`  
  _final_
- `int highBoundY`  
  _final_
- `int highBoundZ`  
  _final_
- `boolean inheritParentRadius`  
  _final_
- `IDoubleRange length`  
  _final_
- `int lowBoundX`  
  _final_
- `int lowBoundY`  
  _final_
- `int lowBoundZ`  
  _final_
- `double middleRadius`  
  _final_
- `IDoubleRange middleRadius`  
  _final_
- `Vector3d o`  
  _final_
- `Vector3d offset`
- `double r`
- `double radius`
- `IDoubleRange radius`  
  _final_
- `double radius1`  
  _final_
- `double radius2`  
  _final_
- `double radius2`
- `double radius3`
- `double t`
- `double t`
- `return t`
- `return this`
- `Vector3d v`  
  _final_
- `double x`
- `double y`
- `int y`
- `int y`
- `double z`

#### Methods / Constructors

- **ctor** `add(offset)`
- **ctor** `clone()`
- **method** `public CylinderCaveNodeShape(CaveType caveType, @Nonnull Vector3d o, @Nonnull Vector3d v, double radius1, double radius2, double middleRadius)`
- **method** `new CylinderCaveNodeShape(caveType, origin, direction, radius1, radius2, radius3)`
- **method** `public CylinderCaveNodeShapeGenerator(IDoubleRange radius, IDoubleRange middleRadius, IDoubleRange length, boolean inheritParentRadius)`
- **ctor** `for(int y = getLowBoundY()`
- **ctor** `for(int y = getHighBoundY()`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, CaveNode parentNode, @Nonnull CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double t, double tv, double th)`  
  _public_
- **method** `IWorldBounds getBounds()`  
  _public_
- **method** `double getCeilingPosition(int seed, double x, double z)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
- **ctor** `getEndRadius(parentNode, this.radius, random)`
- **method** `double getFloorPosition(int seed, double x, double z)`  
  _public_
- **method** `int getHighBoundX()`  
  _public_
- **method** `int getHighBoundY()`  
  _public_
- **method** `< getHighBoundY()`
- **method** `int getHighBoundZ()`  
  _public_
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **method** `> getLowBoundY()`
- **method** `int getLowBoundZ()`  
  _public_
- **ctor** `getOffset(parentNode, childEntry)`
- **ctor** `getPipeAnchor(vector, this.o, this.v, radius, radius, radius, t, tv, th)`
- **method** `double getRadius1()`  
  _public_
- **method** `double getRadius2()`  
  _public_
- **ctor** `getRadiusAt(t)`
- **method** `double getRadiusAt(double t)`  
  _private_
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `if(t < 0.0D || t > 1.0D)`
- **ctor** `if(t < 0.5D)`
- **ctor** `if(this.inheritParentRadius)`
- **ctor** `if(this.middleRadius != null)`
- **ctor** `projectPointOnNode(x, y, z)`
- **method** `double projectPointOnNode(double px, double py, double pz)`  
  _private_
- **ctor** `return(dx * dx + dy * dy + dz * dz < r * r)`
- **ctor** `return(y - 1)`
- **ctor** `return(y + 1)`
- **ctor** `scale(l)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(x, y, z)`

### class `CylinderCaveNodeShapeGenerator`

```java
static class CylinderCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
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

