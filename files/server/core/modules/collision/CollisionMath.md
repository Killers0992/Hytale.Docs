# server/core/modules/collision/CollisionMath.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/collision/CollisionMath.java`

## Types

### class `CollisionMath`

```java
public class CollisionMath
```

#### Fields

- `int DISJOINT`  
  _final_
- `double dist`
- `Vector3d max`
- `Vector3d min`
- `ThreadLocal<Vector2d> MIN_MAX`  
  _final_
- `Vector2d minMax`
- `double offset`
- `int OVERLAP_ALL`  
  _final_
- `int OVERLAP_ANY`  
  _final_
- `int OVERLAP_X`  
  _final_
- `int OVERLAP_Y`  
  _final_
- `int OVERLAP_Z`  
  _final_
- `double t1`
- `double t2`
- `int TOUCH_ANY`  
  _final_
- `int TOUCH_X`  
  _final_
- `int TOUCH_Y`  
  _final_
- `int TOUCH_Z`  
  _final_
- `int x`
- `int x`
- `int y`
- `int y`
- `int z`
- `int z`

#### Methods / Constructors

- **method** `public CollisionMath()`
- **ctor** `get()`
- **ctor** `getMax()`
- **ctor** `getMin()`
- **ctor** `if(t2 >= t1)`
- **ctor** `if(t1 > minMax.x)`
- **ctor** `if(t2 < minMax.y)`
- **ctor** `if(t2 > minMax.x)`
- **ctor** `if(t1 < minMax.y)`
- **method** `new IllegalStateException("CollisionMath can't be instantiated")`
- **method** `boolean intersect1D(double p, double s, double min, double max, @Nonnull Vector2d minMax)`  
  _static_
- **ctor** `intersect1D(px, bbP.min.x, bbP.max.x, qx, bbQ.min.x, bbQ.max.x)`
- **ctor** `intersect1D(py, bbP.min.y, bbP.max.y, qy, bbQ.min.y, bbQ.max.y)`
- **ctor** `intersect1D(pz, bbP.min.z, bbP.max.z, qz, bbQ.min.z, bbQ.max.z)`
- **method** `int intersect1D(double p, double pMin, double pMax, double q, double qMin, double qMax)`  
  _static_
- **method** `return intersect1D(p, pMin, pMax, q, qMin, qMax, 1.0E-5D)`
- **ctor** `intersect1D(px, bbP.min.x, bbP.max.x, qx, bbQ.min.x, bbQ.max.x, thickness)`
- **ctor** `intersect1D(py, bbP.min.y, bbP.max.y, qy, bbQ.min.y, bbQ.max.y, thickness)`
- **ctor** `intersect1D(pz, bbP.min.z, bbP.max.z, qz, bbQ.min.z, bbQ.max.z, thickness)`
- **method** `int intersect1D(double p, double pMin, double pMax, double q, double qMin, double qMax, double thickness)`  
  _static_
- **method** `int intersectAABBs(@Nonnull Vector3d p, @Nonnull Box bbP, @Nonnull Vector3d q, @Nonnull Box bbQ)`  
  _static_
- **method** `return intersectAABBs(p.x, p.y, p.z, bbP, q.x, q.y, q.z, bbQ)`
- **method** `int intersectAABBs(double px, double py, double pz, @Nonnull Box bbP, double qx, double qy, double qz, @Nonnull Box bbQ)`  
  _static_
- **method** `int intersectAABBs(double px, double py, double pz, @Nonnull Box bbP, double qx, double qy, double qz, @Nonnull Box bbQ, double thickness)`  
  _static_
- **method** `boolean intersectRayAABB(@Nonnull Vector3d pos, @Nonnull Vector3d ray, double x, double y, double z, @Nonnull Box box, @Nonnull Vector2d minMax)`  
  _static_
- **method** `double intersectRayAABB(@Nonnull Vector3d pos, @Nonnull Vector3d ray, double x, double y, double z, @Nonnull Box box)`  
  _static_
- **method** `boolean intersectRayAABB(@Nonnull Vector3d pos, @Nonnull Vector3d ray, double x, double y, double z, double radius, double height, @Nonnull Vector2d minMax)`  
  _static_
- **method** `boolean intersectSweptAABBs(@Nonnull Vector3d posP, @Nonnull Vector3d vP, @Nonnull Box p, @Nonnull Vector3d posQ, @Nonnull Box q, @Nonnull Vector2d minMax, @Nonnull Box temp)`  
  _static_
- **method** `return intersectSweptAABBs(posP, vP, p, posQ.x, posQ.y, posQ.z, q, minMax, temp)`
- **method** `boolean intersectSweptAABBs(@Nonnull Vector3d posP, @Nonnull Vector3d vP, @Nonnull Box p, double qx, double qy, double qz, @Nonnull Box q, @Nonnull Vector2d minMax, @Nonnull Box temp)`  
  _static_
- **method** `boolean intersectVectorAABB(@Nonnull Vector3d pos, @Nonnull Vector3d vec, double x, double y, double z, @Nonnull Box box, @Nonnull Vector2d minMax)`  
  _static_
- **method** `boolean intersectVectorAABB(@Nonnull Vector3d pos, @Nonnull Vector3d vec, double x, double y, double z, double radius, double height, @Nonnull Vector2d minMax)`  
  _static_
- **method** `return intersectVectorAABB(posP, vP, qx, qy, qz, temp, minMax)`
- **method** `boolean isDisjoint(int code)`  
  _static_
- **method** `boolean isOverlapping(int code)`  
  _static_
- **method** `boolean isTouching(int code)`  
  _static_
- **ctor** `minkowskiSum(p)`
- **ctor** `return(p >= min && p <= max)`
- **ctor** `return(minMax.x <= minMax.y)`
- **ctor** `return(code == 0)`
- **ctor** `return(code == 56)`
- **ctor** `withInitial(Vector2d::new)`

