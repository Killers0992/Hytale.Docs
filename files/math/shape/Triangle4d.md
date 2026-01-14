# math/shape/Triangle4d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Triangle4d.java`

## Types

### class `Triangle4d`

```java
public class Triangle4d
```

#### Fields

- `Vector4d a`  
  _private_
- `Vector4d b`  
  _private_
- `Vector4d c`  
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
- `return this`
- `return this`
- `return vec`

#### Methods / Constructors

- **method** `Triangle4d assign(@Nonnull Vector4d v1, @Nonnull Vector4d v2, @Nonnull Vector4d v3)`  
  _public_
- **ctor** `assign(v1)`
- **ctor** `assign(v2)`
- **ctor** `assign(v3)`
- **ctor** `assign(this.a.x * pq + this.b.x * p + this.c.x * q, this.a.y * pq + this.b.y * p + this.c.y * q, this.a.z * pq + this.b.z * p + this.c.z * q, this.a.w * pq + this.b.w * p + this.c.w * q)`
- **ctor** `assign(this.a.x, this.a.y)`
- **ctor** `assign(this.b.x, this.b.y)`
- **ctor** `assign(this.c.x, this.c.y)`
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
- **method** `double getMax(int component)`  
  _public_
- **method** `double getMin(int component)`  
  _public_
- **method** `Vector4d getRandom(@Nonnull Random random)`  
  _public_
- **method** `Vector4d getRandom(@Nonnull Random random, @Nonnull Vector4d vec)`  
  _public_
- **method** `Triangle4d multiply(@Nonnull Matrix4d matrix)`  
  _public_
- **method** `return multiply(matrix, this)`
- **method** `Triangle4d multiply(@Nonnull Matrix4d matrix, @Nonnull Triangle4d target)`  
  _public_
- **ctor** `multiply(this.a, target.a)`
- **ctor** `multiply(this.b, target.b)`
- **ctor** `multiply(this.c, target.c)`
- **ctor** `nextDouble()`
- **method** `Triangle4d perspectiveTransform()`  
  _public_
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **ctor** `perspectiveTransform()`
- **ctor** `this(points, 0, 1, 2)`
- **ctor** `this(points[a], points[b], points[c])`
- **method** `Triangle2d to2d(@Nonnull Triangle2d target)`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `public Triangle4d(Vector4d a, Vector4d b, Vector4d c)`
- **method** `public Triangle4d()`
- **method** `public Triangle4d(@Nonnull Vector4d[] points)`
- **method** `public Triangle4d(@Nonnull Vector4d[] points, int a, int b, int c)`

