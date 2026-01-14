# server/core/asset/type/ambiencefx/config/AmbienceFXSound.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXSound.java`

## Types

### class `AmbienceFXSound`

```java
public class AmbienceFXSound implements NetworkSerializable<AmbienceFXSound> /* */
```

#### Fields

- `AmbienceFXAltitude altitude`  
  _protected_
- `String blockSoundSetId`  
  _protected_
- `int blockSoundSetIndex`  
  _transient_
- `BuilderCodec<AmbienceFXSound> CODEC`  
  _final_
- `Rangef DEFAULT_FREQUENCY`  
  _final_
- `Range DEFAULT_RADIUS`  
  _final_
- `Rangef frequency`  
  _protected_
- `AmbienceFXSound packet`
- `return packet`
- `AmbienceFXSoundPlay3D play3D`  
  _protected_
- `Range radius`  
  _protected_
- `String soundEventId`  
  _protected_
- `int soundEventIndex`  
  _transient_

#### Methods / Constructors

- **method** `public AmbienceFXSound(String soundEventId, AmbienceFXSoundPlay3D play3D, String blockSoundSetId, AmbienceFXAltitude altitude, Rangef frequency, Range radius)`
- **method** `new AmbienceFXSound()`
- **method** `protected AmbienceFXSound()`
- **ctor** `build()`
- **method** `AmbienceFXAltitude getAltitude()`  
  _public_
- **method** `String getBlockSoundSetId()`  
  _public_
- **method** `Rangef getFrequency()`  
  _public_
- **ctor** `getIndex(this.soundEventId)`
- **ctor** `getIndex(this.blockSoundSetId)`
- **method** `AmbienceFXSoundPlay3D getPlay3D()`  
  _public_
- **method** `Range getRadius()`  
  _public_
- **method** `String getSoundEventId()`  
  _public_
- **method** `int getSoundEventIndex()`  
  _public_
- **ctor** `if(this.soundEventId != null)`
- **ctor** `if(this.blockSoundSetId != null)`
- **method** `void processConfig()`  
  _protected_
- **method** `new Range(0, 24)`
- **method** `new Rangef(1.0F, 10.0F)`
- **method** `AmbienceFXSound toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

