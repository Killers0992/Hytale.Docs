# builtin/hytalegenerator/assets/density/CuboidDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/CuboidDensityAsset.java`

## Types

### class `CuboidDensityAsset`

```java
public class CuboidDensityAsset extends DensityAsset /* */
```

#### Fields

- `BuilderCodec<CuboidDensityAsset> CODEC`  
  _final_
- `CubeDensity cube`
- `CurveAsset densityCurveAsset`  
  _private_
- `Vector3d newYAxis`  
  _private_
- `ScaleDensity scale`
- `Vector3d scaleVector`  
  _private_
- `double spinAngle`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUpInputs()`
- **method** `new ConstantCurveAsset()`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `fail("scale vector contains 0.0")`
- **method** `new Vector3d(1.0D, 1.0D, 1.0D)`
- **method** `new Vector3d(0.0D, 1.0D, 0.0D)`

