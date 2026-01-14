# builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/ConditionAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/materialproviders/spaceanddepth/conditionassets/ConditionAsset.java`

## Types

### class `ConditionAsset`

```java
abstract class ConditionAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ConditionAsset>>
```

#### Fields

- `BuilderCodec<ConditionAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `ConditionAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `ConditionAsset[] EMPTY_INPUTS`  
  _final_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `SpaceAndDepthMaterialProvider.Condition build()`  
  _abstract_
- **method** `String getId()`  
  _public_

