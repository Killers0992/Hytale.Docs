# builtin/tagset/config/NPCGroup.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/tagset/config/NPCGroup.java`

## Types

### class `NPCGroup`

```java
public class NPCGroup implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, NPCGroup>>, TagSet /* */
```

#### Fields

- `NPCGroup>> ASSET_STORE`
- `return ASSET_STORE`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `NPCGroup> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String[] excludedGroupTags`  
  _protected_
- `String[] excludedRoles`  
  _protected_
- `String id`  
  _protected_
- `String[] includedGroupTags`  
  _protected_
- `String[] includedRoles`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `NPCGroup> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `NPCGroup>> getAssetStore()`
- **ctor** `getAssetStore(NPCGroup.class)`
- **method** `String[] getExcludedTags()`  
  _public_
- **method** `String[] getExcludedTagSets()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String[] getIncludedTags()`  
  _public_
- **method** `String[] getIncludedTagSets()`  
  _public_
- **method** `public NPCGroup(String id)`
- **method** `protected NPCGroup()`

