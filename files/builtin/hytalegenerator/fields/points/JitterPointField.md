# builtin/hytalegenerator/fields/points/JitterPointField.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/points/JitterPointField.java`

## Types

### class `JitterPointField`

```java
public class JitterPointField extends PointField /* */
```

#### Fields

- `Vector3d cellMax`
- `Vector2d cellMax`
- `Vector3d cellMin`
- `Vector2d cellMin`
- `double jitter`  
  _final_
- `FastNoiseLite noise`  
  _final_
- `Vector3d point`
- `Vector2d point`
- `double point`
- `Vector2d scaleDown2d`  
  _final_
- `Vector3d scaleDown3d`  
  _final_
- `Vector2d scaleUp2d`  
  _final_
- `Vector3d scaleUp3d`  
  _final_
- `int seed`  
  _final_
- `double x`
- `double x`
- `double x`
- `double y`
- `double z`
- `double z`

#### Methods / Constructors

- **ctor** `accept(point)`
- **ctor** `accept(point)`
- **method** `new FastNoiseLite()`
- **ctor** `fastRound(cellMin.x)`
- **ctor** `fastRound(cellMin.y)`
- **ctor** `fastRound(cellMin.z)`
- **ctor** `fastRound(cellMax.x)`
- **ctor** `fastRound(cellMax.y)`
- **ctor** `fastRound(cellMax.z)`
- **ctor** `fastRound(cellMin.x)`
- **ctor** `fastRound(cellMin.y)`
- **ctor** `fastRound(cellMax.x)`
- **ctor** `fastRound(cellMax.y)`
- **ctor** `for(x = cellMin.x; x <= cellMax.x + 0.25D; x++)`
- **ctor** `for(y = cellMin.y; y <= cellMax.y + 0.25D; y++)`
- **ctor** `for(z = cellMin.z; z <= cellMax.z + 0.25D; z++)`
- **ctor** `for(x = cellMin.x; x <= cellMax.x + 0.25D; x++)`
- **ctor** `for(z = cellMin.y; z <= cellMax.y + 0.25D; z++)`
- **ctor** `for(x = min - this.scaleX; x < max + this.scaleX; x += this.scaleX)`
- **method** `public JitterPointField(int seed, double jitter)`
- **ctor** `pointFor(this.seed, this.jitter, x, y, z)`
- **ctor** `pointFor(this.seed, this.jitter, x, z)`
- **ctor** `pointFor(this.seed, this.jitter, x)`
- **method** `void points1d(double min, double max, @Nonnull Consumer<Double> pointsOut)`  
  _public_
- **method** `void points1i(int min, int max, @Nonnull Consumer<Integer> pointsOut)`  
  _public_
- **method** `void points2d(@Nonnull Vector2d min, @Nonnull Vector2d max, @Nonnull Consumer<Vector2d> pointsOut)`  
  _public_
- **method** `void points2i(@Nonnull Vector2i min, @Nonnull Vector2i max, @Nonnull Consumer<Vector2i> pointsOut)`  
  _public_
- **method** `void points3d(@Nonnull Vector3d min, @Nonnull Vector3d max, @Nonnull Consumer<Vector3d> pointsOut)`  
  _public_
- **method** `void points3i(@Nonnull Vector3i min, @Nonnull Vector3i max, @Nonnull Consumer<Vector3i> pointsOut)`  
  _public_
- **ctor** `scale(this.scaleDown3d)`
- **ctor** `scale(this.scaleDown3d)`
- **ctor** `scale(this.scaleUp3d)`
- **ctor** `scale(this.scaleDown2d)`
- **ctor** `scale(this.scaleDown2d)`
- **ctor** `scale(this.scaleUp2d)`
- **method** `PointField setScale(double scaleX, double scaleY, double scaleZ, double scaleW)`  
  _public_
- **ctor** `setScale(scaleX, scaleY, scaleZ, scaleW)`
- **method** `new Vector2d(1.0D, 1.0D)`
- **method** `new Vector2d(1.0D, 1.0D)`
- **method** `new Vector3d(1.0D, 1.0D, 1.0D)`
- **method** `new Vector3d(1.0D, 1.0D, 1.0D)`

