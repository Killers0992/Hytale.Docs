# builtin/hytalegenerator/bounds/SpaceSize.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/bounds/SpaceSize.java`

## Types

### class `SpaceSize`

```java
public class SpaceSize
```

#### Fields

- `Vector3i absMax`
- `Vector3i absMin`
- `SpaceSize aMovedToMax`
- `SpaceSize aMovedToMin`
- `Vector3i maxExclusive`  
  _final_
- `Vector3i maxInclusive`  
  _final_
- `Vector3i minInclusive`  
  _final_
- `Vector3i stackedMax`
- `Vector3i stackedMin`
- `return this`

#### Methods / Constructors

- **ctor** `add(-1, -1, -1)`
- **ctor** `add(delta)`
- **ctor** `add(delta)`
- **ctor** `add(delta)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `clone()`
- **method** `SpaceSize clone()`  
  _public_
- **method** `SpaceSize empty()`  
  _static_
- **method** `Vector3i getMaxExclusive()`  
  _public_
- **method** `Vector3i getMaxInclusive()`  
  _public_
- **method** `Vector3i getMinInclusive()`  
  _public_
- **method** `Vector3i getRange()`  
  _public_
- **ctor** `max(absMin, absMax)`
- **ctor** `max(aMovedToMax.maxExclusive, b.maxExclusive)`
- **method** `SpaceSize merge(@Nonnull SpaceSize a, @Nonnull SpaceSize b)`  
  _static_
- **ctor** `min(aMovedToMin.minInclusive, b.minInclusive)`
- **method** `SpaceSize moveBy(@Nonnull Vector3i delta)`  
  _public_
- **ctor** `moveBy(b.minInclusive)`
- **ctor** `moveBy(b.maxInclusive)`
- **method** `public SpaceSize(@Nonnull Vector3i minInclusive, @Nonnull Vector3i maxExclusive)`
- **method** `public SpaceSize(@Nonnull Vector3i voxel)`
- **method** `public SpaceSize()`
- **method** `new SpaceSize(this.minInclusive, this.maxExclusive)`
- **method** `new SpaceSize(stackedMin, stackedMax)`
- **method** `SpaceSize stack(@Nonnull SpaceSize a, @Nonnull SpaceSize b)`  
  _static_

