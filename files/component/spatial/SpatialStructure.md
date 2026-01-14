# component/spatial/SpatialStructure.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/component/spatial/SpatialStructure.java`
- **Package:** `com.hypixel.hytale.component.spatial`

## Imports

- `com.hypixel.hytale.math.vector.Vector3d`
- `java.util.List`
- `javax.annotation.Nonnull`
- `javax.annotation.Nullable`

## Types

### interface `SpatialStructure`

```java
public interface SpatialStructure
```

#### Methods / Constructors

- **method** `T closest(@Nonnull Vector3d paramVector3d)`
- **method** `void collect(@Nonnull Vector3d paramVector3d, double paramDouble, @Nonnull List<T> paramList)`
- **method** `void collectBox(@Nonnull Vector3d paramVector3d1, @Nonnull Vector3d paramVector3d2, @Nonnull List<T> paramList)`
- **method** `void collectCylinder(@Nonnull Vector3d paramVector3d, double paramDouble1, double paramDouble2, @Nonnull List<T> paramList)`
- **method** `String dump()`
- **method** `void ordered(@Nonnull Vector3d paramVector3d, double paramDouble, @Nonnull List<T> paramList)`
- **method** `void ordered3DAxis(@Nonnull Vector3d paramVector3d, double paramDouble1, double paramDouble2, double paramDouble3, @Nonnull List<T> paramList)`
- **method** `void rebuild(@Nonnull SpatialData<T> paramSpatialData)`
- **method** `int size()`

