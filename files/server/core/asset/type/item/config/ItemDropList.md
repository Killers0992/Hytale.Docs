# server/core/asset/type/item/config/ItemDropList.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemDropList.java`

## Types

### class `ItemDropList`

```java
public class ItemDropList implements JsonAssetWithMap<String, DefaultAssetMap<String, ItemDropList>> /* */
```

#### Fields

- `List<ItemDrop> allDrops`
- `ItemDropList>> ASSET_STORE`
- `return ASSET_STORE`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `ItemDropList> CODEC`
- `ItemDropContainer container`
- `ItemDropContainer container`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `fail("Container must have something to drop!")`
- **method** `ItemDropList> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemDropList>> getAssetStore()`
- **ctor** `getAssetStore(ItemDropList.class)`
- **ctor** `getContainer()`
- **method** `ItemDropContainer getContainer()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `public ItemDropList(String id, ItemDropContainer container)`
- **method** `protected ItemDropList()`
- **method** `String toString()`  
  _public_

