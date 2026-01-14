# server/core/asset/type/item/config/ResourceType.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ResourceType.java`

## Types

### class `ResourceType`

```java
public class ResourceType implements JsonAssetWithMap<String, DefaultAssetMap<String, ResourceType>>, NetworkSerializable<ResourceType> /* */
```

#### Fields

- `ResourceType>> ASSET_STORE`
- `return ASSET_STORE`
- `ResourceType cached`
- `return cached`
- `SoftReference<ResourceType> cachedPacket`  
  _private_
- `ResourceType> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String description`  
  _protected_
- `String icon`  
  _protected_
- `String id`  
  _protected_
- `String name`  
  _protected_
- `ResourceType packet`
- `return packet`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ResourceType> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ResourceType>> getAssetStore()`
- **ctor** `getAssetStore(ResourceType.class)`
- **method** `String getDescription()`  
  _public_
- **method** `String getIcon()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `public ResourceType(String id, String name, String description, String icon)`
- **method** `protected ResourceType()`
- **method** `new ResourceType(this.id, this.icon)`
- **method** `ResourceType toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

