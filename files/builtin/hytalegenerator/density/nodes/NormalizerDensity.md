# builtin/hytalegenerator/density/nodes/NormalizerDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/NormalizerDensity.java`

## Types

### class `NormalizerDensity`

```java
public class NormalizerDensity extends Density
```

#### Fields

- `double fromMax`  
  _final_
- `double fromMin`  
  _final_
- `Density input`  
  _private_
- `double toMax`  
  _final_
- `double toMin`  
  _final_

#### Methods / Constructors

- **method** `new IllegalArgumentException("min larger than max")`
- **method** `public NormalizerDensity(double fromMin, double fromMax, double toMin, double toMax, Density input)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_

