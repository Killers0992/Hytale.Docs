# builtin/hytalegenerator/patterns/CuboidPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/patterns/CuboidPattern.java`

## Types

### class `CuboidPattern`

```java
public class CuboidPattern extends Pattern /* */
```

#### Fields

- `Pattern.Context childContext`
- `Vector3i childPosition`
- `return false`
- `return false`
- `Vector3i max`  
  _final_
- `Vector3i min`  
  _final_
- `SpaceSize readSpaceSize`  
  _final_
- `Vector3i scanMax`
- `Vector3i scanMin`
- `Pattern subPattern`  
  _final_
- `return true`

#### Methods / Constructors

- **ctor** `add(context.position)`
- **ctor** `add(context.position)`
- **ctor** `clone()`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `public CuboidPattern(@Nonnull Pattern subPattern, @Nonnull Vector3i min, @Nonnull Vector3i max)`
- **ctor** `for(childPosition.x = scanMin.x; childPosition.x <= scanMax.x; childPosition.x++)`
- **ctor** `for(childPosition.z = scanMin.z; childPosition.z <= scanMax.z; childPosition.z++)`
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **method** `SpaceSize readSpace()`  
  _public_

