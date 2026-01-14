# builtin/hytalegenerator/density/nodes/SmoothClampDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/SmoothClampDensity.java`

## Types

### class `SmoothClampDensity`

```java
public class SmoothClampDensity extends Density
```

#### Fields

- `Density input`  
  _private_
- `double max`  
  _final_
- `double min`  
  _final_
- `double range`  
  _final_
- `double value`
- `return value`

#### Methods / Constructors

- **method** `new IllegalArgumentException("invalid range + range")`
- **method** `new IllegalArgumentException("max smaller than min")`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `public SmoothClampDensity(double min, double max, double range, Density input)`
- **ctor** `smoothMax(this.range, this.min, value)`
- **ctor** `smoothMin(this.range, this.max, value)`

