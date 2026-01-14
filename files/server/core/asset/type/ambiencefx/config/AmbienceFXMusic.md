# server/core/asset/type/ambiencefx/config/AmbienceFXMusic.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXMusic.java`

## Types

### class `AmbienceFXMusic`

```java
public class AmbienceFXMusic implements NetworkSerializable<AmbienceFXMusic> /* */
```

#### Fields

- `BuilderCodec<AmbienceFXMusic> CODEC`  
  _final_
- `float decibels`  
  _protected_
- `AmbienceFXMusic packet`
- `return packet`
- `String[] tracks`  
  _protected_
- `float volume`  
  _transient_

#### Methods / Constructors

- **method** `public AmbienceFXMusic(String[] tracks, float decibels)`
- **method** `new AmbienceFXMusic()`
- **method** `protected AmbienceFXMusic()`
- **ctor** `build()`
- **ctor** `decibelsToLinearGain(this.decibels)`
- **method** `float getDecibels()`  
  _public_
- **method** `String[] getTracks()`  
  _public_
- **method** `float getVolume()`  
  _public_
- **ctor** `if(this.tracks != null && this.tracks.length > 0)`
- **method** `void processConfig()`  
  _protected_
- **method** `AmbienceFXMusic toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

