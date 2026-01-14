# builtin/hytalegenerator/density/nodes/DistanceDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/DistanceDensity.java`

## Types

### class `DistanceDensity`

```java
public class DistanceDensity extends Density /* */
```

#### Fields

- `double distance`
- `Double2DoubleFunction falloffFunction`  
  _final_
- `double ZERO_DELTA`  
  _final_

#### Methods / Constructors

- **ctor** `distance(context.position.x, context.position.y, context.position.z, 0.0D, 0.0D, 0.0D)`
- **method** `public DistanceDensity(@Nonnull Double2DoubleFunction falloffFunction)`
- **ctor** `get(distance)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_

