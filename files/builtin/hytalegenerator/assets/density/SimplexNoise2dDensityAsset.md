# builtin/hytalegenerator/assets/density/SimplexNoise2dDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/SimplexNoise2dDensityAsset.java`

## Types

### class `SimplexNoise2dDensityAsset`

```java
public class SimplexNoise2dDensityAsset extends DensityAsset /* */
```

#### Fields

- `SeedBox childSeed`
- `BuilderCodec<SimplexNoise2dDensityAsset> CODEC`  
  _final_
- `double lacunarity`  
  _private_
- `MultiCacheDensity multiCacheDensity`
- `SimplexNoiseField noise`
- `Noise2dDensity noiseDensity`
- `int octaves`  
  _private_
- `double persistence`  
  _private_
- `double scale`  
  _private_
- `String seedKey`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **ctor** `child(this.seedKey)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`

