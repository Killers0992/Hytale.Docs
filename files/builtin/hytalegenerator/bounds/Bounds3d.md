# builtin/hytalegenerator/bounds/Bounds3d.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/bounds/Bounds3d.java`

## Types

### class `Bounds3d`

```java
public class Bounds3d implements MemInstrument
```

#### Fields

- `Vector3d initialMax`
- `Vector3d max`  
  _final_
- `Vector3d min`  
  _final_
- `long size_byte`
- `Bounds3d stamp`
- `Vector3d swap`
- `Vector3d swap`
- `Vector3d swap`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`
- `return this`

#### Methods / Constructors

- **ctor** `add(vector)`
- **ctor** `add(vector)`
- **method** `Bounds3d assign(@Nonnull Bounds3d other)`  
  _public_
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **method** `Bounds3d assign(@Nonnull Vector3d min, @Nonnull Vector3d max)`  
  _public_
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(Vector3d.ZERO)`
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **ctor** `assign(this.max)`
- **ctor** `assign(swap)`
- **ctor** `assign(Vector3d.ALL_ONES)`
- **ctor** `assign(Vector3d.ALL_ONES)`
- **method** `public Bounds3d()`
- **method** `public Bounds3d(@Nonnull Vector3d min, @Nonnull Vector3d max)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `Bounds3d clone()`  
  _public_
- **ctor** `clone()`
- **method** `boolean contains(@Nonnull Vector3d position)`  
  _public_
- **method** `boolean contains(@Nonnull Bounds3d other)`  
  _public_
- **ctor** `correct()`
- **ctor** `correct()`
- **ctor** `correct()`
- **method** `void correct()`  
  _public_
- **method** `Bounds3d encompass(@Nonnull Bounds3d other)`  
  _public_
- **method** `Bounds3d encompass(@Nonnull Vector3d position)`  
  _public_
- **ctor** `encompass(stamp)`
- **ctor** `encompass(stamp)`
- **method** `Bounds3d flipOnOriginPoint()`  
  _public_
- **method** `Bounds3d flipOnOriginVoxel()`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **method** `Vector3d getSize()`  
  _public_
- **method** `Bounds3d intersect(@Nonnull Bounds3d other)`  
  _public_
- **method** `boolean intersects(@Nonnull Bounds3d other)`  
  _public_
- **method** `boolean isCorrect()`  
  _public_
- **method** `boolean isZeroVolume()`  
  _public_
- **method** `Bounds3d offset(@Nonnull Vector3d vector)`  
  _public_
- **ctor** `offset(this.min)`
- **ctor** `offset(initialMax)`
- **ctor** `Report(40L)`
- **ctor** `return(position.x >= this.min.x && position.y >= this.min.y && position.z >= this.min.z && position.x < this.max.x && position.y < this.max.y && position.z < this.max.z)`
- **ctor** `return(other.min.x >= this.min.x && other.min.y >= this.min.y && other.min.z >= this.min.z && other.max.x <= this.max.x && other.max.y <= this.max.y && other.max.z <= this.max.z)`
- **ctor** `return(this.min.x < other.max.x && this.min.y < other.max.y && this.min.z < other.max.z && this.max.x > other.min.x && this.max.y > other.min.y && this.max.z > other.min.z)`
- **ctor** `return(this.min.x >= this.max.x || this.min.y >= this.max.y || this.min.z >= this.max.z)`
- **ctor** `return(this.min.x <= this.max.x && this.min.y <= this.max.y && this.min.z <= this.max.z)`
- **ctor** `scale(-1.0D)`
- **ctor** `scale(-1.0D)`
- **method** `Bounds3d stack(@Nonnull Bounds3d other)`  
  _public_
- **ctor** `subtract(this.min)`
- **ctor** `subtract(this.max)`
- **ctor** `subtract(swap)`
- **ctor** `this(Vector3d.ZERO, Vector3d.ZERO)`

