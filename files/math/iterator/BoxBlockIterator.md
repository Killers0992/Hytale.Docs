# math/iterator/BoxBlockIterator.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/math/iterator/BoxBlockIterator.java`

## Types

### class `BoxBlockIterator`

```java
final class BoxBlockIterator
```

#### Fields

- `double bx`
- `double by`
- `double bz`
- `BoxBlockIterator.BoxIterationConsumer consumer`
- `return false`
- `return false`
- `return false`
- `int ix`
- `int ix`
- `int iy`
- `int iy`
- `int iz`
- `int iz`
- `double mx`
- `double my`
- `double mz`
- `long posX`
- `long posY`
- `long posZ`
- `int signX`
- `int signY`
- `int signZ`
- `ThreadLocal<BoxIterationBuffer> THREAD_LOCAL_BUFFER`  
  _static_
- `int tx`
- `< tx`
- `< tx`
- `int ty`
- `< ty`
- `< ty`
- `int tz`
- `< tz`
- `< tz`

#### Methods / Constructors

- **method** `boolean accept(long param1Long1, long param1Long2, long param1Long3)`
- **method** `private BoxBlockIterator()`
- **ctor** `for(int iy = 0; iy < ty; iy++)`
- **ctor** `for(int iz = 0; iz < tz; iz++)`
- **ctor** `for(int iz = 0; iz < tz; iz++)`
- **ctor** `for(int ix = 0; ix < tx; ix++)`
- **ctor** `for(int ix = 0; ix < tx; ix++)`
- **ctor** `for(int iy = 0; iy < ty; iy++)`
- **ctor** `get()`
- **method** `BoxIterationBuffer getBuffer()`  
  _static_
- **ctor** `if(x != buf.posX)`
- **ctor** `if(y != buf.posY)`
- **ctor** `if(z != buf.posZ)`
- **method** `new IllegalArgumentException("minX is larger than maxX! Given: " + minX + " > " + maxX)`
- **method** `new IllegalArgumentException("minY is larger than maxY! Given: " + minY + " > " + maxY)`
- **method** `new IllegalArgumentException("minZ is larger than maxZ! Given: " + minZ + " > " + maxZ)`
- **method** `boolean iterate(@Nonnull Box box, @Nonnull Vector3d position, @Nonnull Vector3d d, double maxDistance, @Nonnull BoxIterationConsumer consumer)`  
  _static_
- **method** `boolean iterate(@Nonnull Box box, @Nonnull Vector3d pos, @Nonnull Vector3d d, double maxDistance, @Nonnull BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **method** `return iterate(box.min, box.max, pos, d, maxDistance, consumer, buffer)`
- **method** `boolean iterate(@Nonnull Box box, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer)`  
  _static_
- **method** `boolean iterate(@Nonnull Box box, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **method** `return iterate(box.min, box.max, px, py, pz, dx, dy, dz, maxDistance, consumer, buffer)`
- **method** `boolean iterate(@Nonnull Vector3d min, @Nonnull Vector3d max, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer)`  
  _static_
- **method** `boolean iterate(@Nonnull Vector3d min, @Nonnull Vector3d max, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **method** `return iterate(min.x, min.y, min.z, max.x, max.y, max.z, px, py, pz, dx, dy, dz, maxDistance, consumer, buffer)`
- **method** `boolean iterate(@Nonnull Vector3d min, @Nonnull Vector3d max, @Nonnull Vector3d pos, @Nonnull Vector3d d, double maxDistance, @Nonnull BoxIterationConsumer consumer)`  
  _static_
- **method** `boolean iterate(@Nonnull Vector3d min, @Nonnull Vector3d max, @Nonnull Vector3d pos, @Nonnull Vector3d d, double maxDistance, @Nonnull BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **method** `return iterate(min.x, min.y, min.z, max.x, max.y, max.z, pos.x, pos.y, pos.z, d.x, d.y, d.z, maxDistance, consumer, buffer)`
- **method** `boolean iterate(double minX, double minY, double minZ, double maxX, double maxY, double maxZ, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer)`  
  _static_
- **method** `boolean iterate(double minX, double minY, double minZ, double maxX, double maxY, double maxZ, double px, double py, double pz, double dx, double dy, double dz, double maxDistance, @Nonnull BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **method** `return iterate0(minX, minY, minZ, maxX, maxY, maxZ, px, py, pz, dx, dy, dz, maxDistance, consumer, buffer)`
- **method** `boolean iterate0(double minX, double minY, double minZ, double maxX, double maxY, double maxZ, double posX, double posY, double posZ, double dx, double dy, double dz, double maxDistance, BoxIterationConsumer consumer, @Nonnull BoxIterationBuffer buffer)`  
  _static_
- **ctor** `next()`
- **method** `boolean next()`
- **method** `new NullPointerException("consumer is null!")`
- **method** `new NullPointerException("buffer is null!")`
- **method** `new UnsupportedOperationException("This is a utility class. Do not instantiate.")`
- **ctor** `withInitial(BoxIterationBuffer::new)`

### class `BoxIterationBuffer`

```java
static class BoxIterationBuffer
```

#### Fields

- `BoxBlockIterator.BoxIterationConsumer consumer`
- `double mx`
- `double my`
- `double mz`
- `long posX`
- `long posY`
- `long posZ`
- `int signX`
- `int signY`
- `int signZ`

### interface `BoxIterationConsumer`

```java
static interface BoxIterationConsumer
```

#### Methods / Constructors

- **method** `boolean accept(long param1Long1, long param1Long2, long param1Long3)`
- **method** `boolean next()`

