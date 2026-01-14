# server/core/asset/type/weather/config/Weather.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/weather/config/Weather.java`

## Types

### class `Weather`

```java
public class Weather implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, Weather>>, NetworkSerializable<Weather> /* */
```

#### Fields

- `Weather>> ASSET_STORE`
- `return ASSET_STORE`
- `Weather cached`
- `return cached`
- `SoftReference<Weather> cachedPacket`  
  _private_
- `Cloud[] clouds`  
  _protected_
- `Weather> CODEC`
- `TimeColor[] colorFilters`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `float[] DEFAULT_FOG_DISTANCE`  
  _final_
- `TimeColor[] fogColors`  
  _protected_
- `TimeFloat[] fogDensities`  
  _protected_
- `float[] fogDistance`  
  _protected_
- `TimeFloat[] fogHeightFalloffs`  
  _protected_
- `FogOptions fogOptions`  
  _protected_
- `String id`  
  _protected_
- `TimeColorAlpha[] moonColors`  
  _protected_
- `TimeColorAlpha[] moonGlowColors`  
  _protected_
- `DayTexture[] moons`  
  _protected_
- `TimeFloat[] moonScales`  
  _protected_
- `Weather packet`
- `return packet`
- `WeatherParticle particle`  
  _protected_
- `BuilderCodec<WeatherParticle> PARTICLE_CODEC`  
  _final_
- `String screenEffect`  
  _protected_
- `TimeColorAlpha[] screenEffectColors`  
  _protected_
- `TimeColorAlpha[] skyBottomColors`  
  _protected_
- `TimeColorAlpha[] skySunsetColors`  
  _protected_
- `TimeColorAlpha[] skyTopColors`  
  _protected_
- `String stars`  
  _protected_
- `TimeColor[] sunColors`  
  _protected_
- `TimeColorAlpha[] sunGlowColors`  
  _protected_
- `TimeColor[] sunlightColors`  
  _protected_
- `TimeFloat[] sunlightDampingMultiplier`  
  _protected_
- `TimeFloat[] sunScales`  
  _protected_
- `IntSet tags`
- `Weather UNKNOWN`  
  _final_
- `int UNKNOWN_ID`  
  _final_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `TimeColor[] waterTints`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `get()`
- **method** `Weather> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Weather>> getAssetStore()`
- **ctor** `getAssetStore(Weather.class)`
- **method** `Cloud[] getClouds()`  
  _public_
- **method** `TimeColor[] getColorFilters()`  
  _public_
- **ctor** `getExpandedTagIndexes()`
- **method** `TimeColor[] getFogColors()`  
  _public_
- **method** `TimeFloat[] getFogDensities()`  
  _public_
- **method** `float[] getFogDistance()`  
  _public_
- **method** `TimeFloat[] getFogHeightFalloffs()`  
  _public_
- **method** `FogOptions getFogOptions()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `TimeColorAlpha[] getMoonColors()`  
  _public_
- **method** `TimeColorAlpha[] getMoonGlowColors()`  
  _public_
- **method** `DayTexture[] getMoons()`  
  _public_
- **method** `TimeFloat[] getMoonScales()`  
  _public_
- **method** `WeatherParticle getParticle()`  
  _public_
- **method** `String getScreenEffect()`  
  _public_
- **method** `TimeColorAlpha[] getScreenEffectColors()`  
  _public_
- **method** `TimeColorAlpha[] getSkyBottomColors()`  
  _public_
- **method** `TimeColorAlpha[] getSkySunsetColors()`  
  _public_
- **method** `TimeColorAlpha[] getSkyTopColors()`  
  _public_
- **method** `String getStars()`  
  _public_
- **method** `TimeColor[] getSunColors()`  
  _public_
- **method** `TimeColorAlpha[] getSunGlowColors()`  
  _public_
- **method** `TimeColor[] getSunlightColors()`  
  _public_
- **method** `TimeFloat[] getSunlightDampingMultiplier()`  
  _public_
- **method** `TimeFloat[] getSunScales()`  
  _public_
- **method** `TimeColor[] getWaterTints()`  
  _public_
- **ctor** `if(this.particle != null)`
- **ctor** `if(this.data != null)`
- **method** `new NearFar(this.fogDistance[0], this.fogDistance[1])`
- **ctor** `toColorAlphaMap(this.sunGlowColors)`
- **ctor** `toColorAlphaMap(this.moonColors)`
- **ctor** `toColorAlphaMap(this.moonGlowColors)`
- **ctor** `toColorAlphaMap(this.skyTopColors)`
- **ctor** `toColorAlphaMap(this.skyBottomColors)`
- **ctor** `toColorAlphaMap(this.skySunsetColors)`
- **ctor** `toColorAlphaMap(this.screenEffectColors)`
- **method** `ColorAlpha> toColorAlphaMap(@Nonnull TimeColorAlpha[] timeColorAlpha)`
- **ctor** `toColorMap(this.sunlightColors)`
- **ctor** `toColorMap(this.sunColors)`
- **ctor** `toColorMap(this.fogColors)`
- **ctor** `toColorMap(this.colorFilters)`
- **ctor** `toColorMap(this.waterTints)`
- **method** `Color> toColorMap(@Nonnull TimeColor[] timeColor)`
- **ctor** `toFloatMap(this.sunlightDampingMultiplier)`
- **ctor** `toFloatMap(this.sunScales)`
- **ctor** `toFloatMap(this.moonScales)`
- **ctor** `toFloatMap(this.fogHeightFalloffs)`
- **ctor** `toFloatMap(this.fogDensities)`
- **method** `Float> toFloatMap(@Nonnull TimeFloat[] timeFloat)`
- **ctor** `toIntArray()`
- **method** `Weather toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **ctor** `toStringMap(this.moons)`
- **method** `String> toStringMap(@Nonnull DayTexture[] dayTexture)`
- **method** `new Weather("Unknown")`
- **method** `public Weather(String id, DayTexture[] moons, Cloud[] clouds, TimeFloat[] sunlightDampingMultiplier, TimeColor[] sunlightColors, TimeColor[] sunColors, TimeColorAlpha[] moonColors, TimeColorAlpha[] sunGlowColors, TimeColorAlpha[] moonGlowColors, TimeFloat[] sunScales, TimeFloat[] moonScales, TimeColorAlpha[] skyTopColors, TimeColorAlpha[] skyBottomColors, TimeColorAlpha[] skySunsetColors, TimeColor[] fogColors, TimeFloat[] fogHeightFalloffs, TimeFloat[] fogDensities, TimeColor[] waterTints, float[] fogDistance, FogOptions fogOptions, String screenEffect, TimeColorAlpha[] screenEffectColors, TimeColor[] colorFilters, String stars, WeatherParticle particle)`
- **method** `public Weather(String id)`
- **method** `new Weather()`
- **method** `protected Weather()`

