# math/vector/VectorBoxUtil.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/vector/VectorBoxUtil.java`

## Types

### class `VectorBoxUtil`

```java
public class VectorBoxUtil
```

#### Fields

- `int key`
- `Int2ObjectMap.Entry<T> next`
- `ObjectIterator<Int2ObjectMap.Entry<T>> objectIterator`
- `T value`
- `Vector3d vector`
- `Vector3d vector`
- `Vector3d vector`
- `double x`
- `double y`
- `double z`

#### Methods / Constructors

- **ctor** `accept(obj, _objV1, _objV2)`
- **ctor** `accept(obj, objV1, objV2)`
- **ctor** `accept(key, value, objV1, objV2)`
- **ctor** `apply(obj)`
- **ctor** `apply(obj)`
- **ctor** `apply(value)`
- **ctor** `for(T obj : input)`
- **method** `void forEachVector(Iterable<Vector3d> vectors, double originX, double originY, double originZ, double apothem, Consumer<Vector3d> consumer)`  
  _static_
- **ctor** `forEachVector(vectors, originX, originY, originZ, apothem, apothem, apothem, consumer)`
- **method** `void forEachVector(Iterable<Vector3d> vectors, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, Consumer<Vector3d> consumer)`  
  _static_
- **method** `void forEachVector(Iterable<Vector3d> vectors, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, Consumer<Vector3d> consumer)`  
  _static_
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, Consumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, Consumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, Consumer<T> consumer)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, BiConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer, objV)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, BiConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer, objV)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, BiConsumer<T, V> consumer, V objV)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, @Nonnull TriConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer, objV1, objV2)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, @Nonnull TriConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer, objV1, objV2)`
- **method** `void forEachVector(Iterable<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, @Nonnull TriConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, IntObjectConsumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, IntObjectConsumer<T> consumer)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, IntObjectConsumer<T> consumer)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, IntBiObjectConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer, objV)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, IntBiObjectConsumer<T, V> consumer, V objV)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer, objV)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, IntBiObjectConsumer<T, V> consumer, V objV)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothem, @Nonnull IntTriObjectConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, apothem, apothem, apothem, consumer, objV1, objV2)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, @Nonnull IntTriObjectConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `forEachVector(input, func, originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, consumer, objV1, objV2)`
- **method** `void forEachVector(@Nonnull Int2ObjectMap<T> input, @Nonnull Function<T, Vector3d> func, double originX, double originY, double originZ, double apothemXMin, double apothemYMin, double apothemZMin, double apothemXMax, double apothemYMax, double apothemZMax, @Nonnull IntTriObjectConsumer<T, V1, V2> consumer, V1 objV1, V2 objV2)`
- **ctor** `getIntKey()`
- **ctor** `getValue()`
- **ctor** `hasNext()`
- **ctor** `if(input instanceof FastCollection)`
- **method** `boolean isInside(double originX, double originY, double originZ, double apothem, @Nonnull Vector3d vector)`  
  _static_
- **method** `return isInside(originX, originY, originZ, apothem, apothem, apothem, vector)`
- **method** `boolean isInside(double originX, double originY, double originZ, double apothemX, double apothemY, double apothemZ, @Nonnull Vector3d vector)`  
  _static_
- **method** `return isInside(originX, originY, originZ, -apothemX, -apothemY, -apothemZ, apothemX, apothemY, apothemZ, vector)`
- **method** `boolean isInside(double originX, double originY, double originZ, double xMin, double yMin, double zMin, double xMax, double yMax, double zMax, @Nonnull Vector3d vector)`  
  _static_
- **ctor** `iterator()`
- **ctor** `next()`
- **ctor** `return(x >= xMin && x <= xMax && y >= yMin && y <= yMax && z >= zMin && z <= zMax)`

