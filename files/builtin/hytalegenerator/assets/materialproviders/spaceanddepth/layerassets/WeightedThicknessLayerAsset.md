# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/layerassets/WeightedThicknessLayerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/layerassets/WeightedThicknessLayerAsset.java`

## Types

### class `WeightedThicknessLayerAsset`

```java
public class WeightedThicknessLayerAsset extends LayerAsset /* */
```

#### Fields

- `BuilderCodec<WeightedThicknessLayerAsset> CODEC`  
  _final_
- `WeightedThicknessAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `MaterialProviderAsset materialProviderAsset`  
  _private_
- `WeightedMap<Integer> pool`
- `WeightedThicknessAsset[] possibleThicknessAssets`  
  _private_
- `String seed`  
  _private_
- `int thickness`  
  _private_
- `double weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `SpaceAndDepthMaterialProvider.Layer<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **method** `new ConstantMaterialProviderAsset()`
- **ctor** `for(WeightedThicknessAsset asset : this.possibleThicknessAssets)`
- **method** `String getId()`  
  _public_
- **method** `new WeightedMap()`

### class `WeightedThicknessAsset`

```java
static class WeightedThicknessAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, WeightedThicknessAsset>> /* */
```

#### Fields

- `WeightedThicknessAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_
- `int thickness`  
  _private_
- `double weight`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `String getId()`  
  _public_

