# server/worldgen/cave/shape/TetrahedronCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/TetrahedronCaveNodeShape.java`

## Types

### class `TetrahedronCaveNodeShape`

```java
public class TetrahedronCaveNodeShape extends AbstractCaveNodeShape implements IWorldBounds
```

#### Fields

- `Vector3d a`  
  _final_
- `Vector3d b`  
  _final_
- `Vector3d ba`
- `Vector3d bc`
- `Vector3d c`  
  _final_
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
- `Vector3d n1`  
  _final_
- `Vector3d n2`  
  _final_
- `Vector3d n3`  
  _final_
- `Vector3d n4`  
  _final_
- `Vector3d o`  
  _final_
- `double ox`
- `double oy`
- `double oz`
- `return this`
- `return true`
- `double x`
- `int y`
- `return y`
- `return y`
- `int y`
- `return y`
- `return y`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `add(this.c)`
- **ctor** `clone()`
- **ctor** `cross(this.b)`
- **ctor** `cross(this.a)`
- **ctor** `cross(this.c)`
- **ctor** `cross(ba)`
- **method** `boolean determine(@Nonnull Vector3d o, @Nonnull Vector3d n, double px, double py, double pz)`  
  _static_
- **method** `return determine(o.x, o.y, o.z, n, px, py, pz)`
- **method** `boolean determine(double ox, double oy, double oz, @Nonnull Vector3d n, double px, double py, double pz)`  
  _static_
- **ctor** `for(y = getLowBoundY()`
- **ctor** `for(y = getHighBoundY()`
- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, CaveNode parentNode, CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double tx, double ty, double tz)`  
  _public_
- **method** `IWorldBounds getBounds()`  
  _public_
- **ctor** `getBoxAnchor(vector, this, tx, ty, tz)`
- **method** `double getCeilingPosition(int seed, double x, double z)`  
  _public_
- **method** `Vector3d getEnd()`  
  _public_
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
- **method** `< getLowBoundY()`
- **method** `int getLowBoundZ()`  
  _public_
- **method** `Vector3d getStart()`  
  _public_
- **ctor** `return(x + y + z >= 0.0D)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_
- **ctor** `subtract(this.b)`
- **ctor** `subtract(this.b)`
- **method** `public TetrahedronCaveNodeShape(@Nonnull Vector3d o)`
- **method** `new TetrahedronCaveNodeShape(origin)`
- **method** `new Vector3d(10.0D, 0.0D, 0.0D)`
- **method** `new Vector3d(0.0D, 10.0D, 0.0D)`
- **method** `new Vector3d(0.0D, 0.0D, 10.0D)`

### class `TetrahedronCaveNodeShapeGenerator`

```java
static class TetrahedronCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Methods / Constructors

- **method** `CaveNodeShape generateCaveNodeShape(Random random, CaveType caveType, CaveNode parentNode, CaveNodeType.CaveNodeChildEntry childEntry, @Nonnull Vector3d origin, float yaw, float pitch)`  
  _public_
- **method** `new TetrahedronCaveNodeShape(origin)`

