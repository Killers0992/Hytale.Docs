# builtin/hytalegenerator/density/nodes/VectorWarpDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/VectorWarpDensity.java`

## Types

### class `VectorWarpDensity`

```java
public class VectorWarpDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `Density input`  
  _private_
- `Vector3d samplePoint`
- `double warp`
- `double warpFactor`  
  _final_
- `Density warpInput`  
  _private_
- `Vector3d warpVector`  
  _final_

#### Methods / Constructors

- **ctor** `add(context.position)`
- **ctor** `clone()`
- **ctor** `Context(context)`
- **ctor** `if(this.warpInput == null)`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(context)`
- **ctor** `process(context)`
- **ctor** `process(childContext)`
- **ctor** `scale(warp)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `setLength(1.0D)`
- **method** `public VectorWarpDensity(@Nonnull Density input, @Nonnull Density warpInput, double warpFactor, @Nonnull Vector3d warpVector)`

