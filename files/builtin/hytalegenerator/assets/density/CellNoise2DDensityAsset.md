# builtin/hytalegenerator/assets/density/CellNoise2DDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/CellNoise2DDensityAsset.java`

## Types

### class `CellNoise2DDensityAsset`

```java
public class CellNoise2DDensityAsset extends DensityAsset
```

#### Fields

- `FastNoiseLite.CellularReturnType cellType`  
  _private_
- `SeedBox childSeed`
- `BuilderCodec<CellNoise2DDensityAsset> CODEC`  
  _final_
- `double jitter`  
  _private_
- `MultiCacheDensity multiCacheDensity`
- `CellNoiseField noise`
- `Noise2dDensity noiseDensity`
- `int octaves`  
  _private_
- `double scaleX`  
  _private_
- `double scaleZ`  
  _private_
- `String seedKey`  
  _private_
- `Set<String> validCellTypes`  
  _static_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `child(this.seedKey)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`

