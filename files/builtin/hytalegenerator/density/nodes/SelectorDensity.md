# builtin/hytalegenerator/density/nodes/SelectorDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/SelectorDensity.java`

## Types

### class `SelectorDensity`

```java
public class SelectorDensity extends Density
```

#### Fields

- `double fromMax`  
  _final_
- `double fromMin`  
  _final_
- `Density input`  
  _private_
- `double smoothRange`  
  _final_
- `double toMax`  
  _final_
- `double toMin`  
  _final_
- `double v`
- `return v`
- `return v`

#### Methods / Constructors

- **ctor** `if(this.smoothRange == 0.0D)`
- **method** `new IllegalArgumentException("min larger than max")`
- **ctor** `max(this.toMin, v)`
- **ctor** `min(this.toMax, v)`
- **ctor** `normalize(this.fromMin, this.fromMax, this.toMin, this.toMax, v)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `public SelectorDensity(double fromMin, double fromMax, double toMin, double toMax, double smoothRange, Density input)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `smoothMax(this.smoothRange, this.toMin, v)`
- **ctor** `smoothMin(this.smoothRange, v, this.toMax)`

