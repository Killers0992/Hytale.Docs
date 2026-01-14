# server/core/universe/world/ClientEffectWorldSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/ClientEffectWorldSettings.java`

## Types

### class `ClientEffectWorldSettings`

```java
public class ClientEffectWorldSettings
```

#### Fields

- `float bloomIntensity`  
  _private_
- `float bloomPower`  
  _private_
- `BuilderCodec<ClientEffectWorldSettings> CODEC`  
  _static_
- `float sunAngleRadians`  
  _private_
- `float sunHeightPercent`  
  _private_
- `float sunIntensity`  
  _private_
- `float sunshaftIntensity`  
  _private_
- `float sunshaftScaleFactor`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `UpdatePostFxSettings createPostFxSettingsPacket()`  
  _public_
- **method** `UpdateSunSettings createSunSettingsPacket()`  
  _public_
- **method** `float getBloomIntensity()`  
  _public_
- **method** `float getBloomPower()`  
  _public_
- **method** `float getSunAngleRadians()`  
  _public_
- **method** `float getSunHeightPercent()`  
  _public_
- **method** `float getSunIntensity()`  
  _public_
- **method** `float getSunshaftIntensity()`  
  _public_
- **method** `float getSunshaftScaleFactor()`  
  _public_
- **method** `void setBloomIntensity(float bloomIntensity)`  
  _public_
- **method** `void setBloomPower(float bloomPower)`  
  _public_
- **method** `void setSunAngleRadians(float sunAngleRadians)`  
  _public_
- **method** `void setSunHeightPercent(float sunHeightPercent)`  
  _public_
- **method** `void setSunIntensity(float sunIntensity)`  
  _public_
- **method** `void setSunshaftIntensity(float sunshaftIntensity)`  
  _public_
- **method** `void setSunshaftScaleFactor(float sunshaftScaleFactor)`  
  _public_
- **method** `new UpdatePostFxSettings(this.bloomIntensity, this.bloomPower, this.sunshaftScaleFactor, this.sunIntensity, this.sunshaftIntensity)`
- **method** `new UpdateSunSettings(this.sunHeightPercent, this.sunAngleRadians)`

