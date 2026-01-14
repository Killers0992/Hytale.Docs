# builtin/hytalegenerator/assets/props/DensityPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/DensityPropAsset.java`

## Types

### class `DensityPropAsset`

```java
public class DensityPropAsset extends PropAsset /* */
```

#### Fields

- `BuilderCodec<DensityPropAsset> CODEC`  
  _final_
- `DensityAsset densityAsset`  
  _private_
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `PatternAsset patternAsset`  
  _private_
- `BlockMask placementMask`
- `BlockMaskAsset placementMaskAsset`  
  _private_
- `Vector3i range`  
  _private_
- `ScannerAsset scannerAsset`  
  _private_

#### Methods / Constructors

- **method** `new BlockMaskAsset()`
- **ctor** `build()`
- **method** `Prop build(@Nonnull PropAsset.Argument argument)`  
  _public_
- **ctor** `build(argument.materialCache)`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `new ConstantDensityAsset()`
- **method** `new ConstantMaterialProviderAsset()`
- **method** `new ConstantPatternAsset()`
- **ctor** `fail("Range has a value smaller than 0")`
- **ctor** `if(this.scannerAsset == null || this.patternAsset == null || this.densityAsset == null || this.materialProviderAsset == null)`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `new OriginScannerAsset()`
- **method** `new Vector3i()`

