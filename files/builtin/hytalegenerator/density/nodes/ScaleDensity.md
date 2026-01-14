# builtin/hytalegenerator/density/nodes/ScaleDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/ScaleDensity.java`

## Types

### class `ScaleDensity`

```java
public class ScaleDensity extends Density
```

#### Fields

- `Density.Context childContext`
- `Density input`  
  _private_
- `boolean isInvalid`  
  _final_
- `Vector3d scale`  
  _final_
- `Vector3d scaledPosition`

#### Methods / Constructors

- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(childContext)`
- **ctor** `scale(this.scale)`
- **method** `public ScaleDensity(double scaleX, double scaleY, double scaleZ, Density input)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d(1.0D / scaleX, 1.0D / scaleY, 1.0D / scaleZ)`

