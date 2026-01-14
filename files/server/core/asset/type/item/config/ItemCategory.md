# server/core/asset/type/item/config/ItemCategory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemCategory.java`

## Types

### class `ItemCategory`

```java
public class ItemCategory implements JsonAssetWithMap<String, DefaultAssetMap<String, ItemCategory>>, NetworkSerializable<ItemCategory> /* */
```

#### Fields

- `ItemCategory>> ASSET_STORE`
- `return ASSET_STORE`
- `ItemCategory cached`
- `return cached`
- `SoftReference<ItemCategory> cachedPacket`  
  _private_
- `ItemCategory[] children`  
  _protected_
- `ItemCategory> CODEC`
- `ItemCategory> CODEC_BUILDER`
- `AssetExtraInfo.Data data`  
  _protected_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `ItemGridInfoDisplayMode infoDisplayMode`  
  _protected_
- `String name`  
  _protected_
- `int order`  
  _protected_
- `ItemCategory packet`
- `return packet`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ItemCategory> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemCategory>> getAssetStore()`
- **ctor** `getAssetStore(ItemCategory.class)`
- **method** `ItemCategory[] getChildren()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `ItemGridInfoDisplayMode getInfoDisplayMode()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `int getOrder()`  
  _public_
- **ctor** `if(this.children != null && this.children.length > 0)`
- **method** `public ItemCategory(String id, String name, String icon, ItemGridInfoDisplayMode infoDisplayMode, ItemCategory[] children)`
- **method** `new ItemCategory()`
- **method** `protected ItemCategory()`
- **method** `ItemCategory toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

