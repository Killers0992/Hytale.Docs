# builtin/hytalegenerator/density/nodes/PowDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/PowDensity.java`

## Types

### class `PowDensity`

```java
public class PowDensity extends Density
```

#### Fields

- `double exponent`  
  _final_
- `Density input`  
  _private_
- `double value`

#### Methods / Constructors

- **ctor** `if(value < 0.0D)`
- **ctor** `pow(-value, this.exponent)`
- **ctor** `pow(value, this.exponent)`
- **method** `public PowDensity(double exponent, Density input)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_

