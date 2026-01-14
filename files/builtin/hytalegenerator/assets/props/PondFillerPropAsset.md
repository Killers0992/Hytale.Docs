# builtin/hytalegenerator/assets/props/PondFillerPropAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/props/PondFillerPropAsset.java`

## Types

### class `PondFillerPropAsset`

```java
public class PondFillerPropAsset extends PropAsset /* */
```

#### Fields

- `Vector3i boundingMax`  
  _private_
- `Vector3i boundingMin`  
  _private_
- `BuilderCodec<PondFillerPropAsset> CODEC`  
  _final_
- `MaterialProviderAsset fluidMaterialProviderAsset`  
  _private_
- `MaterialProvider<Material> materialProvider`
- `Pattern pattern`
- `PatternAsset patternAsset`  
  _private_
- `PondFillerProp prop`
- `Scanner scanner`
- `ScannerAsset scannerAsset`  
  _private_
- `MaterialSet solidSet`
- `MaterialSetAsset solidSetAsset`  
  _private_

#### Methods / Constructors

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
- **method** `new ConstantMaterialProviderAsset()`
- **method** `new ConstantPatternAsset()`
- **ctor** `if(this.scannerAsset == null || this.patternAsset == null || this.fluidMaterialProviderAsset == null || this.solidSetAsset == null)`
- **method** `new MaterialSetAsset()`
- **ctor** `noProp()`
- **ctor** `noProp()`
- **method** `new OriginScannerAsset()`
- **method** `new PondFillerProp(this.boundingMin, this.boundingMax, solidSet, materialProvider, scanner, pattern)`
- **method** `new Vector3i(-10, -10, -10)`
- **method** `new Vector3i(10, 10, 10)`

