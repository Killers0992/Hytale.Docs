# builtin/hytalegenerator/density/nodes/YOverrideDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/YOverrideDensity.java`

## Types

### class `YOverrideDensity`

```java
public class YOverrideDensity extends Density /* */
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
- **method** `new Vector3d(context.position.x, this.value, context.position.z)`
- **method** `public YOverrideDensity(@Nonnull Density input, double value)`

