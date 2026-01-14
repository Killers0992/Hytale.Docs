# server/worldgen/cave/shape/EmptyLineCaveNodeShape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/cave/shape/EmptyLineCaveNodeShape.java`

## Types

### class `EmptyLineCaveNodeShape`

```java
public class EmptyLineCaveNodeShape extends AbstractCaveNodeShape /* */ implements IWorldBounds /* */ implements IWorldBounds /* */
```

#### Fields

- `Vector3d direction`
- `return false`
- `return false`
- `double l`
- `IDoubleRange length`  
  _final_
- `Vector3d o`  
  _final_
- `return this`
- `Vector3d v`  
  _final_
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `clone()`
- **method** `public EmptyLineCaveNodeShape(Vector3d o, Vector3d v)`
- **method** `new EmptyLineCaveNodeShape(origin, direction)`
- **method** `public EmptyLineCaveNodeShapeGenerator(IDoubleRange length)`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, CaveNode parentNode, CaveNodeType.CaveNodeChildEntry childEntry, Vector3d origin, float yaw, float pitch)`  
  _public_
- **method** `Vector3d getAnchor(@Nonnull Vector3d vector, double t, double tv, double th)`  
  _public_
- **method** `IWorldBounds getBounds()`  
  _public_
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
- **method** `int getHighBoundZ()`  
  _public_
- **ctor** `getLineAnchor(vector, this.o, this.v, t)`
- **method** `int getLowBoundX()`  
  _public_
- **method** `int getLowBoundY()`  
  _public_
- **method** `int getLowBoundZ()`  
  _public_
- **method** `Vector3d getStart()`  
  _public_
- **method** `boolean hasGeometry()`  
  _public_
- **ctor** `scale(l)`
- **method** `boolean shouldReplace(int seed, double x, double z, int y)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new Vector3d(x, y, z)`

### class `EmptyLineCaveNodeShapeGenerator`

```java
static class EmptyLineCaveNodeShapeGenerator implements CaveNodeShapeEnum.CaveNodeShapeGenerator /* */
```

#### Fields

- `Vector3d direction`
- `double l`
- `IDoubleRange length`  
  _final_

#### Methods / Constructors

- **method** `new EmptyLineCaveNodeShape(origin, direction)`
- **method** `public EmptyLineCaveNodeShapeGenerator(IDoubleRange length)`
- **method** `CaveNodeShape generateCaveNodeShape(@Nonnull Random random, CaveType caveType, CaveNode parentNode, CaveNodeType.CaveNodeChildEntry childEntry, Vector3d origin, float yaw, float pitch)`  
  _public_
- **ctor** `scale(l)`

