# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/SpaceAndDepthMaterialProviderAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/SpaceAndDepthMaterialProviderAsset.java`

## Types

### class `SpaceAndDepthMaterialProviderAsset`

```java
public class SpaceAndDepthMaterialProviderAsset extends MaterialProviderAsset /* */
```

#### Fields

- `BuilderCodec<SpaceAndDepthMaterialProviderAsset> CODEC`  
  _final_
- `SpaceAndDepthMaterialProvider.Condition condition`
- `ConditionAsset conditionAsset`  
  _private_
- `LayerAsset[] layerAssets`  
  _private_
- `SpaceAndDepthMaterialProvider.LayerContextType layerContext`  
  _private_
- `ArrayList<SpaceAndDepthMaterialProvider.Layer<Material>> layerList`
- `int maxDistance`  
  _private_

#### Methods / Constructors

- **method** `new AlwaysTrueConditionAsset()`
- **ctor** `build()`
- **method** `MaterialProvider<Material> build(@Nonnull MaterialProviderAsset.Argument argument)`  
  _public_
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **ctor** `cleanUp()`
- **ctor** `for(LayerAsset asset : this.layerAssets)`
- **ctor** `noMaterialProvider()`
- **method** `new SpaceAndDepthMaterialProvider(this.layerContext, layerList, condition, this.maxDistance)`

