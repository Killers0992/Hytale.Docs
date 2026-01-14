# server/core/asset/type/reverbeffect/config/ReverbEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/reverbeffect/config/ReverbEffect.java`

## Types

### class `ReverbEffect`

```java
public class ReverbEffect implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ReverbEffect>>, NetworkSerializable<ReverbEffect> /* */
```

#### Fields

- `float airAbsorptionHighFrequencyGain`  
  _protected_
- `ReverbEffect>> ASSET_STORE`
- `return ASSET_STORE`
- `ReverbEffect cached`
- `return cached`
- `SoftReference<ReverbEffect> cachedPacket`  
  _private_
- `ReverbEffect> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `float decayTime`  
  _protected_
- `float diffusion`  
  _protected_
- `float dryGain`  
  _protected_
- `String EMPTY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `ReverbEffect EMPTY_REVERB_EFFECT`  
  _final_
- `float gain`  
  _protected_
- `float highFrequencyDecayRatio`  
  _protected_
- `float highFrequencyGain`  
  _protected_
- `String id`  
  _protected_
- `float lateReverbDelay`  
  _protected_
- `float lateReverbGain`  
  _protected_
- `boolean limitDecayHighFrequency`  
  _protected_
- `float modalDensity`  
  _protected_
- `ReverbEffect packet`
- `return packet`
- `float reflectionDelay`  
  _protected_
- `float reflectionGain`  
  _protected_
- `float roomRolloffFactor`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `decibelsToLinearGain(0.0F)`
- **ctor** `decibelsToLinearGain(-10.0F)`
- **ctor** `decibelsToLinearGain(-1.0F)`
- **ctor** `decibelsToLinearGain(-26.0F)`
- **ctor** `decibelsToLinearGain(2.0F)`
- **ctor** `decibelsToLinearGain(-0.05F)`
- **ctor** `get()`
- **method** `float getAirAbsorptionHighFrequencyGain()`  
  _public_
- **method** `ReverbEffect> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ReverbEffect>> getAssetStore()`
- **ctor** `getAssetStore(ReverbEffect.class)`
- **method** `float getDecayTime()`  
  _public_
- **method** `float getDiffusion()`  
  _public_
- **method** `float getDryGain()`  
  _public_
- **method** `float getGain()`  
  _public_
- **method** `float getHighFrequencyDecayRatio()`  
  _public_
- **method** `float getHighFrequencyGain()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `float getLateReverbDelay()`  
  _public_
- **method** `float getLateReverbGain()`  
  _public_
- **method** `float getModalDensity()`  
  _public_
- **method** `float getReflectionDelay()`  
  _public_
- **method** `float getReflectionGain()`  
  _public_
- **method** `float getRoomRolloffFactor()`  
  _public_
- **method** `boolean isLimitDecayHighFrequency()`  
  _public_
- **method** `new ReverbEffect("EMPTY")`
- **method** `public ReverbEffect(String id)`
- **method** `new ReverbEffect()`
- **method** `protected ReverbEffect()`
- **method** `ReverbEffect toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

