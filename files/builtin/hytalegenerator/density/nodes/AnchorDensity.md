# builtin/hytalegenerator/density/nodes/AnchorDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/AnchorDensity.java`

## Types

### class `AnchorDensity`

```java
public class AnchorDensity extends Density /* */
```

#### Fields

- `Vector3d anchor`
- `Density.Context childContext`
- `Vector3d childPosition`
- `Density.Context context1`
- `Density input`  
  _private_
- `boolean isReversed`  
  _final_
- `Vector3d vector3d`

#### Methods / Constructors

- **method** `public AnchorDensity(Density input, boolean isReversed)`
- **ctor** `Context(context)`
- **ctor** `Context(context)`
- **ctor** `if(anchor == null)`
- **ctor** `if(this.isReversed)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context1)`
- **ctor** `process(childContext)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d(context.position.x + anchor.x, context.position.y + anchor.y, context.position.z + anchor.z)`
- **method** `new Vector3d(context.position.x - anchor.x, context.position.y - anchor.y, context.position.z - anchor.z)`

