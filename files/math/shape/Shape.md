# math/shape/Shape.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/shape/Shape.java`

## Types

### interface `Shape`

```java
public interface Shape
```

#### Methods / Constructors

- **method** `boolean containsPosition(@Nonnull Vector3d origin, @Nonnull Vector3d position)`  
  _default_
- **method** `boolean containsPosition(@Nonnull Vector3d position)`  
  _default_
- **method** `boolean containsPosition(double paramDouble1, double paramDouble2, double paramDouble3)`
- **method** `void expand(double paramDouble)`
- **method** `boolean forEachBlock(@Nonnull Vector3d origin, TriIntPredicate consumer)`  
  _default_
- **method** `boolean forEachBlock(@Nonnull Vector3d origin, double epsilon, TriIntPredicate consumer)`  
  _default_
- **method** `boolean forEachBlock(double x, double y, double z, TriIntPredicate consumer)`  
  _default_
- **method** `return forEachBlock(x, y, z, 0.0D, consumer)`
- **method** `boolean forEachBlock(double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, TriIntPredicate paramTriIntPredicate)`
- **method** `boolean forEachBlock(@Nonnull Vector3d origin, T t, TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(@Nonnull Vector3d origin, double epsilon, T t, TriIntObjPredicate<T> consumer)`
- **method** `boolean forEachBlock(double x, double y, double z, T t, TriIntObjPredicate<T> consumer)`
- **method** `return forEachBlock(x, y, z, 0.0D, t, consumer)`
- **method** `boolean forEachBlock(double paramDouble1, double paramDouble2, double paramDouble3, double paramDouble4, T paramT, TriIntObjPredicate<T> paramTriIntObjPredicate)`
- **method** `Box getBox(@Nonnull Vector3d position)`  
  _default_
- **method** `Box getBox(double paramDouble1, double paramDouble2, double paramDouble3)`

