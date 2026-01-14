# builtin/hytalegenerator/vectorproviders/DensityGradientVectorProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/vectorproviders/DensityGradientVectorProvider.java`

## Types

### class `DensityGradientVectorProvider`

```java
public class DensityGradientVectorProvider extends VectorProvider
```

#### Fields

- `Density.Context childContext`
- `double deltaX`
- `double deltaY`
- `double deltaZ`
- `Density density`  
  _final_
- `double maxX`
- `double maxY`
- `double maxZ`
- `double sampleDistance`  
  _final_
- `double valueAtOrigin`

#### Methods / Constructors

- **ctor** `Context(context)`
- **method** `public DensityGradientVectorProvider(@Nonnull Density density, double sampleDistance)`
- **ctor** `max(0.0D, sampleDistance)`
- **method** `Vector3d process(@Nonnull VectorProvider.Context context)`  
  _public_
- **method** `new Vector3d(maxX, context.position.y, context.position.z)`
- **method** `new Vector3d(context.position.x, maxY, context.position.z)`
- **method** `new Vector3d(context.position.x, context.position.y, maxZ)`
- **method** `new Vector3d(deltaX, deltaY, deltaZ)`

