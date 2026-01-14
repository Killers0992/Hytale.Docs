# server/core/asset/type/soundset/config/SoundSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/soundset/config/SoundSet.java`

## Types

### class `SoundSet`

```java
public class SoundSet implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, SoundSet>>, NetworkSerializable<SoundSet>
```

#### Fields

- `SoundSet>> ASSET_STORE`
- `return ASSET_STORE`
- `SoundSet cached`
- `return cached`
- `SoftReference<SoundSet> cachedPacket`  
  _private_
- `SoundCategory category`  
  _protected_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `SoundSet> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String EMPTY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `SoundSet EMPTY_SOUND_SET`  
  _final_
- `String id`  
  _protected_
- `SoundSet packet`
- `return packet`
- `String> soundEventIds`
- `Object2IntMap<String> soundEventIndices`  
  _transient_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `emptyMap()`
- **ctor** `emptyMap()`
- **ctor** `get()`
- **method** `SoundSet> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `SoundSet>> getAssetStore()`
- **ctor** `getAssetStore(SoundSet.class)`
- **method** `String getId()`  
  _public_
- **method** `String> getSoundEventIds()`
- **method** `Object2IntMap<String> getSoundEventIndices()`  
  _public_
- **method** `new Object2IntOpenHashMap()`
- **method** `void processConfig()`  
  _protected_
- **method** `new SoundSet("EMPTY")`
- **method** `public SoundSet(String id, Map<String, String> soundEventIds, SoundCategory category)`
- **method** `public SoundSet(String id)`
- **method** `new SoundSet()`
- **method** `protected SoundSet()`
- **method** `SoundSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

