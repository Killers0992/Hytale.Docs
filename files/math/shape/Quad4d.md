# math/shape/Quad4d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Quad4d.java`

## Types

### class `Quad4d`

```java
public class Quad4d
```

#### Fields

- `Vector4d a`  
  _private_
- `Vector4d b`  
  _private_
- `Vector4d c`  
  _private_
- `Vector4d d`  
  _private_
- `double max`
- `return max`
- `double min`
- `return min`
- `double p`
- `double pq`
- `double q`
- `return target`
- `return target`
- `return target`

#### Methods / Constructors

- **ctor** `assign(this.a.x, this.a.y)`
- **ctor** `assign(this.b.x, this.b.y)`
- **ctor** `assign(this.c.x, this.c.y)`
- **ctor** `assign(this.d.x, this.d.y)`
- **ctor** `assign(this.a.x * pq + this.b.x * p + this.c.x * q, this.a.y * pq + this.b.y * p + this.c.y * q, this.a.z * pq + this.b.z * p + this.c.z * q, this.a.w * pq + this.b.w * p + this.c.w * q)`
- **ctor** `assign(this.a.x * pq + this.c.x * p + this.d.x * q, this.a.y * pq + this.c.y * p + this.d.y * q, this.a.z * pq + this.c.z * p + this.d.z * q, this.a.w * pq + this.c.w * p + this.d.w * q)`
- **method** `Vector4d get(int idx)`  
  _public_
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **ctor** `get(component)`
- **method** `Vector4d getA()`  
  _public_
- **method** `Vector4d getB()`  
  _public_
- **method** `Vector4d getC()`  
  _public_
- **method** `Vector4d getCenter()`  
  _public_
- **method** `Vector4d getCenter(@Nonnull Vector4d target)`  
  _public_
- **method** `Vector4d getD()`  
  _public_
- **method** `double getMax(int component)`  
  _public_
- **method** `double getMin(int component)`  
  _public_
- **method** `Vector4d getRandom(@Nonnull Random random)`  
  _public_
- **method** `Vector4d getRandom(@Nonnull Random random, @Nonnull Vector4d target)`  
  _public_
- **method** `new IllegalArgumentException("Index must be in range of 0 to 3. Given: " + idx)`
- **method** `boolean isFullyInsideFrustum()`  
  _public_
- **method** `Quad4d multiply(@Nonnull Matrix4d matrix)`  
  _public_
- **method** `return multiply(matrix, this)`
- **method** `Quad4d multiply(@Nonnull Matrix4d matrix, @Nonnull Quad4d target)`  
  _public_
- **ctor** `multiply(this.a, target.a)`
- **ctor** `multiply(this.b, target.b)`
- **ctor** `multiply(this.c, target.c)`
- **ctor** `multiply(this.d, target.d)`
- **ctor** `nextDouble()`
- **method** `void perspectiveTransform()`  
  _public_
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **method** `public Quad4d(Vector4d a, Vector4d b, Vector4d c, Vector4d d)`
- **method** `public Quad4d()`
- **method** `public Quad4d(@Nonnull Vector4d[] points)`
- **method** `public Quad4d(@Nonnull Vector4d[] points, int a, int b, int c, int d)`
- **ctor** `switch(idx)`
- **ctor** `this(points, 0, 1, 2, 3)`
- **ctor** `this(points[a], points[b], points[c], points[d])`
- **method** `Quad2d to2d(@Nonnull Quad2d target)`  
  _public_
- **method** `String toString()`  
  _public_

