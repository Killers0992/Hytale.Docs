# builtin/hytalegenerator/assets/materialproviders/TerrainDensityMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/TerrainDensityMaterialProviderAsset.java`

## Types

### class `TerrainDensityMaterialProviderAsset`

```java
public class TerrainDensityMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BuilderCodec<TerrainDensityMaterialProviderAsset> CODEC`  
  _final_
- `DelimiterAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `TerrainDensityMaterialProvider.FieldDelimiter<Material> delimiter`
- `DelimiterAsset[] delimiterAssets`  
  _private_
- `ArrayList<TerrainDensityMaterialProvider.FieldDelimiter<Material>> delimitersList`
- `double from`  
  _private_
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
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantMaterialProviderAsset()`
- **ctor** `FieldDelimiter(materialProvider, delimiterAsset.from, delimiterAsset.to)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **ctor** `for(DelimiterAsset delimiterAsset : this.delimiterAssets)`
- **method** `String getId()`  
  _public_
- **ctor** `noMaterialProvider()`
- **method** `new TerrainDensityMaterialProvider(delimitersList)`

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

