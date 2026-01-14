# math/vector/VectorSphereUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/VectorSphereUtil.java`

## Types

### class `VectorSphereUtil`

```java
public class VectorSphereUtil
```

#### Fields

- `FastCollection<T> fastCollection`
- `int key`
- `Int2ObjectMap.Entry<T> next`
- `ObjectIterator<Int2ObjectMap.Entry<T>> objectIterator`
- `T value`
- `Vector3d vector`
- `Vector3d vector`
- `Vector3d vector`
- `double x`
- `double xRatio`
- `double y`
- `double yRatio`
- `double z`
- `double zRatio`

#### Methods / Constructors

- **ctor** `accept(obj, _objV1, _objV2)`
- **ctor** `accept(obj, objV1, objV2)`
- **ctor** `accept(key, value, objV1, objV2)`
- **ctor** `apply(obj)`
- **ctor** `apply(obj)`
- **ctor** `apply(value)`
- **ctor** `for(T obj : input)`
- **method** `void forEachVector(Iterable<Vector3d> vectors, double originX, double originY, double originZ, double radius, Consumer<Vector3d> consumer)`  
  _static_
- **ctor** `forEachVector(vectors, originX, originY, originZ, radius, radius, radius, consumer)`
- **method** `void forEachVector(Iterable<Vector3d> vectors, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, Consumer<Vector3d> consumer)`  
  _static_
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, Consumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, Consumer<T> consumer)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, BiConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer, objV)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, BiConsumer<T, V> consumer, V objV)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, @Nonnull TriConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer, objV1, objV2)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, @Nonnull TriConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, IntObjectConsumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, IntObjectConsumer<T> consumer)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, IntBiObjectConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer, objV)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, IntBiObjectConsumer<T, V> consumer, V objV)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radius, @Nonnull IntTriObjectConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, radius, radius, radius, consumer, objV1, objV2)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, @Nonnull IntTriObjectConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `getIntKey()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `if(input instanceof FastCollection)`
- **method** `boolean isInside(double originX, double originY, double originZ, double radius, @Nonnull Vector3d vector)`  
  _static_
- **method** `return isInside(originX, originY, originZ, radius, radius, radius, vector)`
- **method** `boolean isInside(double originX, double originY, double originZ, double radiusX, double radiusY, double radiusZ, @Nonnull Vector3d vector)`  
  _static_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `return(xRatio * xRatio + yRatio * yRatio + zRatio * zRatio <= 1.0D)`

