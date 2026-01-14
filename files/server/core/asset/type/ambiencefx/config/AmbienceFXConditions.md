# server/core/asset/type/ambiencefx/config/AmbienceFXConditions.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/ambiencefx/config/AmbienceFXConditions.java`

## Types

### class `AmbienceFXConditions`

```java
public class AmbienceFXConditions implements NetworkSerializable<AmbienceFXConditions> /* */
```

#### Fields

- `Range altitude`  
  _protected_
- `BuilderCodec<AmbienceFXConditions> CODEC`  
  _final_
- `Rangef dayTime`  
  _protected_
- `Range DEFAULT_ALTITUDE`  
  _final_
- `Rangef DEFAULT_DAY_TIME`  
  _final_
- `Rangeb DEFAULT_LIGHT_LEVEL`  
  _final_
- `Rangeb DEFAULT_WALLS`  
  _final_
- `String[] environmentIds`  
  _protected_
- `int[] environmentIndices`  
  _transient_
- `String environmentTagPattern`  
  _protected_
- `boolean floor`  
  _protected_
- `String[] fluidFXIds`  
  _protected_
- `int[] fluidFXIndices`  
  _transient_
- `Rangeb globalLightLevel`  
  _protected_
- `int i`
- `int i`
- `int i`
- `boolean never`  
  _protected_
- `AmbienceFXConditions packet`
- `return packet`
- `boolean roof`  
  _protected_
- `String roofMaterialTagPattern`  
  _protected_
- `Rangeb sunLightLevel`  
  _protected_
- `AmbienceFXBlockSoundSet[] surroundingBlockSoundSets`  
  _protected_
- `Rangeb torchLightLevel`  
  _protected_
- `Rangeb walls`  
  _protected_
- `String[] weatherIds`  
  _protected_
- `int[] weatherIndices`  
  _transient_
- `String weatherTagPattern`  
  _protected_

#### Methods / Constructors

- **method** `new AmbienceFXConditions()`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < this.environmentIds.length; i++)`
- **ctor** `for(int i = 0; i < this.weatherIds.length; i++)`
- **ctor** `for(int i = 0; i < this.fluidFXIds.length; i++)`
- **method** `Range getAltitude()`  
  _public_
- **method** `Rangef getDayTime()`  
  _public_
- **method** `String[] getEnvironmentIds()`  
  _public_
- **method** `int[] getEnvironmentIndices()`  
  _public_
- **method** `boolean getFloor()`  
  _public_
- **method** `String[] getFluidFXIds()`  
  _public_
- **method** `int[] getFluidFXIndices()`  
  _public_
- **method** `Rangeb getGlobalLightLevel()`  
  _public_
- **ctor** `getIndex(this.environmentTagPattern)`
- **ctor** `getIndex(this.weatherTagPattern)`
- **ctor** `getIndex(this.roofMaterialTagPattern)`
- **ctor** `getIndex(this.environmentIds[i])`
- **ctor** `getIndex(this.weatherIds[i])`
- **ctor** `getIndex(this.fluidFXIds[i])`
- **method** `boolean getRoof()`  
  _public_
- **method** `Rangeb getSunLightLevel()`  
  _public_
- **method** `AmbienceFXBlockSoundSet[] getSurroundingBlockSoundSets()`  
  _public_
- **method** `Rangeb getTorchLightLevel()`  
  _public_
- **method** `Rangeb getWalls()`  
  _public_
- **method** `String[] getWeatherIds()`  
  _public_
- **method** `int[] getWeatherIndices()`  
  _public_
- **ctor** `if(this.environmentIndices != null && this.environmentIndices.length > 0)`
- **ctor** `if(this.environmentTagPattern != null)`
- **ctor** `if(this.weatherIndices != null && this.weatherIndices.length > 0)`
- **ctor** `if(this.weatherTagPattern != null)`
- **ctor** `if(this.fluidFXIndices != null)`
- **ctor** `if(this.surroundingBlockSoundSets != null && this.surroundingBlockSoundSets.length > 0)`
- **ctor** `if(this.roofMaterialTagPattern != null)`
- **ctor** `if(this.environmentIds != null)`
- **ctor** `if(this.weatherIds != null)`
- **ctor** `if(this.fluidFXIds != null)`
- **method** `boolean isFloor()`  
  _public_
- **method** `boolean isNever()`  
  _public_
- **method** `boolean isRoof()`  
  _public_
- **method** `void processConfig()`  
  _protected_
- **method** `new Range(0, 512)`
- **method** `new Rangef(0.0F, 24.0F)`
- **method** `AmbienceFXConditions toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

