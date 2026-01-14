# math/shape/Cylinder.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Cylinder.java`

## Types

### class `Cylinder`

```java
public class Cylinder implements Shape /* */
```

#### Fields

- `double biggestRadius`
- `Box boundingBox`
- `return boundingBox`
- `return false`
- `double height`  
  _public_
- `double radiusX`  
  _public_
- `double radiusZ`  
  _public_
- `double result`
- `return this`

#### Methods / Constructors

- **method** `Cylinder assign(double radius)`  
  _public_
- **ctor** `assign(x - biggestRadius, y, z - biggestRadius)`
- **ctor** `assign(x + biggestRadius, y + this.height, z + biggestRadius)`
- **method** `new Box()`
- **method** `Cylinder clone()`  
  _protected_
- **method** `boolean containsPosition(double x, double y, double z)`  
  _public_
- **method** `public Cylinder()`
- **method** `public Cylinder(double height, double radiusX, double radiusZ)`
- **method** `new Cylinder(this.height, this.radiusX, this.radiusZ)`
- **method** `void expand(double radius)`  
  _public_
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, @Nonnull TriIntPredicate consumer)`  
  _public_
- **method** `boolean forEachBlock(double x, double y, double z, double epsilon, T t, @Nonnull TriIntObjPredicate<T> consumer)`
- **method** `Box getBox(double x, double y, double z)`  
  _public_
- **method** `double getHeight()`  
  _public_
- **method** `double getRadiusX()`  
  _public_
- **method** `double getRadiusZ()`  
  _public_
- **ctor** `max(this.radiusX, this.radiusZ)`
- **ctor** `return(result <= 1.0D)`
- **method** `String toString()`  
  _public_

