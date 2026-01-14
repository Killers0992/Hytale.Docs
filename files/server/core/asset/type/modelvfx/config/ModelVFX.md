# server/core/asset/type/modelvfx/config/ModelVFX.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/modelvfx/config/ModelVFX.java`

## Types

### class `ModelVFX`

```java
public class ModelVFX implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, ModelVFX>>, NetworkSerializable<ModelVFX> /* */
```

#### Fields

- `float animationDuration`  
  _private_
- `Vector2f animationRange`  
  _private_
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `Codec<String[]> CHILD_ASSET_CODEC_ARRAY`  
  _final_
- `ModelVFX> CODEC`
- `CurveType curveType`  
  _private_
- `AssetExtraInfo.Data data`  
  _protected_
- `EffectDirection effectDirection`  
  _private_
- `Color highlightColor`  
  _private_
- `float highlightThickness`  
  _private_
- `String id`  
  _protected_
- `LoopOption loopOption`  
  _private_
- `Vector2f noiseScale`  
  _private_
- `Vector2f noiseScrollSpeed`  
  _private_
- `ModelVFX packet`
- `return packet`
- `Color postColor`  
  _private_
- `float postColorOpacity`  
  _private_
- `ModelVFX>> STORE`
- `return STORE`
- `SwitchTo switchTo`  
  _private_
- `boolean useBloomOnHighlight`  
  _private_
- `boolean useProgressiveHighlight`  
  _private_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new ArrayCodec(CHILD_ASSET_CODEC, x$0 -> new String[x$0])`
- **ctor** `build()`
- **method** `float getAnimationDuration()`  
  _public_
- **method** `Vector2f getAnimationRange()`  
  _public_
- **method** `ModelVFX> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ModelVFX>> getAssetStore()`
- **ctor** `getAssetStore(ModelVFX.class)`
- **method** `CurveType getCurveType()`  
  _public_
- **method** `EffectDirection getEffectDirection()`  
  _public_
- **method** `Color getHighlightColor()`  
  _public_
- **method** `float getHighlightThickness()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `LoopOption getLoopOption()`  
  _public_
- **method** `Vector2f getNoiseScale()`  
  _public_
- **method** `Vector2f getNoiseScrollSpeed()`  
  _public_
- **method** `Color getPostColor()`  
  _public_
- **method** `float getPostColorOpacity()`  
  _public_
- **method** `SwitchTo getSwitchTo()`  
  _public_
- **method** `public ModelVFX(String id, SwitchTo switchTo, EffectDirection effectDirection, float animationDuration, Vector2f animationRange, LoopOption loopOption, CurveType curveType, Color highlightColor, float highlightThickness, boolean useBloomOnHighlight, boolean useProgressiveHighlight, Vector2f noiseScale, Vector2f noiseScrollSpeed, Color postColor, float postColorOpacity)`
- **method** `public ModelVFX(String id)`
- **method** `new ModelVFX()`
- **method** `protected ModelVFX()`
- **method** `ModelVFX toPacket()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `boolean useBloomOnHighlight()`  
  _public_
- **method** `boolean useProgessiveHighlight()`  
  _public_
- **method** `new Vector2f(0.0F, 1.0F)`
- **method** `new Vector2f(50.0F, 50.0F)`

