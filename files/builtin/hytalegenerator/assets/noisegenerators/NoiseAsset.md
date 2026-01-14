# builtin/hytalegenerator/assets/noisegenerators/NoiseAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/noisegenerators/NoiseAsset.java`

## Types

### class `NoiseAsset`

```java
abstract class NoiseAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, NoiseAsset>>
```

#### Fields

- `BuilderCodec<NoiseAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `NoiseAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `NoiseField build(@Nonnull SeedBox paramSeedBox)`  
  _abstract_
- **method** `String getId()`  
  _public_

