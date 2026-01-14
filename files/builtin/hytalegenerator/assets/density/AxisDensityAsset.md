# builtin/hytalegenerator/assets/density/AxisDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/AxisDensityAsset.java`

## Types

### class `AxisDensityAsset`

```java
public class AxisDensityAsset extends DensityAsset /* */
```

#### Fields

- `Vector3d axis`  
  _private_
- `BuilderCodec<AxisDensityAsset> CODEC`  
  _final_
- `CurveAsset distanceCurveAsset`  
  _private_
- `boolean isAnchored`  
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
- **ctor** `fail("Axis can't be a zero vector.")`
- **method** `new Vector3d(0.0D, 1.0D, 0.0D)`

