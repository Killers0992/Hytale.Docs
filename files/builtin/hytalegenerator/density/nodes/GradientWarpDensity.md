# builtin/hytalegenerator/density/nodes/GradientWarpDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/GradientWarpDensity.java`

## Types

### class `GradientWarpDensity`

```java
public class GradientWarpDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `double deltaX`
- `double deltaY`
- `double deltaZ`
- `Vector3d gradient`
- `double HALF_PI`  
  _final_
- `Density input`  
  _private_
- `double maxX`
- `double maxY`
- `double maxZ`
- `double slopeRange`  
  _final_
- `double valueAtOrigin`
- `double warpFactor`  
  _final_
- `Density warpInput`  
  _private_

#### Methods / Constructors

- **ctor** `add(context.position.x, context.position.y, context.position.z)`
- **ctor** `Context(context)`
- **method** `public GradientWarpDensity(@Nonnull Density input, @Nonnull Density warpInput, double slopeRange, double warpFactor)`
- **ctor** `if(slopeRange <= 0.0D)`
- **ctor** `if(this.warpInput == null)`
- **method** `new IllegalArgumentException()`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(childContext)`
- **ctor** `scale(1.0D / this.slopeRange)`
- **ctor** `scale(this.warpFactor)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **method** `new Vector3d(maxX, context.position.y, context.position.z)`
- **method** `new Vector3d(context.position.x, maxY, context.position.z)`
- **method** `new Vector3d(context.position.x, context.position.z, maxZ)`
- **method** `new Vector3d(deltaX, deltaY, deltaZ)`

