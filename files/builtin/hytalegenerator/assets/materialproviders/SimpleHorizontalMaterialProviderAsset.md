# builtin/hytalegenerator/assets/materialproviders/SimpleHorizontalMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/SimpleHorizontalMaterialProviderAsset.java`

## Types

### class `SimpleHorizontalMaterialProviderAsset`

```java
public class SimpleHorizontalMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BiDouble2DoubleFunction baseHeight`
- `BiDouble2DoubleFunction baseHeight`
- `String bottomBaseHeightName`  
  _private_
- `BiDouble2DoubleFunction bottomFunction`
- `BaseHeightReference bottomHeightDataLayer`
- `int bottomY`  
  _private_
- `BuilderCodec<SimpleHorizontalMaterialProviderAsset> CODEC`  
  _final_
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `String topBaseHeightName`  
  _private_
- `BiDouble2DoubleFunction topFunction`
- `BaseHeightReference topHeightDataLayer`
- `int topY`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantMaterialProviderAsset()`
- **ctor** `getHeightFunction()`
- **ctor** `getHeightFunction()`
- **ctor** `getLayerWithName(this.topBaseHeightName, BaseHeightReference.class)`
- **ctor** `getLayerWithName(this.bottomBaseHeightName, BaseHeightReference.class)`
- **ctor** `if(topHeightDataLayer != null)`
- **ctor** `if(bottomHeightDataLayer != null)`
- **ctor** `log("Couldn't find height data layer with name \"" + this.topBaseHeightName + "\", using a zero-constant Density node.")`
- **ctor** `log("Couldn't find height data layer with name \"" + this.bottomBaseHeightName + "\", using a zero-constant Density node.")`
- **ctor** `noMaterialProvider()`
- **ctor** `requireNonNull(topFunction)`
- **ctor** `requireNonNull(bottomFunction)`

