# server/core/asset/type/ambiencefx/config/AmbienceFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFX.java`

## Types

### class `AmbienceFX`

```java
public class AmbienceFX implements JsonAssetWithMap<String, IndexedAssetMap<String, AmbienceFX>>, NetworkSerializable<AmbienceFX>
```

#### Fields

- `AmbienceFXAmbientBed ambientBed`  
  _protected_
- `AmbienceFX>> ASSET_STORE`
- `return ASSET_STORE`
- `String audioCategoryId`  
  _protected_
- `int audioCategoryIndex`  
  _transient_
- `String[] blockedAmbienceFxIds`  
  _protected_
- `AmbienceFX cached`
- `return cached`
- `SoftReference<AmbienceFX> cachedPacket`  
  _private_
- `AmbienceFX> CODEC`
- `AmbienceFXConditions conditions`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `AmbienceFX EMPTY`  
  _final_
- `int EMPTY_ID`  
  _final_
- `int i`
- `String id`  
  _protected_
- `AmbienceFXMusic music`  
  _protected_
- `AmbienceFX packet`
- `return packet`
- `int priority`  
  _protected_
- `AmbienceFXSoundEffect soundEffect`  
  _protected_
- `AmbienceFXSound[] sounds`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new AmbienceFX()`
- **method** `public AmbienceFX(String id)`
- **method** `new AmbienceFX()`
- **method** `protected AmbienceFX()`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.blockedAmbienceFxIds.length; i++)`
- **ctor** `get()`
- **method** `AmbienceFXAmbientBed getAmbientBed()`  
  _public_
- **method** `AmbienceFX> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `AmbienceFX>> getAssetStore()`
- **ctor** `getAssetStore(AmbienceFX.class)`
- **method** `String[] getBlockedAmbienceFxIds()`  
  _public_
- **method** `AmbienceFXConditions getConditions()`  
  _public_
- **method** `String getId()`  
  _public_
- **ctor** `getIndex(ambienceFX.audioCategoryId)`
- **ctor** `getIndex(this.blockedAmbienceFxIds[i])`
- **method** `AmbienceFXMusic getMusic()`  
  _public_
- **method** `int getPriority()`  
  _public_
- **method** `AmbienceFXSoundEffect getSoundEffect()`  
  _public_
- **method** `AmbienceFXSound[] getSounds()`  
  _public_
- **ctor** `if(this.conditions != null)`
- **ctor** `if(this.sounds != null && this.sounds.length > 0)`
- **ctor** `if(this.music != null)`
- **ctor** `if(this.ambientBed != null)`
- **ctor** `if(this.soundEffect != null)`
- **ctor** `if(this.blockedAmbienceFxIds != null)`
- **method** `AmbienceFX toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

