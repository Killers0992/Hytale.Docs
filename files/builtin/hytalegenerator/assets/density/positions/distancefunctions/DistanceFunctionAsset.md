# builtin/hytalegenerator/assets/density/positions/distancefunctions/DistanceFunctionAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/density/positions/distancefunctions/DistanceFunctionAsset.java`

## Types

### class `DistanceFunctionAsset`

```java
abstract class DistanceFunctionAsset implements JsonAssetWithMap<String, DefaultAssetMap<String, DistanceFunctionAsset>>
```

#### Fields

- `BuilderCodec<DistanceFunctionAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `DistanceFunctionAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `DistanceFunction build(@Nonnull SeedBox paramSeedBox, double paramDouble)`  
  _abstract_
- **method** `String getId()`  
  _public_

