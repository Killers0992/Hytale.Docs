# server/core/asset/type/fluidfx/config/FluidFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/fluidfx/config/FluidFX.java`

## Types

### class `FluidFX`

```java
public class FluidFX implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, FluidFX>>, NetworkSerializable<FluidFX> /* */
```

#### Fields

- `FluidFX>> ASSET_STORE`
- `return ASSET_STORE`
- `FluidFX cached`
- `return cached`
- `SoftReference<FluidFX> cachedPacket`  
  _private_
- `FluidFX> CODEC`
- `float[] colorsFilter`  
  _protected_
- `float colorsSaturation`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `float[] DEFAULT_COLORS_FILTER`  
  _final_
- `Color DEFAULT_FOG_COLOR`  
  _final_
- `float[] DEFAULT_FOG_DISTANCE`  
  _final_
- `float distortionAmplitude`  
  _protected_
- `float distortionFrequency`  
  _protected_
- `String EMPTY`  
  _final_
- `FluidFX EMPTY_FLUID_FX`  
  _final_
- `int EMPTY_ID`  
  _final_
- `return false`
- `FluidFX fluidFX`
- `FluidFog fog`  
  _protected_
- `Color fogColor`  
  _protected_
- `float fogDepthFalloff`  
  _protected_
- `float fogDepthStart`  
  _protected_
- `float[] fogDistance`  
  _protected_
- `String id`  
  _protected_
- `FluidFXMovementSettings movementSettings`  
  _protected_
- `FluidFX packet`
- `return packet`
- `FluidParticle particle`  
  _protected_
- `return true`
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `boolean equals(@Nullable Object o)`  
  _public_
- **method** `public FluidFX(String id, FluidFog fog, Color fogColor, float[] fogDistance, float fogDepthStart, float fogDepthFalloff, float colorsSaturation, float[] colorsFilter, float distortionAmplitude, float distortionFrequency, FluidParticle particle, FluidFXMovementSettings movementSettings)`
- **method** `public FluidFX(String id)`
- **method** `new FluidFX()`
- **method** `new FluidFX(unknownId)`
- **method** `protected FluidFX()`
- **ctor** `get()`
- **method** `FluidFX> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `FluidFX>> getAssetStore()`
- **ctor** `getAssetStore(FluidFX.class)`
- **method** `float[] getColorsFilter()`  
  _public_
- **method** `float getColorsSaturation()`  
  _public_
- **method** `float getDistortionAmplitude()`  
  _public_
- **method** `float getDistortionFrequency()`  
  _public_
- **method** `FluidFog getFog()`  
  _public_
- **method** `Color getFogColor()`  
  _public_
- **method** `float getFogDepthFalloff()`  
  _public_
- **method** `float getFogDepthStart()`  
  _public_
- **method** `float[] getFogDistance()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `FluidFXMovementSettings getMovementSettings()`  
  _public_
- **method** `FluidParticle getParticle()`  
  _public_
- **ctor** `getUnknownFor("Empty")`
- **method** `FluidFX getUnknownFor(String unknownId)`  
  _static_
- **method** `int hashCode()`  
  _public_
- **method** `new NearFar(this.fogDistance[0], this.fogDistance[1])`
- **method** `FluidFX toPacket()`  
  _public_
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

