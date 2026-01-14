# builtin/hytalegenerator/density/nodes/CylinderDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/CylinderDensity.java`

## Types

### class `CylinderDensity`

```java
public class CylinderDensity extends Density /* */
```

#### Fields

- `Double2DoubleFunction axialCurve`  
  _final_
- `Double2DoubleFunction radialCurve`  
  _final_
- `double radialDistance`

#### Methods / Constructors

- **ctor** `applyAsDouble(radialDistance)`
- **method** `public CylinderDensity(@Nonnull Double2DoubleFunction radialCurve, @Nonnull Double2DoubleFunction axialCurve)`
- **ctor** `distance(context.position.x, context.position.z, 0.0D, 0.0D)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_

