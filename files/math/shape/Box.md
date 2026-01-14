# math/shape/Box.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Box.java`

## Types

### class `Box`

```java
public class Box implements Shape /* */
```

#### Fields

- `int _x`
- `int _x`
- `int _y`
- `int _y`
- `int _z`
- `int _z`
- `Box box`
- `return box`
- `Codec<Box> CODEC`  
  _final_
- `double d`
- `double d1`
- `double d1`
- `double d2`
- `double d2`
- `Vector3d direction`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `double h`
- `Vector3d max`  
  _final_
- `double maximumExtent`
- `return maximumExtent`
- `int maxX`
- `int maxX`
- `int maxX`
- `int maxY`
- `int maxY`
- `int maxY`
- `int maxZ`
- `int maxZ`
- `int maxZ`
- `Vector3d min`  
  _final_
- `int minX`
- `int minX`
- `int minX`
- `int minY`
- `int minY`
- `int minY`
- `int minZ`
- `int minZ`
- `int minZ`
- `double t`
- `double t`
- `double t`
- `double t1`
- `double t2`
- `double temp`
- `double temp`
- `double temp`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `double tmax`
- `double tmin`
- `return true`
- `return true`
- `Box UNIT`  
  _final_
- `double w`

#### Methods / Constructors

- **ctor** `add(x, y, z)`
- **ctor** `add(x, y, z)`
- **ctor** `add(pos)`
- **ctor** `add(pos)`
- **ctor** `add(extentX, extentY, extentZ)`
- **ctor** `assign(box.min)`
- **ctor** `assign(box.max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(xMin, yMin, zMin)`
- **ctor** `assign(xMax, yMax, zMax)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **method** `Box assign(@Nonnull Box other)`  
  _public_
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **method** `Box assign(double minX, double minY, double minZ, double maxX, double maxY, double maxZ)`  
  _public_
- **ctor** `assign(minX, minY, minZ)`
- **ctor** `assign(maxX, maxY, maxZ)`
- **ctor** `assign(this)`
- **method** `new Box(-width / 2.0D, 0.0D, -depth / 2.0D, width / 2.0D, height, depth / 2.0D)`
- **method** `new Box(Vector3d.ZERO, Vector3d.ALL_ONES)`
- **method** `public Box()`
- **method** `public Box(@Nonnull Box box)`
- **method** `public Box(@Nonnull Vector3d min, @Nonnull Vector3d max)`
- **method** `public Box(double xMin, double yMin, double zMin, double xMax, double yMax, double zMax)`
- **method** `new Box(min.x, min.y, min.z, min.x + side, min.y + side, min.z + side)`
- **method** `new Box(center.x - inradius, center.y - inradius, center.z - inradius, center.x + inradius, center.y + inradius, center.z + inradius)`
- **method** `new Box()`
- **ctor** `build()`
- **method** `Box centeredCube(@Nonnull Vector3d center, double inradius)`  
  _static_
- **method** `Box clone()`  
  _public_
- **method** `boolean containsBlock(int x, int y, int z)`  
  _public_
- **method** `boolean containsBlock(@Nonnull Vector3i origin, int x, int y, int z)`  
  _public_
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **method** `Box cube(@Nonnull Vector3d min, double side)`  
  _static_
- **method** `double depth()`  
  _public_
- **ctor** `depth()`
- **ctor** `depth()`
- **method** `double dimension(@Nonnull Axis axis)`  
  _public_
- **method** `void expand(double radius)`  
  _public_
- **method** `Box extend(double extentX, double extentY, double extentZ)`  
  _public_
- **ctor** `extend(radius, radius, radius)`
- **ctor** `for(int _x = minX; _x <= maxX; _x++)`
- **ctor** `for(int _y = minY; _y <= maxY; _y++)`
- **ctor** `for(int _z = minZ; _z <= maxZ; _z++)`
- **ctor** `for(int _x = minX; _x <= maxX; _x++)`
- **ctor** `for(int _y = minY; _y <= maxY; _y++)`
- **ctor** `for(int _z = minZ; _z <= maxZ; _z++)`
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, @Nonnull TriIntPredicate consumer)`  
  _public_
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `Box getBox(double x, double y, double z)`  
  _public_
- **method** `Vector3d getMax()`  
  _public_
- **method** `double getMaximumExtent()`  
  _public_
- **method** `double getMaximumThickness()`  
  _public_
- **method** `Vector3d getMin()`  
  _public_
- **method** `double getThickness()`  
  _public_
- **method** `double getVolume()`  
  _public_
- **method** `boolean hasVolume()`  
  _public_
- **method** `double height()`  
  _public_
- **ctor** `height()`
- **method** `Box horizontallyCentered(double width, double height, double depth)`  
  _static_
- **ctor** `if(this.min.x > this.max.x)`
- **ctor** `if(this.min.y > this.max.y)`
- **ctor** `if(this.min.z > this.max.z)`
- **ctor** `if(v.x < 0.0D)`
- **method** `else if(v.x > 0.0D)`
- **ctor** `if(v.y < 0.0D)`
- **method** `else if(v.y > 0.0D)`
- **ctor** `if(v.z < 0.0D)`
- **method** `else if(v.z > 0.0D)`
- **ctor** `if(start.x < this.min.x || start.x > this.max.x)`
- **ctor** `if(d1 > d2)`
- **ctor** `if(start.y < this.min.y || start.y > this.max.y)`
- **ctor** `if(d1 > d2)`
- **ctor** `if(t1 > t2)`
- **method** `boolean intersectsLine(@Nonnull Vector3d start, @Nonnull Vector3d end)`  
  _public_
- **method** `boolean isIntersecting(@Nonnull Box other)`  
  _public_
- **method** `boolean isUnitBox()`  
  _public_
- **method** `new MatchException(null, null)`
- **ctor** `max(tmin, d1)`
- **ctor** `max(tmin, d1)`
- **ctor** `max(tmin, t1)`
- **method** `double middleX()`  
  _public_
- **method** `double middleY()`  
  _public_
- **method** `double middleZ()`  
  _public_
- **ctor** `min(tmax, d2)`
- **ctor** `min(tmax, d2)`
- **ctor** `min(tmax, t2)`
- **method** `Box minkowskiSum(@Nonnull Box bb)`  
  _public_
- **method** `Box normalize()`  
  _public_
- **method** `Box offset(double x, double y, double z)`  
  _public_
- **method** `Box offset(@Nonnull Vector3d pos)`  
  _public_
- **ctor** `return(this.min.x <= this.max.x && this.min.y <= this.max.y && this.min.z <= this.max.z)`
- **ctor** `return(this.min.x <= other.max.x && other.min.x <= this.max.x && this.min.y <= other.max.y && other.min.y <= this.max.y && this.min.z <= other.max.z && other.min.z <= this.max.z)`
- **ctor** `return(x >= minX && x < maxX && y >= minY && y < maxY && z >= minZ && z < maxZ)`
- **ctor** `return(start.z >= this.min.z && start.z <= this.max.z)`
- **ctor** `return(tmin <= tmax)`
- **method** `Box rotateX(float angleInRadians)`  
  _public_
- **ctor** `rotateX(angleInRadians)`
- **ctor** `rotateX(angleInRadians)`
- **method** `Box rotateY(float angleInRadians)`  
  _public_
- **ctor** `rotateY(angleInRadians)`
- **ctor** `rotateY(angleInRadians)`
- **method** `Box rotateZ(float angleInRadians)`  
  _public_
- **ctor** `rotateZ(angleInRadians)`
- **ctor** `rotateZ(angleInRadians)`
- **method** `Box scale(float scale)`  
  _public_
- **ctor** `scale(scale)`
- **ctor** `scale(scale)`
- **method** `Box setEmpty()`  
  _public_
- **method** `Box setMinMax(@Nonnull Vector3d min, @Nonnull Vector3d max)`  
  _public_
- **method** `Box setMinMax(@Nonnull double[] min, @Nonnull double[] max)`  
  _public_
- **method** `Box setMinMax(@Nonnull float[] min, @Nonnull float[] max)`  
  _public_
- **ctor** `setMinMax(Double.MAX_VALUE, -1.7976931348623157E308D)`
- **method** `Box setMinMax(double min, double max)`  
  _public_
- **ctor** `subtract(bb.max)`
- **ctor** `subtract(bb.min)`
- **ctor** `subtract(extentX, extentY, extentZ)`
- **ctor** `subtract(start)`
- **method** `Box sweep(@Nonnull Vector3d v)`  
  _public_
- **ctor** `switch(axis)`
- **ctor** `this()`
- **ctor** `this()`
- **ctor** `this()`
- **method** `String toString()`  
  _public_
- **method** `Box union(@Nonnull Box bb)`  
  _public_
- **method** `new Vector3d()`
- **method** `new Vector3d()`
- **method** `double width()`  
  _public_
- **ctor** `width()`

