# builtin/hytalegenerator/assets/density/EllipsoidDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/EllipsoidDensityAsset.java`

## Types

### class `EllipsoidDensityAsset`

```java
public class EllipsoidDensityAsset extends DensityAsset /* */
```

#### Fields

- `BuilderCodec<EllipsoidDensityAsset> CODEC`  
  _final_
- `CurveAsset densityCurveAsset`  
  _private_
- `Vector3d newYAxis`  
  _private_
- `ScaleDensity scale`
- `Vector3d scaleVector`  
  _private_
- `DistanceDensity sphere`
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

