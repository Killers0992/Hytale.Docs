# math/shape/Ellipsoid.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Ellipsoid.java`

## Types

### class `Ellipsoid`

```java
public class Ellipsoid implements Shape /* */
```

#### Fields

- `Box boundingBox`
- `return boundingBox`
- `double radiusX`  
  _public_
- `double radiusY`  
  _public_
- `double radiusZ`  
  _public_
- `return this`
- `double xRatio`
- `double yRatio`
- `double zRatio`

#### Methods / Constructors

- **method** `Ellipsoid assign(double radius)`  
  _public_
- **ctor** `assign(x - this.radiusX, y - this.radiusY, z - this.radiusZ)`
- **ctor** `assign(x + this.radiusX, y + this.radiusY, z + this.radiusZ)`
- **method** `new Box()`
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **method** `public Ellipsoid()`
- **method** `public Ellipsoid(double radius)`
- **method** `public Ellipsoid(double radiusX, double radiusY, double radiusZ)`
- **method** `void expand(double radius)`  
  _public_
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, @Nonnull TriIntPredicate consumer)`  
  _public_
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `Box getBox(double x, double y, double z)`  
  _public_
- **ctor** `return(xRatio * xRatio + yRatio * yRatio + zRatio * zRatio <= 1.0D)`
- **ctor** `this(radius, radius, radius)`
- **method** `String toString()`  
  _public_

