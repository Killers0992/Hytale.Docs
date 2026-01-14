# server/core/asset/type/audiocategory/config/AudioCategory.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/audiocategory/config/AudioCategory.java`

## Types

### class `AudioCategory`

```java
public class AudioCategory implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, AudioCategory>>, NetworkSerializable<AudioCategory>
```

#### Fields

- `AudioCategory>> ASSET_STORE`
- `return ASSET_STORE`
- `AudioCategory cached`
- `return cached`
- `SoftReference<AudioCategory> cachedPacket`  
  _private_
- `AudioCategory> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String EMPTY`  
  _final_
- `AudioCategory EMPTY_AUDIO_CATEGORY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `String id`  
  _protected_
- `AudioCategory packet`
- `return packet`
- `AudioCategory parent`
- `AssetExtraInfo.Data parentData`
- `String parentKey`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `float volume`  
  _protected_

#### Methods / Constructors

- **method** `new AudioCategory("EMPTY")`
- **method** `public AudioCategory(String id)`
- **method** `new AudioCategory()`
- **method** `protected AudioCategory()`
- **ctor** `build()`
- **ctor** `decibelsToLinearGain(0.0F)`
- **ctor** `get()`
- **ctor** `getAsset(parentKey)`
- **method** `AudioCategory> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `AudioCategory>> getAssetStore()`
- **ctor** `getAssetStore(AudioCategory.class)`
- **method** `String getId()`  
  _public_
- **method** `float getVolume()`  
  _public_
- **method** `AudioCategory toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **ctor** `while(parentData != null)`

