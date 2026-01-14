# math/shape/Quad2d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Quad2d.java`

## Types

### class `Quad2d`

```java
public class Quad2d
```

#### Fields

- `Vector2d a`  
  _private_
- `Vector2d b`  
  _private_
- `Vector2d c`  
  _private_
- `Vector2d d`  
  _private_
- `double max`
- `return max`
- `double max`
- `return max`
- `double min`
- `return min`
- `double min`
- `return min`
- `double p`
- `double pq`
- `double q`
- `return vec`

#### Methods / Constructors

- **ctor** `assign(-this.a.x * pq + this.b.x * p + this.c.x * q, -this.a.y * pq + this.b.y * p + this.c.y * q)`
- **ctor** `assign(-this.a.x * pq + this.c.x * p + this.d.x * q, -this.a.y * pq + this.c.y * p + this.d.y * q)`
- **method** `Vector2d getA()`  
  _public_
- **method** `Vector2d getB()`  
  _public_
- **method** `Vector2d getC()`  
  _public_
- **method** `Vector2d getCenter()`  
  _public_
- **method** `Vector2d getCenter(@Nonnull Vector2d target)`  
  _public_
- **method** `Vector2d getD()`  
  _public_
- **method** `double getMaxX()`  
  _public_
- **method** `double getMaxY()`  
  _public_
- **method** `double getMinX()`  
  _public_
- **method** `double getMinY()`  
  _public_
- **method** `Vector2d getRandom(@Nonnull Random random)`  
  _public_
- **method** `Vector2d getRandom(@Nonnull Random random, @Nonnull Vector2d vec)`  
  _public_
- **ctor** `if(p + q > 1.0D)`
- **ctor** `nextDouble()`
- **ctor** `nextDouble()`
- **method** `public Quad2d(Vector2d a, Vector2d b, Vector2d c, Vector2d d)`
- **method** `public Quad2d()`
- **method** `public Quad2d(@Nonnull Vector2d[] points)`
- **method** `public Quad2d(@Nonnull Vector2d[] points, int a, int b, int c, int d)`
- **ctor** `this(points, 0, 1, 2, 3)`
- **ctor** `this(points[a], points[b], points[c], points[d])`
- **method** `String toString()`  
  _public_

