# builtin/hytalegenerator/density/nodes/ZOverrideDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/ZOverrideDensity.java`

## Types

### class `ZOverrideDensity`

```java
public class ZOverrideDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `Vector3d childPosition`
- `Density input`  
  _private_
- `double value`  
  _final_

#### Methods / Constructors

- **ctor** `Context(context)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(childContext)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d(context.position.x, context.position.y, this.value)`
- **method** `public ZOverrideDensity(@Nonnull Density input, double value)`

