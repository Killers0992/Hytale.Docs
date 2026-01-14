# builtin/hytalegenerator/assets/density/CellNoise3DDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/CellNoise3DDensityAsset.java`

## Types

### class `CellNoise3DDensityAsset`

```java
public class CellNoise3DDensityAsset extends DensityAsset /* */
```

#### Fields

- `FastNoiseLite.CellularReturnType cellType`  
  _private_
- `SeedBox childSeed`
- `BuilderCodec<CellNoise3DDensityAsset> CODEC`  
  _final_
- `double jitter`  
  _private_
- `CellNoiseField noise`
- `int octaves`  
  _private_
- `double scaleX`  
  _private_
- `double scaleY`  
  _private_
- `double scaleZ`  
  _private_
- `String seedKey`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **ctor** `child(this.seedKey)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`

