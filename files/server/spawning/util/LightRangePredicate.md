# server/spawning/util/LightRangePredicate.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/spawning/util/LightRangePredicate.java`

## Types

### class `LightRangePredicate`

```java
public class LightRangePredicate
```

#### Fields

- `byte blueLightValueMax`  
  _private_
- `byte blueLightValueMin`  
  _private_
- `WorldChunk chunk`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `byte greenLightValueMax`  
  _private_
- `byte greenLightValueMin`  
  _private_
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `byte lightValue`
- `int lightValue`
- `byte lightValueMax`  
  _private_
- `byte lightValueMin`  
  _private_
- `byte maxLight`
- `byte redLightValueMax`  
  _private_
- `byte redLightValueMin`  
  _private_
- `byte skyLightValue`
- `byte skyLightValueMax`  
  _private_
- `byte skyLightValueMin`  
  _private_
- `byte sunlightValueMax`  
  _private_
- `byte sunlightValueMin`  
  _private_
- `boolean testBlueLightValue`  
  _private_
- `boolean testGreenLightValue`  
  _private_
- `boolean testLightValue`  
  _private_
- `boolean testRedLightValue`  
  _private_
- `boolean testSkyLightValue`  
  _private_
- `boolean testSunlightValue`  
  _private_
- `return true`
- `WorldTimeResource worldTimeResource`
- `int x`
- `int y`
- `int z`

#### Methods / Constructors

- **ctor** `calculateLightValue(blockChunk, x, y, z, sunlightFactor)`
- **method** `byte calculateLightValue(@Nonnull BlockChunk blockChunk, int x, int y, int z, double sunlightFactor)`  
  _static_
- **ctor** `fastRound(light * 100.0F / 15.0F)`
- **ctor** `fastRound(light * 0.15D)`
- **ctor** `getBlockLightIntensity(x, y, z)`
- **ctor** `getBlueBlockLight(x, y, z)`
- **ctor** `getGreenBlockLight(x, y, z)`
- **ctor** `getRedBlockLight(x, y, z)`
- **ctor** `getSkyLight(x, y, z)`
- **ctor** `if(this.testLightValue)`
- **ctor** `if(this.testSkyLightValue)`
- **ctor** `if(this.testSunlightValue)`
- **ctor** `if(this.testRedLightValue)`
- **ctor** `if(this.testGreenLightValue)`
- **ctor** `if(this.testBlueLightValue)`
- **ctor** `if(this.testLightValue)`
- **ctor** `if(this.testSkyLightValue)`
- **ctor** `if(this.testSunlightValue)`
- **ctor** `if(this.testRedLightValue)`
- **ctor** `if(this.testGreenLightValue)`
- **ctor** `if(this.testBlueLightValue)`
- **ctor** `isPartialRange(this.lightValueMin, this.lightValueMax)`
- **ctor** `isPartialRange(this.skyLightValueMin, this.skyLightValueMax)`
- **ctor** `isPartialRange(this.sunlightValueMin, this.sunlightValueMax)`
- **ctor** `isPartialRange(this.redLightValueMin, this.redLightValueMax)`
- **ctor** `isPartialRange(this.greenLightValueMin, this.greenLightValueMax)`
- **ctor** `isPartialRange(this.blueLightValueMin, this.blueLightValueMax)`
- **method** `boolean isPartialRange(byte min, byte max)`  
  _private_
- **method** `boolean isTestBlueLightValue()`  
  _public_
- **method** `boolean isTestGreenLightValue()`  
  _public_
- **method** `boolean isTestLightValue()`  
  _public_
- **method** `boolean isTestRedLightValue()`  
  _public_
- **method** `boolean isTestSkyLightValue()`  
  _public_
- **method** `boolean isTestSunlightValue()`  
  _public_
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **ctor** `lightPercentageToAbsolute(lightRange[0])`
- **ctor** `lightPercentageToAbsolute(lightRange[1])`
- **method** `byte lightPercentageToAbsolute(double light)`  
  _private_
- **method** `int lightToPrecentage(byte light)`  
  _static_
- **ctor** `max(skyLightValue, lightValue)`
- **ctor** `return(lightValue >= min && lightValue <= max)`
- **ctor** `return(min > 0 || max < 15)`
- **ctor** `setBlueLightRange(lightRange)`
- **method** `void setBlueLightRange(@Nullable double[] lightRange)`  
  _public_
- **ctor** `setGreenLightRange(lightRange)`
- **method** `void setGreenLightRange(@Nullable double[] lightRange)`  
  _public_
- **method** `void setLightRange(@Nonnull LightType type, double[] lightRange)`  
  _public_
- **ctor** `setLightRange(lightRange)`
- **method** `void setLightRange(@Nullable double[] lightRange)`  
  _public_
- **ctor** `setRedLightRange(lightRange)`
- **method** `void setRedLightRange(@Nullable double[] lightRange)`  
  _public_
- **ctor** `setSkyLightRange(lightRange)`
- **method** `void setSkyLightRange(@Nullable double[] lightRange)`  
  _public_
- **ctor** `setSunlightRange(lightRange)`
- **method** `void setSunlightRange(@Nullable double[] lightRange)`  
  _public_
- **ctor** `switch(type)`
- **method** `boolean test(@Nonnull World world, @Nonnull Vector3d position, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _public_
- **method** `boolean test(@Nullable BlockChunk blockChunk, int x, int y, int z, double sunlightFactor)`  
  _public_
- **method** `return test(lightValue, this.lightValueMin, this.lightValueMax)`
- **method** `return test(lightValue, this.skyLightValueMin, this.skyLightValueMax)`
- **method** `return test(lightValue, this.sunlightValueMin, this.sunlightValueMax)`
- **method** `return test(lightValue, this.redLightValueMin, this.redLightValueMax)`
- **method** `return test(lightValue, this.greenLightValueMin, this.greenLightValueMax)`
- **method** `return test(lightValue, this.blueLightValueMin, this.blueLightValueMax)`
- **method** `boolean test(byte lightValue, byte min, byte max)`  
  _private_
- **method** `boolean testBlueLight(byte lightValue)`  
  _public_
- **method** `boolean testGreenLight(byte lightValue)`  
  _public_
- **method** `boolean testLight(byte lightValue)`  
  _public_
- **method** `boolean testRedLight(byte lightValue)`  
  _public_
- **method** `boolean testSkyLight(byte lightValue)`  
  _public_
- **method** `boolean testSunlight(byte lightValue)`  
  _public_

