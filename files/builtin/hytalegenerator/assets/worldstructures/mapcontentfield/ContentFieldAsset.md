# builtin/hytalegenerator/assets/worldstructures/mapcontentfield/ContentFieldAsset.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/assets/worldstructures/mapcontentfield/ContentFieldAsset.java`

## Types

### class `ContentFieldAsset`

```java
abstract class ContentFieldAsset implements Cleanable, JsonAssetWithMap<String, DefaultAssetMap<String, ContentFieldAsset>>
```

#### Fields

- `BuilderCodec<ContentFieldAsset> ABSTRACT_CODEC`  
  _final_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `ContentFieldAsset> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _private_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `void cleanUp()`  
  _public_
- **method** `String getId()`  
  _public_

