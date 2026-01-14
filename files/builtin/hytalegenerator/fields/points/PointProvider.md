# builtin/hytalegenerator/fields/points/PointProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/fields/points/PointProvider.java`
- **Package:** `com.hypixel.hytale.builtin.hytalegenerator.fields.points`

## Imports

- `com.hypixel.hytale.math.vector.Vector2d`
- `com.hypixel.hytale.math.vector.Vector2i`
- `com.hypixel.hytale.math.vector.Vector3d`
- `com.hypixel.hytale.math.vector.Vector3i`
- `java.util.function.Consumer`
- `java.util.List`
- `javax.annotation.Nonnull`

## Types

### interface `PointProvider`

```java
public interface PointProvider
```

#### Methods / Constructors

- **method** `List<Double> points1d(double paramDouble1, double paramDouble2)`
- **method** `void points1d(double paramDouble1, double paramDouble2, @Nonnull Consumer<Double> paramConsumer)`
- **method** `List<Integer> points1i(int paramInt1, int paramInt2)`
- **method** `void points1i(int paramInt1, int paramInt2, @Nonnull Consumer<Integer> paramConsumer)`
- **method** `List<Vector2d> points2d(@Nonnull Vector2d paramVector2d1, @Nonnull Vector2d paramVector2d2)`
- **method** `void points2d(@Nonnull Vector2d paramVector2d1, @Nonnull Vector2d paramVector2d2, @Nonnull Consumer<Vector2d> paramConsumer)`
- **method** `List<Vector2i> points2i(@Nonnull Vector2i paramVector2i1, @Nonnull Vector2i paramVector2i2)`
- **method** `void points2i(@Nonnull Vector2i paramVector2i1, @Nonnull Vector2i paramVector2i2, @Nonnull Consumer<Vector2i> paramConsumer)`
- **method** `List<Vector3d> points3d(@Nonnull Vector3d paramVector3d1, @Nonnull Vector3d paramVector3d2)`
- **method** `void points3d(@Nonnull Vector3d paramVector3d1, @Nonnull Vector3d paramVector3d2, @Nonnull Consumer<Vector3d> paramConsumer)`
- **method** `List<Vector3i> points3i(@Nonnull Vector3i paramVector3i1, @Nonnull Vector3i paramVector3i2)`
- **method** `void points3i(@Nonnull Vector3i paramVector3i1, @Nonnull Vector3i paramVector3i2, @Nonnull Consumer<Vector3i> paramConsumer)`

