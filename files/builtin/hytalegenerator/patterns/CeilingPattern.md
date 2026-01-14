# builtin/hytalegenerator/patterns/CeilingPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/patterns/CeilingPattern.java`

## Types

### class `CeilingPattern`

```java
public class CeilingPattern extends Pattern
```

#### Fields

- `Pattern airPattern`  
  _final_
- `Pattern.Context ceilingContext`
- `Pattern ceilingPattern`  
  _final_
- `Vector3i ceilingPosition`
- `SpaceSize ceilingSpace`
- `return false`
- `SpaceSize readSpaceSize`  
  _final_

#### Methods / Constructors

- **method** `public CeilingPattern(@Nonnull Pattern ceilingPattern, @Nonnull Pattern airPattern)`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `boolean matches(@Nonnull Pattern.Context context)`  
  _public_
- **ctor** `readSpace()`
- **method** `SpaceSize readSpace()`  
  _public_
- **method** `new Vector3i(context.position.x, context.position.y + 1, context.position.z)`

