# builtin/hytalegenerator/bounds/Bounds3i.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/bounds/Bounds3i.java`

## Types

### class `Bounds3i`

```java
public class Bounds3i implements MemInstrument
```

#### Fields

- `Vector3i initialMax`
- `Vector3i max`  
  _final_
- `Vector3i min`  
  _final_
- `long size_byte`
- `Bounds3i stamp`
- `Vector3i swap`
- `Vector3i swap`
- `Vector3i swap`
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
- **method** `Bounds3i assign(@Nonnull Bounds3i other)`  
  _public_
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **method** `Bounds3i assign(@Nonnull Vector3i min, @Nonnull Vector3i max)`  
  _public_
- **ctor** `assign(min)`
- **ctor** `assign(max)`
- **ctor** `assign(Vector3i.ZERO)`
- **ctor** `assign(Vector3i.ZERO)`
- **ctor** `assign(other.min)`
- **ctor** `assign(other.max)`
- **ctor** `assign(this.max)`
- **ctor** `assign(swap)`
- **ctor** `assign(Vector3i.ALL_ONES)`
- **ctor** `assign(Vector3i.ALL_ONES)`
- **method** `public Bounds3i()`
- **method** `public Bounds3i(@Nonnull Vector3i min, @Nonnull Vector3i max)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `Bounds3i clone()`  
  _public_
- **ctor** `clone()`
- **method** `boolean contains(@Nonnull Vector3i position)`  
  _public_
- **method** `boolean contains(@Nonnull Bounds3i other)`  
  _public_
- **ctor** `correct()`
- **ctor** `correct()`
- **ctor** `correct()`
- **method** `void correct()`  
  _public_
- **method** `Bounds3i encompass(@Nonnull Bounds3i other)`  
  _public_
- **method** `Bounds3i encompass(@Nonnull Vector3i position)`  
  _public_
- **ctor** `encompass(stamp)`
- **ctor** `encompass(stamp)`
- **method** `Bounds3i flipOnOriginPoint()`  
  _public_
- **method** `Bounds3i flipOnOriginVoxel()`  
  _public_
- **method** `MemInstrument.Report getMemoryUsage()`  
  _public_
- **method** `Vector3i getSize()`  
  _public_
- **method** `Bounds3i intersect(@Nonnull Bounds3i other)`  
  _public_
- **method** `boolean intersects(@Nonnull Bounds3i other)`  
  _public_
- **method** `boolean isCorrect()`  
  _public_
- **method** `boolean isZeroVolume()`  
  _public_
- **method** `Bounds3i offset(@Nonnull Vector3i vector)`  
  _public_
- **ctor** `offset(this.min)`
- **ctor** `Report(28L)`
- **ctor** `return(position.x >= this.min.x && position.y >= this.min.y && position.z >= this.min.z && position.x < this.max.x && position.y < this.max.y && position.z < this.max.z)`
- **ctor** `return(other.min.x >= this.min.x && other.min.y >= this.min.y && other.min.z >= this.min.z && other.max.x <= this.max.x && other.max.y <= this.max.y && other.max.z <= this.max.z)`
- **ctor** `return(this.min.x < other.max.x && this.min.y < other.max.y && this.min.z < other.max.z && this.max.x > other.min.x && this.max.y > other.min.y && this.max.z > other.min.z)`
- **ctor** `return(this.min.x >= this.max.x || this.min.y >= this.max.y || this.min.z >= this.max.z)`
- **ctor** `return(this.min.x <= this.max.x && this.min.y <= this.max.y && this.min.z <= this.max.z)`
- **ctor** `scale(-1)`
- **ctor** `scale(-1)`
- **method** `Bounds3i stack(@Nonnull Bounds3i other)`  
  _public_
- **ctor** `subtract(this.min)`
- **ctor** `subtract(this.max)`
- **ctor** `subtract(swap)`
- **ctor** `this(Vector3i.ZERO, Vector3i.ZERO)`
- **method** `Bounds3d toBounds3d()`  
  _public_

