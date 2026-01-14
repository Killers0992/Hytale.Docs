# builtin/hytalegenerator/assets/pointgenerators/PointGeneratorAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/pointgenerators/PointGeneratorAsset.java`

## Types

### class `PointGeneratorAsset`

```java
abstract class PointGeneratorAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, PointGeneratorAsset>>
```

#### Fields

- `BuilderCodec<PointGeneratorAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `PointGeneratorAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `PointGeneratorAsset[] EMPTY_INPUTS`  
  _final_
- `PointGeneratorAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_
- `PointGeneratorAsset[] inputs`  
  _private_
- `boolean skip`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `PointProvider build(@Nonnull SeedBox paramSeedBox)`  
  _abstract_
- **ctor** `fine("Registered imported position provider asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `PointGeneratorAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **method** `PointGeneratorAsset[] inputs()`  
  _public_
- **ctor** `put(asset.exportName, asset)`
- **method** `boolean skip()`  
  _public_

