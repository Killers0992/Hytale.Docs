# server/core/asset/type/ambiencefx/config/AmbienceFXAmbientBed.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXAmbientBed.java`

## Types

### class `AmbienceFXAmbientBed`

```java
public class AmbienceFXAmbientBed implements NetworkSerializable<AmbienceFXAmbientBed> /* */
```

#### Fields

- `BuilderCodec<AmbienceFXAmbientBed> CODEC`  
  _final_
- `float decibels`  
  _protected_
- `AmbienceFXAmbientBed packet`
- `return packet`
- `String track`  
  _protected_
- `AmbienceTransitionSpeed transitionSpeed`  
  _protected_
- `float volume`  
  _transient_

#### Methods / Constructors

- **method** `public AmbienceFXAmbientBed(String track, float decibels, AmbienceTransitionSpeed transitionSpeed)`
- **method** `new AmbienceFXAmbientBed()`
- **method** `protected AmbienceFXAmbientBed()`
- **ctor** `build()`
- **ctor** `decibelsToLinearGain(this.decibels)`
- **method** `float getDecibels()`  
  _public_
- **method** `String getTrack()`  
  _public_
- **method** `AmbienceTransitionSpeed getTransitionSpeed()`  
  _public_
- **method** `float getVolume()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `AmbienceFXAmbientBed toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

