# math/iterator/CircleIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/iterator/CircleIterator.java`

## Types

### class `CircleIterator`

```java
public class CircleIterator implements Iterator<Vector3d> /* */
```

#### Fields

- `float angle`
- `float angleOffset`  
  _final_
- `Vector3d origin`  
  _final_
- `int pointIndex`  
  _private_
- `int pointTotal`  
  _final_
- `double radius`  
  _final_

#### Methods / Constructors

- **method** `public CircleIterator(Vector3d origin, double radius, int pointTotal)`
- **method** `public CircleIterator(Vector3d origin, double radius, int pointTotal, float angleOffset)`
- **method** `boolean hasNext()`  
  _public_
- **method** `Vector3d next()`  
  _public_
- **ctor** `return(this.pointIndex < this.pointTotal)`
- **ctor** `this(origin, radius, pointTotal, 0.0F)`

