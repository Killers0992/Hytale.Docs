# server/core/asset/type/blockset/config/BlockSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blockset/config/BlockSet.java`

## Types

### class `BlockSet`

```java
public class BlockSet implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, BlockSet>>, NetworkSerializable<BlockSet> /* */
```

#### Fields

- `IntSet allBlocks`
- `BlockSet>> ASSET_STORE`
- `return ASSET_STORE`
- `BlockSet> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String[] excludeBlockGroups`  
  _protected_
- `String[] excludeBlockTypes`  
  _protected_
- `String[][] excludeCategories`  
  _protected_
- `String[] excludeHitboxTypes`  
  _protected_
- `String id`  
  _protected_
- `boolean includeAll`  
  _protected_
- `String[] includeBlockGroups`  
  _protected_
- `String[] includeBlockTypes`  
  _protected_
- `String[][] includeCategories`  
  _protected_
- `String[] includeHitboxTypes`  
  _protected_
- `int index`
- `BlockSet packet`
- `return packet`
- `String parent`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `public BlockSet(String id)`
- **method** `public BlockSet(String id, String parent, boolean includeAll, String[] includeBlockTypes, String[] excludeBlockTypes, String[] includeBlockGroups, String[] excludeBlockGroups, String[] includeHitboxTypes, String[] excludeHitboxTypes, String[][] includeCategories, String[][] excludeCategories)`
- **method** `protected BlockSet()`
- **method** `new BlockSet()`
- **ctor** `build()`
- **ctor** `get(index)`
- **method** `BlockSet> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockSet>> getAssetStore()`
- **ctor** `getAssetStore(BlockSet.class)`
- **method** `String[] getExcludeBlockGroups()`  
  _public_
- **method** `String[] getExcludeBlockTypes()`  
  _public_
- **method** `String[][] getExcludeCategories()`  
  _public_
- **method** `String[] getExcludeHitboxTypes()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String[] getIncludeBlockGroups()`  
  _public_
- **method** `String[] getIncludeBlockTypes()`  
  _public_
- **method** `String[][] getIncludeCategories()`  
  _public_
- **method** `String[] getIncludeHitboxTypes()`  
  _public_
- **ctor** `getIndex(this.id)`
- **method** `String getParent()`  
  _public_
- **method** `boolean isIncludeAll()`  
  _public_
- **ctor** `toIntArray()`
- **method** `BlockSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

