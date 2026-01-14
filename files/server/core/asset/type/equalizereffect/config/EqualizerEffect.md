# server/core/asset/type/equalizereffect/config/EqualizerEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/equalizereffect/config/EqualizerEffect.java`

## Types

### class `EqualizerEffect`

```java
public class EqualizerEffect implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, EqualizerEffect>>, NetworkSerializable<EqualizerEffect> /* */
```

#### Fields

- `EqualizerEffect>> ASSET_STORE`
- `return ASSET_STORE`
- `EqualizerEffect cached`
- `return cached`
- `SoftReference<EqualizerEffect> cachedPacket`  
  _private_
- `EqualizerEffect> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String EMPTY`  
  _final_
- `EqualizerEffect EMPTY_EQUALIZER_EFFECT`  
  _final_
- `int EMPTY_ID`  
  _final_
- `float HIGH_FREQ_MAX`  
  _final_
- `float HIGH_FREQ_MIN`  
  _final_
- `float HIGH_MID_FREQ_MAX`  
  _final_
- `float HIGH_MID_FREQ_MIN`  
  _final_
- `float highCutOff`  
  _protected_
- `float highGain`  
  _protected_
- `float highMidCenter`  
  _protected_
- `float highMidGain`  
  _protected_
- `float highMidWidth`  
  _protected_
- `String id`  
  _protected_
- `float LOW_FREQ_MAX`  
  _final_
- `float LOW_FREQ_MIN`  
  _final_
- `float LOW_MID_FREQ_MAX`  
  _final_
- `float LOW_MID_FREQ_MIN`  
  _final_
- `float lowCutOff`  
  _protected_
- `float lowGain`  
  _protected_
- `float lowMidCenter`  
  _protected_
- `float lowMidGain`  
  _protected_
- `float lowMidWidth`  
  _protected_
- `float MAX_GAIN_DB`  
  _final_
- `float MAX_WIDTH`  
  _final_
- `float MIN_GAIN_DB`  
  _final_
- `float MIN_WIDTH`  
  _final_
- `EqualizerEffect packet`
- `return packet`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new EqualizerEffect("EMPTY")`
- **method** `public EqualizerEffect(String id)`
- **method** `new EqualizerEffect()`
- **method** `protected EqualizerEffect()`
- **ctor** `get()`
- **method** `EqualizerEffect> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `EqualizerEffect>> getAssetStore()`
- **ctor** `getAssetStore(EqualizerEffect.class)`
- **method** `float getHighCutOff()`  
  _public_
- **method** `float getHighGain()`  
  _public_
- **method** `float getHighMidCenter()`  
  _public_
- **method** `float getHighMidGain()`  
  _public_
- **method** `float getHighMidWidth()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `float getLowCutOff()`  
  _public_
- **method** `float getLowGain()`  
  _public_
- **method** `float getLowMidCenter()`  
  _public_
- **method** `float getLowMidGain()`  
  _public_
- **method** `float getLowMidWidth()`  
  _public_
- **method** `EqualizerEffect toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

