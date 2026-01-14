# builtin/hytalegenerator/density/nodes/FastGradientWarpDensity.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/density/nodes/FastGradientWarpDensity.java`

## Types

### class `FastGradientWarpDensity`

```java
public class FastGradientWarpDensity extends Density /* */
```

#### Fields

- `Density.Context childContext`
- `double HALF_PI`  
  _final_
- `Density input`  
  _private_
- `FastNoiseLite.Vector3 warpedPosition`
- `FastNoiseLite warper`  
  _final_
- `double warpScale`  
  _final_

#### Methods / Constructors

- **ctor** `Context(context)`
- **ctor** `DomainWarpFractalProgressive(warpedPosition)`
- **method** `public FastGradientWarpDensity(@Nonnull Density input, float warpLacunarity, float warpPersistence, int warpOctaves, float warpScale, float warpFactor, int seed)`
- **method** `new FastNoiseLite()`
- **ctor** `if(warpOctaves < 0.0D)`
- **ctor** `if(inputs.length == 1)`
- **method** `new IllegalArgumentException()`
- **method** `double process(@Nonnull Density.Context context)`  
  _public_
- **ctor** `process(childContext)`
- **ctor** `setDomainWarpAmp(warpFactor)`
- **ctor** `setDomainWarpFreq(warpScale)`
- **ctor** `setDomainWarpType(FastNoiseLite.DomainWarpType.OpenSimplex2)`
- **ctor** `SetFractalGain(warpPersistence)`
- **ctor** `SetFractalLacunarity(warpLacunarity)`
- **ctor** `setFractalOctaves(warpOctaves)`
- **method** `void setInputs(@Nonnull Density[] inputs)`  
  _public_
- **ctor** `setSeed(seed)`
- **ctor** `Vector3(context.position.x, context.position.y, context.position.z)`
- **method** `new Vector3d(warpedPosition.x, warpedPosition.y, warpedPosition.z)`

