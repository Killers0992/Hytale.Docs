# builtin/hytalegenerator/assets/materialproviders/FieldFunctionMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/FieldFunctionMaterialProviderAsset.java`

## Types

### class `FieldFunctionMaterialProviderAsset`

```java
public class FieldFunctionMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BuilderCodec<FieldFunctionMaterialProviderAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `FieldFunctionMaterialProvider.FieldDelimiter<Material> delimiter`
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `ArrayList<FieldFunctionMaterialProvider.FieldDelimiter<Material>> delimitersList`
- `DensityAsset densityAsset`  
  _private_
- `double from`  
  _private_
- `Density functionTree`
- `String id`  
  _private_
- `MaterialProvider<Material> materialProvider`
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `double to`  
  _private_

#### Methods / Constructors

- **ctor** `add(delimiter)`
- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **ctor** `build(argument)`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `cleanUp()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantDensityAsset()`
- **method** `new ConstantMaterialProviderAsset()`
- **ctor** `FieldDelimiter(materialProvider, delimiterAsset.from, delimiterAsset.to)`
- **method** `new FieldFunctionMaterialProvider(functionTree, delimitersList)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noMaterialProvider()`

### class `DelimiterAsset`

```java
static class DelimiterAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, DelimiterAsset>> /* */
```

#### Fields

- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `double from`  
  _private_
- `String id`  
  _private_
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `double to`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantMaterialProviderAsset()`
- **method** `String getId()`  
  _public_

