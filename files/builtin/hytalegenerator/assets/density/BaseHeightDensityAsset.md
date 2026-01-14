# builtin/hytalegenerator/assets/density/BaseHeightDensityAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/BaseHeightDensityAsset.java`

## Types

### class `BaseHeightDensityAsset`

```java
public class BaseHeightDensityAsset extends DensityAsset /* */
```

#### Fields

- `String baseHeightName`  
  _private_
- `BuilderCodec<BaseHeightDensityAsset> CODEC`  
  _final_
- `BaseHeightReference heightDataLayer`
- `boolean isDistance`  
  _private_
- `BiDouble2DoubleFunction yFunction`

#### Methods / Constructors

- **method** `new BaseHeightDensity(yFunction, this.isDistance)`
- **ctor** `build()`
- **method** `Density build(@Nonnull DensityAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUpInputs()`
- **method** `new ConstantValueDensity(0.0D)`
- **method** `new ConstantValueDensity(0.0D)`
- **ctor** `getHeightFunction()`
- **ctor** `getLayerWithName(this.baseHeightName, BaseHeightReference.class)`
- **ctor** `if(heightDataLayer == null)`
- **ctor** `log("Couldn't find height data layer with name \"" + this.baseHeightName + "\", using a zero-constant Density node.")`

