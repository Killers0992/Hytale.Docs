# builtin/hytalegenerator/density/nodes/ShellDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/ShellDensity.java`

## Types

### class `ShellDensity`

```java
public class ShellDensity extends Density /* */
```

#### Fields

- `double amplitude`
- `return amplitude`
- `double angle`
- `Double2DoubleFunction angleCurve`  
  _final_
- `Vector3d axis`  
  _final_
- `double distance`
- `Double2DoubleFunction distanceCurve`  
  _final_
- `boolean isMirrored`  
  _final_
- `Vector3d radialVector`
- `double ZERO_DELTA`  
  _final_

#### Methods / Constructors

- **ctor** `angle(radialVector, this.axis)`
- **ctor** `applyAsDouble(distance)`
- **ctor** `applyAsDouble(angle)`
- **ctor** `clone()`
- **ctor** `distance(context.position, Vector3d.ZERO)`
- **ctor** `if(this.isMirrored && angle > 90.0D)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **method** `public ShellDensity(@Nonnull Double2DoubleFunction angleCurve, @Nonnull Double2DoubleFunction distanceCurve, @Nonnull Vector3d axis, boolean isMirrored)`

