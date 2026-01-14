# builtin/hytalegenerator/density/nodes/XOverrideDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/XOverrideDensity.java`

## Types

### class `XOverrideDensity`

```java
public class XOverrideDensity extends Density /* */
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
- **method** `new Vector3d(this.value, context.position.y, context.position.z)`
- **method** `public XOverrideDensity(@Nonnull Density input, double value)`

