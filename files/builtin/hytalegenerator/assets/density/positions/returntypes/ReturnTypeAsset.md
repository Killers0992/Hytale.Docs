# builtin/hytalegenerator/assets/density/positions/returntypes/ReturnTypeAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/positions/returntypes/ReturnTypeAsset.java`

## Types

### class `ReturnTypeAsset`

```java
abstract class ReturnTypeAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, ReturnTypeAsset>>
```

#### Fields

- `BuilderCodec<ReturnTypeAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `ReturnTypeAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `ReturnTypeAsset[] EMPTY_INPUTS`  
  _final_
- `ReturnTypeAsset> exportedNodes`
- `String exportName`  
  _private_
- `String id`  
  _private_
- `return true`

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `ReturnType build(@Nonnull SeedBox paramSeedBox, @Nonnull ReferenceBundle paramReferenceBundle, @Nonnull WorkerIndexer paramWorkerIndexer)`  
  _abstract_
- **method** `void cleanUp()`  
  _public_
- **ctor** `fine("Registered imported node asset with name '" + asset.exportName + "' with asset id '" + asset.id)`
- **ctor** `get(name)`
- **method** `ReturnTypeAsset getExportedAsset(@Nonnull String name)`  
  _static_
- **method** `String getId()`  
  _public_
- **ctor** `put(asset.exportName, asset)`
- **ctor** `put(name, node)`
- **method** `boolean registerExportedNode(@Nonnull String name, @Nonnull ReturnTypeAsset node)`  
  _static_

