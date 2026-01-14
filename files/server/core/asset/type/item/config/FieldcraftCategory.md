# server/core/asset/type/item/config/FieldcraftCategory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/FieldcraftCategory.java`

## Types

### class `FieldcraftCategory`

```java
public class FieldcraftCategory implements JsonAssetWithMap<String, DefaultAssetMap<String, FieldcraftCategory>>, NetworkSerializable<ItemCategory> /* */
```

#### Fields

- `FieldcraftCategory> ASSET_MAP`
- `return ASSET_MAP`
- `ItemCategory cached`
- `return cached`
- `SoftReference<ItemCategory> cachedPacket`  
  _private_
- `FieldcraftCategory> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `String name`  
  _protected_
- `int order`  
  _protected_
- `ItemCategory packet`
- `return packet`

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `FieldcraftCategory> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `new ItemCategory()`
- **method** `ItemCategory toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

