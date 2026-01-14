# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/layerassets/LayerAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/layerassets/LayerAsset.java`

## Types

### class `LayerAsset`

```java
abstract class LayerAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, LayerAsset>>
```

#### Fields

- `BuilderCodec<LayerAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `LayerAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `LayerAsset[] EMPTY_INPUTS`  
  _final_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `SpaceAndDepthMaterialProvider.Layer<Material> build(@Nonnull MaterialProviderAsset.Argument paramArgument)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **method** `String getId()`  
  _public_

