# server/core/asset/type/tagpattern/config/TagPattern.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/tagpattern/config/TagPattern.java`

## Types

### class `TagPattern`

```java
abstract class TagPattern implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, TagPattern>>, NetworkSerializable<TagPattern>
```

#### Fields

- `TagPattern>> ASSET_STORE`
- `return ASSET_STORE`
- `BuilderCodec<TagPattern> BASE_CODEC`  
  _final_
- `SoftReference<TagPattern> cachedPacket`  
  _protected_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `TagPattern> CODEC`
- `AssetExtraInfo.Data data`  
  _private_
- `String id`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `TagPattern> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `TagPattern>> getAssetStore()`
- **ctor** `getAssetStore(TagPattern.class)`
- **method** `String getId()`  
  _public_
- **method** `boolean test(Int2ObjectMap<IntSet> paramInt2ObjectMap)`  
  _abstract_
- **method** `String toString()`  
  _public_

