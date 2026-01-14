# builtin/hytalegenerator/density/nodes/SliderDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/SliderDensity.java`

## Types

### class `SliderDensity`

```java
public class SliderDensity extends Density
```

#### Fields

- `Density.Context childContext`
- `Vector3d childPosition`
- `Density input`  
  _private_
- `double slideX`  
  _final_
- `double slideY`  
  _final_
- `double slideZ`  
  _final_

#### Methods / Constructors

- **ctor** `Context(context)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(childContext)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `public SliderDensity(double slideX, double slideY, double slideZ, Density input)`
- **method** `new Vector3d(context.position.x - this.slideX, context.position.y - this.slideY, context.position.z - this.slideZ)`

