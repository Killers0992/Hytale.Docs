# server/core/asset/type/item/config/ItemToolSpec.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/item/config/ItemToolSpec.java`

## Types

### class `ItemToolSpec`

```java
public class ItemToolSpec implements JsonAssetWithMap<String, DefaultAssetMap<String, ItemToolSpec>>, NetworkSerializable<ItemToolSpec> /* */
```

#### Fields

- `ItemToolSpec>> ASSET_STORE`
- `return ASSET_STORE`
- `ItemToolSpec cached`
- `return cached`
- `SoftReference<ItemToolSpec> cachedPacket`  
  _private_
- `ItemToolSpec> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String gatherType`  
  _protected_
- `String hitSoundLayerId`  
  _protected_
- `int hitSoundLayerIndex`  
  _transient_
- `boolean incorrect`  
  _protected_
- `ItemToolSpec packet`
- `return packet`
- `float power`  
  _protected_
- `int quality`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ItemToolSpec> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemToolSpec>> getAssetStore()`
- **ctor** `getAssetStore(ItemToolSpec.class)`
- **method** `String getGatherType()`  
  _public_
- **method** `int getHitSoundLayerIndex()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.hitSoundLayerId)`
- **method** `float getPower()`  
  _public_
- **method** `int getQuality()`  
  _public_
- **ctor** `if(this.hitSoundLayerId != null)`
- **method** `boolean isIncorrect()`  
  _public_
- **method** `public ItemToolSpec(String gatherType, float power, int quality)`
- **method** `new ItemToolSpec()`
- **method** `protected ItemToolSpec()`
- **method** `void processConfig()`  
  _protected_
- **method** `ItemToolSpec toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

