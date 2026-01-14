# server/core/asset/type/ambiencefx/config/AmbienceFXSoundEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXSoundEffect.java`

## Types

### class `AmbienceFXSoundEffect`

```java
public class AmbienceFXSoundEffect implements NetworkSerializable<AmbienceFXSoundEffect> /* */
```

#### Fields

- `BuilderCodec<AmbienceFXSoundEffect> CODEC`  
  _final_
- `String equalizerEffectId`  
  _protected_
- `int equalizerEffectIndex`  
  _transient_
- `boolean isInstant`  
  _protected_
- `AmbienceFXSoundEffect packet`
- `return packet`
- `String reverbEffectId`  
  _protected_
- `int reverbEffectIndex`  
  _transient_

#### Methods / Constructors

- **method** `public AmbienceFXSoundEffect(@Nullable String reverbEffectId, @Nullable String equalizerEffectId, boolean isInstant)`
- **method** `new AmbienceFXSoundEffect()`
- **method** `protected AmbienceFXSoundEffect()`
- **ctor** `build()`
- **method** `String getEqualizerEffectId()`  
  _public_
- **method** `int getEqualizerEffectIndex()`  
  _public_
- **ctor** `getIndex(this.reverbEffectId)`
- **ctor** `getIndex(this.equalizerEffectId)`
- **method** `String getReverbEffectId()`  
  _public_
- **method** `int getReverbEffectIndex()`  
  _public_
- **ctor** `if(this.reverbEffectId != null)`
- **ctor** `if(this.equalizerEffectId != null)`
- **method** `boolean isInstant()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `AmbienceFXSoundEffect toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

