# builtin/hytalegenerator/assets/curves/CurveAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/curves/CurveAsset.java`

## Types

### class `CurveAsset`

```java
abstract class CurveAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, CurveAsset>>, Cleanable
```

#### Fields

- `BuilderCodec<CurveAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `CurveAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `CurveAsset[] EMPTY_INPUTS`  
  _final_
- `CurveAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `Double2DoubleFunction build()`  
  _abstract_
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `CurveAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `put(asset.exportName, asset)`
- **ctor** `warning("Duplicate export name for asset: " + asset.exportName)`

