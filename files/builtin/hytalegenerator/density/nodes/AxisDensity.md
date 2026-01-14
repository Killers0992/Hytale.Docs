# builtin/hytalegenerator/density/nodes/AxisDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/AxisDensity.java`

## Types

### class `AxisDensity`

```java
public class AxisDensity extends Density
```

#### Fields

- `Vector3d anchor`
- `Vector3d axis`  
  _final_
- `double distance`
- `double distance`
- `Double2DoubleFunction distanceCurve`  
  _final_
- `boolean isAnchored`  
  _final_
- `Vector3d position`
- `double ZERO_DELTA`  
  _final_
- `Vector3d ZERO_VECTOR`  
  _final_

#### Methods / Constructors

- **method** `public AxisDensity(@Nonnull Double2DoubleFunction distanceCurve, @Nonnull Vector3d axis, boolean isAnchored)`
- **ctor** `distanceToLine3d(context.position, ZERO_VECTOR, this.axis)`
- **ctor** `distanceToLine3d(position, ZERO_VECTOR, this.axis)`
- **ctor** `get(distance)`
- **ctor** `get(distance)`
- **ctor** `if(this.isAnchored)`
- **ctor** `if(context == null)`
- **ctor** `if(anchor == null)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **method** `return processAnchored(context)`
- **method** `double processAnchored(@Nonnull Density.Context context)`  
  _private_
- **ctor** `subtract(anchor)`
- **method** `new Vector3d()`

