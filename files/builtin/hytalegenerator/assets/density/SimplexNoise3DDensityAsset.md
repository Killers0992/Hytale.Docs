# builtin/hytalegenerator/assets/density/SimplexNoise3DDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/SimplexNoise3DDensityAsset.java`

## Types

### class `SimplexNoise3DDensityAsset`

```java
public class SimplexNoise3DDensityAsset extends DensityAsset /* */
```

#### Fields

- `SeedBox childSeed`
- `BuilderCodec<SimplexNoise3DDensityAsset> CODEC`  
  _final_
- `double lacunarity`  
  _private_
- `SimplexNoiseField noise`
- `int octaves`  
  _private_
- `double persistence`  
  _private_
- `double scaleXZ`  
  _private_
- `double scaleY`  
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

