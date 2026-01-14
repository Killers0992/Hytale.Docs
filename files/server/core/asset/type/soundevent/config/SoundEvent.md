# server/core/asset/type/soundevent/config/SoundEvent.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/soundevent/config/SoundEvent.java`

## Types

### class `SoundEvent`

```java
public class SoundEvent implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, SoundEvent>>, NetworkSerializable<SoundEvent>
```

#### Fields

- `float ambientDuckingVolume`  
  _transient_
- `SoundEvent>> ASSET_STORE`
- `return ASSET_STORE`
- `String audioCategoryId`  
  _protected_
- `int audioCategoryIndex`  
  _transient_
- `SoundEvent cached`
- `return cached`
- `SoftReference<SoundEvent> cachedPacket`  
  _private_
- `SoundEvent> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String EMPTY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `SoundEvent EMPTY_SOUND_EVENT`  
  _final_
- `int highestNumberOfChannels`  
  _transient_
- `int i`
- `String id`  
  _protected_
- `SoundEventLayer[] layers`  
  _protected_
- `float maxDistance`  
  _protected_
- `int maxInstance`  
  _protected_
- `float musicDuckingVolume`  
  _transient_
- `SoundEvent packet`
- `return packet`
- `float pitch`  
  _transient_
- `boolean preventSoundInterruption`  
  _protected_
- `float startAttenuationDistance`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `float volume`  
  _transient_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `for(SoundEventLayer layer : this.layers)`
- **ctor** `for(int i = 0; i < this.layers.length; i++)`
- **ctor** `get()`
- **method** `float getAmbientDuckingVolume()`  
  _public_
- **method** `SoundEvent> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `SoundEvent>> getAssetStore()`
- **ctor** `getAssetStore(SoundEvent.class)`
- **method** `String getAudioCategoryId()`  
  _public_
- **method** `int getAudioCategoryIndex()`  
  _public_
- **method** `int getHighestNumberOfChannels()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(this.audioCategoryId)`
- **method** `SoundEventLayer[] getLayers()`  
  _public_
- **method** `float getMaxDistance()`  
  _public_
- **method** `int getMaxInstance()`  
  _public_
- **method** `float getMusicDuckingVolume()`  
  _public_
- **method** `float getPitch()`  
  _public_
- **method** `boolean getPreventSoundInterruption()`  
  _public_
- **method** `float getStartAttenuationDistance()`  
  _public_
- **method** `float getVolume()`  
  _public_
- **ctor** `if(this.audioCategoryId != null)`
- **ctor** `if(this.layers != null)`
- **ctor** `if(layer.highestNumberOfChannels > this.highestNumberOfChannels)`
- **ctor** `if(this.layers != null && this.layers.length > 0)`
- **method** `void processConfig()`  
  _protected_
- **method** `new SoundEvent("EMPTY")`
- **method** `public SoundEvent(String id, float volume, float pitch, float musicDuckingVolume, float ambientDuckingVolume, float startAttenuationDistance, float maxDistance, int maxInstance, boolean preventSoundInterruption, SoundEventLayer[] layers)`
- **method** `public SoundEvent(String id)`
- **method** `new SoundEvent()`
- **method** `protected SoundEvent()`
- **method** `SoundEvent toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

