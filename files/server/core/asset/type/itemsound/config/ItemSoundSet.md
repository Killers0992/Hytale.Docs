# server/core/asset/type/itemsound/config/ItemSoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/itemsound/config/ItemSoundSet.java`

## Types

### class `ItemSoundSet`

```java
public class ItemSoundSet implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ItemSoundSet>>, NetworkSerializable<ItemSoundSet> /* */
```

#### Fields

- `ItemSoundSet>> ASSET_STORE`
- `return ASSET_STORE`
- `ItemSoundSet cached`
- `return cached`
- `SoftReference<ItemSoundSet> cachedPacket`  
  _private_
- `ItemSoundSet> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `ItemSoundSet packet`
- `return packet`
- `String> soundEventIds`
- `Object2IntMap<ItemSoundEvent> soundEventIndices`  
  _transient_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `get()`
- **method** `ItemSoundSet> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemSoundSet>> getAssetStore()`
- **ctor** `getAssetStore(ItemSoundSet.class)`
- **method** `String getId()`  
  _public_
- **method** `String> getSoundEventIds()`
- **method** `Object2IntMap<ItemSoundEvent> getSoundEventIndices()`  
  _public_
- **method** `public ItemSoundSet(String id, Map<ItemSoundEvent, String> soundEventIds)`
- **method** `public ItemSoundSet(String id)`
- **method** `new ItemSoundSet()`
- **method** `protected ItemSoundSet()`
- **method** `new Object2IntOpenHashMap()`
- **method** `void processConfig()`  
  _protected_
- **method** `ItemSoundSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

