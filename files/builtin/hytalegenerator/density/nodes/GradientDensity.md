# builtin/hytalegenerator/density/nodes/GradientDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/GradientDensity.java`

## Types

### class `GradientDensity`

```java
public class GradientDensity extends Density /* */
```

#### Fields

- `Vector3d axis`  
  _final_
- `Density.Context childContext`
- `double deltaX`
- `double deltaY`
- `double deltaZ`
- `double HALF_PI`  
  _final_
- `Density input`  
  _private_
- `double maxX`
- `double maxY`
- `double maxZ`
- `double slopeAngle`
- `return slopeAngle`
- `Vector3d slopeDirection`
- `double slopeRange`  
  _final_
- `double valueAtOrigin`

#### Methods / Constructors

- **ctor** `angle(this.axis, slopeDirection)`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **method** `public GradientDensity(@Nonnull Density input, double slopeRange, @Nonnull Vector3d axis)`
- **ctor** `if(slopeRange <= 0.0D)`
- **ctor** `if(slopeAngle > 1.5707963267948966D)`
- **method** `new IllegalArgumentException()`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d(maxX, context.position.y, context.position.z)`
- **method** `new Vector3d(context.position.x, maxY, context.position.z)`
- **method** `new Vector3d(context.position.x, context.position.y, maxZ)`
- **method** `new Vector3d(deltaX, deltaY, deltaZ)`

