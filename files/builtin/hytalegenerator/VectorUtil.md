# builtin/hytalegenerator/VectorUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/VectorUtil.java`

## Types

### class `VectorUtil`

```java
public class VectorUtil
```

#### Fields

- `Vector3d _A`
- `Vector3d _A`
- `Vector3d _B`
- `Vector3d _B`
- `Vector3d A`
- `Vector3d A`
- `Vector3d B`
- `Vector3d B`
- `double bottomLeft`
- `double bottomRight`
- `double cosAngle`
- `Vector3d cross`
- `Vector3d cross`
- `Vector3d crossProd`
- `Vector3d crossProduct`
- `double d0`
- `double d0`
- `double d1`
- `double d1`
- `double denom`
- `double denom`
- `double det`
- `return det`
- `double detA`
- `double detA`
- `double detB`
- `double detB`
- `double distance`
- `Vector2i>> distances`
- `double dot`
- `double dot`
- `double dot`
- `double dot`
- `boolean[] flags`
- `return flags`
- `return flags`
- `return flags`
- `return flags`
- `return flags`
- `return flags`
- `int i`
- `int index`  
  _private_
- `double lineLength`
- `double lineLength`
- `double lineLength`
- `double lineLength`
- `double lineLength`
- `Vector3d lineUnitVec`
- `Vector3d lineUnitVec`
- `Vector3d lineUnitVec`
- `Vector3d lineUnitVec`
- `Vector3d lineUnitVec`
- `Vector3d lineVec`
- `Vector3d lineVec`
- `Vector3d lineVec`
- `Vector3d lineVec`
- `Vector3d lineVec`
- `double magA`
- `double magA`
- `double magB`
- `double magB`
- `Vector3d nearestPoint`
- `Vector3d nearestPoint`
- `Vector3d nearestPoint`
- `Vector3d nearestPoint`
- `Vector3d nearestPoint`
- `Vector3d pA`
- `Vector3d pA`
- `Vector3d pB`
- `Vector3d pB`
- `Vector3d pointVec`
- `Vector3d pointVec`
- `Vector3d pointVec`
- `Vector3d pointVec`
- `Vector3d pointVec`
- `Vector3d pointVecScaled`
- `Vector3d pointVecScaled`
- `Vector3d pointVecScaled`
- `Vector3d pointVecScaled`
- `Vector3d pointVecScaled`
- `double sinAngle`
- `ArrayList<Vector2i> sorted`
- `return sorted`
- `double t`
- `double t`
- `double t`
- `double t`
- `Vector3d t`
- `Vector3d t`
- `double t`
- `double t0`
- `double t0`
- `double t1`
- `double t1`
- `double top`
- `Vector3d unitAxis`
- `Vector2i vec`
- `double x`
- `double xPrime`
- `double y`
- `double yPrime`
- `double z`
- `double zPrime`

#### Methods / Constructors

- **ctor** `acos(top / bottomLeft * bottomRight)`
- **ctor** `add(p0)`
- **ctor** `add(p0)`
- **ctor** `add(a0)`
- **ctor** `add(b0)`
- **ctor** `add(a0)`
- **ctor** `add(b0)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(a0, -1.0D)`
- **ctor** `addScaled(b0, -1.0D)`
- **ctor** `addScaled(a0, -1.0D)`
- **ctor** `addScaled(a0, -1.0D)`
- **ctor** `addScaled(b0, -1.0D)`
- **ctor** `addScaled(a0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **ctor** `addScaled(p0, -1.0D)`
- **method** `double angle(@Nonnull Vector3d a, @Nonnull Vector3d b)`  
  _static_
- **method** `boolean areasOverlap(@Nonnull Vector3d minA, @Nonnull Vector3d maxA, @Nonnull Vector3d minB, @Nonnull Vector3d maxB)`  
  _static_
- **ctor** `assign(a0)`
- **ctor** `assign(b0)`
- **ctor** `assign(a0)`
- **ctor** `assign(b1)`
- **ctor** `assign(a1)`
- **ctor** `assign(b0)`
- **ctor** `assign(a1)`
- **ctor** `assign(b1)`
- **ctor** `assign(pA)`
- **ctor** `assign(pB)`
- **method** `void bitShiftLeft(int shift, @Nonnull Vector3i vector)`  
  _static_
- **method** `void bitShiftRight(int shift, @Nonnull Vector3i vector)`  
  _static_
- **ctor** `clamp(0.0D, t, 1.0D)`
- **ctor** `clamp(0.0D, t, 1.0D)`
- **ctor** `clamp(0.0D, t, 1.0D)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `cos(angle)`
- **ctor** `cross(_B)`
- **ctor** `cross(_B)`
- **ctor** `cross(v2)`
- **ctor** `cross(vec)`
- **ctor** `determinant(t, _B, cross)`
- **ctor** `determinant(t, _A, cross)`
- **ctor** `determinant(t, _B, cross)`
- **ctor** `determinant(t, _A, cross)`
- **method** `double determinant(@Nonnull Vector3d v1, @Nonnull Vector3d v2)`  
  _static_
- **method** `double determinant(@Nonnull Vector3d a, @Nonnull Vector3d b, @Nonnull Vector3d c)`  
  _static_
- **ctor** `distance(vec.x, vec.y, origin.x, origin.y)`
- **method** `DoubleObjectPair<Vector3d> distanceAndNearestPointOnSegment3d(@Nonnull Vector3d point, @Nonnull Vector3d p0, @Nonnull Vector3d p1)`  
  _static_
- **ctor** `distanceTo(pointVec)`
- **ctor** `distanceTo(pointVec)`
- **ctor** `distanceTo(b0)`
- **ctor** `distanceTo(b1)`
- **ctor** `distanceTo(b0)`
- **ctor** `distanceTo(b1)`
- **ctor** `distanceTo(pB)`
- **method** `double distanceToLine3d(@Nonnull Vector3d point, @Nonnull Vector3d p0, @Nonnull Vector3d p1)`  
  _static_
- **method** `return distanceToLine3d(a0, b0, b1)`
- **method** `double distanceToSegment3d(@Nonnull Vector3d point, @Nonnull Vector3d p0, @Nonnull Vector3d p1)`  
  _static_
- **ctor** `dot(pointVecScaled)`
- **ctor** `dot(pointVecScaled)`
- **ctor** `dot(pointVecScaled)`
- **ctor** `dot(pointVecScaled)`
- **ctor** `dot(pointVecScaled)`
- **ctor** `dropHash()`
- **ctor** `dropHash()`
- **ctor** `for(int i = 0; i < vectors.size()`
- **ctor** `for(Pair<Double, Vector2i> pair : distances)`
- **method** `int from(@Nonnull Vector3i vec)`  
  _public_
- **method** `int from(@Nonnull Vector2i vec)`  
  _public_
- **method** `double from(@Nonnull Vector3d vec)`  
  _public_
- **method** `double from(@Nonnull Vector2d vec)`  
  _public_
- **method** `Vector3i fromOperation(@Nonnull Vector3i v1, @Nonnull Vector3i v2, @Nonnull BiOperation3i operation)`  
  _static_
- **method** `Vector3i fromOperation(@Nonnull NakedOperation3i operation)`  
  _static_
- **ctor** `get(i)`
- **method** `int getIndex()`  
  _public_
- **ctor** `if(denom == 0.0D)`
- **ctor** `if(clamp)`
- **ctor** `if(d0 <= 0.0D && d1 <= 0.0D)`
- **ctor** `if(d0 >= magA && d1 >= magA)`
- **ctor** `if(clamp)`
- **ctor** `if(t0 < 0.0D)`
- **method** `else if(t0 > magA)`
- **ctor** `if(t1 < 0.0D)`
- **method** `else if(t1 > magB)`
- **ctor** `if(t0 < 0.0D || t0 > magA)`
- **ctor** `if(dot < 0.0D)`
- **method** `else if(dot > magB)`
- **ctor** `if(t1 < 0.0D || t1 > magA)`
- **ctor** `if(dot < 0.0D)`
- **method** `else if(dot > magA)`
- **ctor** `if(denom == 0.0D)`
- **ctor** `if(clamp)`
- **ctor** `if(d0 <= 0.0D && d1 <= 0.0D)`
- **ctor** `if(d0 >= magA && d1 >= magA)`
- **ctor** `if(clamp)`
- **ctor** `if(t0 < 0.0D)`
- **method** `else if(t0 > magA)`
- **ctor** `if(t1 < 0.0D)`
- **method** `else if(t1 > magB)`
- **ctor** `if(t0 < 0.0D || t0 > magA)`
- **ctor** `if(dot < 0.0D)`
- **method** `else if(dot > magB)`
- **ctor** `if(t1 < 0.0D || t1 > magA)`
- **ctor** `if(dot < 0.0D)`
- **method** `else if(dot > magA)`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException("negative shift")`
- **method** `new IllegalArgumentException("negative shift")`
- **method** `boolean isAnyGreater(@Nonnull Vector3d point, @Nonnull Vector3d limit)`  
  _static_
- **method** `boolean isAnyGreater(@Nonnull Vector3i point, @Nonnull Vector3i limit)`  
  _static_
- **method** `boolean isAnyGreater(@Nonnull Vector2d point, @Nonnull Vector2d limit)`  
  _static_
- **method** `boolean isAnyGreater(@Nonnull Vector2i point, @Nonnull Vector2i limit)`  
  _static_
- **method** `boolean isAnySmaller(@Nonnull Vector3d point, @Nonnull Vector3d limit)`  
  _static_
- **method** `boolean isAnySmaller(@Nonnull Vector3i point, @Nonnull Vector3i limit)`  
  _static_
- **method** `boolean isAnySmaller(@Nonnull Vector2d point, @Nonnull Vector2d limit)`  
  _static_
- **method** `boolean isAnySmaller(@Nonnull Vector2i point, @Nonnull Vector2i limit)`  
  _static_
- **method** `boolean isInside(@Nonnull Vector3i point, @Nonnull Vector3i min, @Nonnull Vector3i max)`  
  _static_
- **method** `boolean isInside(@Nonnull Vector3d point, @Nonnull Vector3d min, @Nonnull Vector3d max)`  
  _static_
- **method** `boolean isInside(@Nonnull Vector2d point, @Nonnull Vector2d min, @Nonnull Vector2d max)`  
  _static_
- **method** `boolean isSmaller(@Nonnull Vector3d point, @Nonnull Vector3d limit)`  
  _static_
- **method** `boolean isSmaller(@Nonnull Vector2d point, @Nonnull Vector2d limit)`  
  _static_
- **method** `boolean isSmaller(@Nonnull Vector2i point, @Nonnull Vector2i limit)`  
  _static_
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **ctor** `length()`
- **method** `Vector3d nearestPointOnLine3d(@Nonnull Vector3d point, @Nonnull Vector3d p0, @Nonnull Vector3d p1)`  
  _static_
- **method** `Vector3d nearestPointOnSegment3d(@Nonnull Vector3d point, @Nonnull Vector3d p0, @Nonnull Vector3d p1)`  
  _static_
- **ctor** `normalize()`
- **method** `Retriever ofIndex(int index)`  
  _static_
- **method** `List<Vector2i> orderByDistanceFrom(@Nonnull Vector2i origin, @Nonnull List<Vector2i> vectors)`  
  _static_
- **method** `public Retriever(int index)`
- **method** `new Retriever(index)`
- **ctor** `return(point.x >= min.x && point.x < max.x && point.y >= min.y && point.y < max.y && point.z >= min.z && point.z < max.z)`
- **ctor** `return(point.x < limit.x || point.y < limit.y || point.z < limit.z)`
- **ctor** `return(point.x < limit.x && point.y < limit.y && point.z < limit.z)`
- **ctor** `return(point.x > limit.x || point.y > limit.y || point.z > limit.z)`
- **ctor** `return(point.x < limit.x || point.y < limit.y || point.z < limit.z)`
- **ctor** `return(point.x > limit.x || point.y > limit.y || point.z > limit.z)`
- **ctor** `return(point.x < limit.x || point.y < limit.y)`
- **ctor** `return(point.x < limit.x && point.y < limit.y)`
- **ctor** `return(point.x > limit.x || point.y > limit.y)`
- **ctor** `return(point.x < limit.x || point.y < limit.y)`
- **ctor** `return(point.x < limit.x && point.y < limit.y)`
- **ctor** `return(point.x > limit.x || point.y > limit.y)`
- **method** `void rotateAroundAxis(@Nonnull Vector3d vec, @Nonnull Vector3d axis, double theta)`  
  _static_
- **method** `void rotateVectorByAxisAngle(@Nonnull Vector3d vec, @Nonnull Vector3d axis, double angle)`  
  _static_
- **method** `int run(int param1Int1, int param1Int2, @Nonnull VectorUtil.Retriever param1Retriever)`
- **method** `int run(@Nonnull VectorUtil.Retriever param1Retriever)`
- **method** `int run(int param1Int, @Nonnull VectorUtil.Retriever param1Retriever)`
- **ctor** `scale(1.0D / lineLength)`
- **ctor** `scale(t)`
- **ctor** `scale(1.0D / lineLength)`
- **ctor** `scale(t)`
- **ctor** `scale(1.0D / lineLength)`
- **ctor** `scale(t)`
- **ctor** `scale(1.0D / lineLength)`
- **ctor** `scale(t)`
- **ctor** `scale(1.0D / magA)`
- **ctor** `scale(1.0D / magB)`
- **ctor** `scale(1.0D / magA)`
- **ctor** `scale(1.0D / magB)`
- **ctor** `scale(1.0D / lineLength)`
- **ctor** `scale(t)`
- **ctor** `setLength(1.0D)`
- **ctor** `setLength(1.0D)`
- **ctor** `setLength(1.0D)`
- **ctor** `setLength(1.0D)`
- **ctor** `setLength(1.0D)`
- **method** `double shortestDistanceBetweenTwoSegments(@Nonnull Vector3d a0, @Nonnull Vector3d a1, @Nonnull Vector3d b0, @Nonnull Vector3d b1, boolean clamp)`  
  _static_
- **method** `boolean[] shortestSegmentBetweenTwoSegments(@Nonnull Vector3d a0, @Nonnull Vector3d a1, @Nonnull Vector3d b0, @Nonnull Vector3d b1, boolean clamp, @Nonnull Vector3d p0Out, @Nonnull Vector3d p1Out)`  
  _static_
- **ctor** `sin(theta)`
- **ctor** `sin(theta)`
- **ctor** `sin(theta)`
- **ctor** `sin(angle)`
- **ctor** `sqrt(a.x * a.x + a.y * a.y + a.z * a.z)`
- **ctor** `sqrt(b.x * b.x + b.y * b.y + b.z * b.z)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`
- **method** `new Vector3d(axis)`

### class `Retriever`

```java
static class Retriever
```

#### Fields

- `int index`  
  _private_

#### Methods / Constructors

- **method** `int from(@Nonnull Vector3i vec)`  
  _public_
- **method** `int from(@Nonnull Vector2i vec)`  
  _public_
- **method** `double from(@Nonnull Vector3d vec)`  
  _public_
- **method** `double from(@Nonnull Vector2d vec)`  
  _public_
- **method** `int getIndex()`  
  _public_
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `new IllegalArgumentException()`
- **method** `Retriever ofIndex(int index)`  
  _static_
- **method** `public Retriever(int index)`
- **method** `new Retriever(index)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`
- **ctor** `switch(this.index)`

### interface `BiOperation3i`

```java
static interface BiOperation3i
```

#### Methods / Constructors

- **method** `int run(int param1Int1, int param1Int2, @Nonnull VectorUtil.Retriever param1Retriever)`

### interface `NakedOperation3i`

```java
static interface NakedOperation3i
```

#### Methods / Constructors

- **method** `int run(@Nonnull VectorUtil.Retriever param1Retriever)`

### interface `Operation3i`

```java
static interface Operation3i
```

#### Methods / Constructors

- **method** `int run(int param1Int, @Nonnull VectorUtil.Retriever param1Retriever)`

