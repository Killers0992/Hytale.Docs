# builtin/hytalegenerator/density/nodes/AmplitudeDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/AmplitudeDensity.java`

## Types

### class `AmplitudeDensity`

```java
public class AmplitudeDensity extends Density /* */
```

#### Fields

- `NodeFunction amplitudeFunc`  
  _private_
- `Density input`  
  _private_
- `double v`
- `double ZERO_DELTA`  
  _final_

#### Methods / Constructors

- **method** `public AmplitudeDensity(@Nonnull NodeFunction offsetFunction, Density input)`
- **ctor** `get(context.position.y)`
- **ctor** `get(y)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `return(v < 1.0E-9D && v > -1.0E-9D)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `boolean skipInputs(double y)`  
  _public_

