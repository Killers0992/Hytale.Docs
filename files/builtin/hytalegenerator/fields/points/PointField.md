# builtin/hytalegenerator/fields/points/PointField.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/points/PointField.java`

## Types

### class `PointField`

```java
abstract class PointField implements PointProvider /* */
```

#### Fields

- `ArrayList<Vector3i> list`
- `return list`
- `ArrayList<Vector2i> list`
- `return list`
- `ArrayList<Integer> list`
- `return list`
- `ArrayList<Vector3d> list`
- `return list`
- `ArrayList<Vector2d> list`
- `return list`
- `ArrayList<Double> list`
- `return list`
- `double scaleX`  
  _protected_
- `return this`
- `return this`

#### Methods / Constructors

- **method** `List<Double> points1d(double min, double max)`  
  _public_
- **ctor** `points1d(min, max, list::add)`
- **method** `List<Integer> points1i(int min, int max)`  
  _public_
- **ctor** `points1i(min, max, list::add)`
- **method** `List<Vector2d> points2d(@Nonnull Vector2d min, @Nonnull Vector2d max)`  
  _public_
- **ctor** `points2d(min, max, list::add)`
- **method** `List<Vector2i> points2i(@Nonnull Vector2i min, @Nonnull Vector2i max)`  
  _public_
- **ctor** `points2i(min, max, list::add)`
- **method** `List<Vector3d> points3d(@Nonnull Vector3d min, @Nonnull Vector3d max)`  
  _public_
- **ctor** `points3d(min, max, list::add)`
- **method** `List<Vector3i> points3i(@Nonnull Vector3i min, @Nonnull Vector3i max)`  
  _public_
- **ctor** `points3i(min, max, list::add)`
- **ctor** `requireNonNull(list)`
- **ctor** `requireNonNull(list)`
- **ctor** `requireNonNull(list)`
- **ctor** `requireNonNull(list)`
- **ctor** `requireNonNull(list)`
- **ctor** `requireNonNull(list)`
- **method** `PointField setScale(double scaleX, double scaleY, double scaleZ, double scaleW)`  
  _public_
- **method** `PointField setScale(double scale)`  
  _public_
- **ctor** `setScale(scale, scale, scale, scale)`

