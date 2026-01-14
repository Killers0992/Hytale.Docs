# server/core/asset/type/trail/config/Trail.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/trail/config/Trail.java`

## Types

### class `Trail`

```java
public class Trail implements JsonAssetWithMap<String, DefaultAssetMap<String, Trail>>, NetworkSerializable<Trail> /* */
```

#### Fields

- `Animation animation`  
  _protected_
- `Trail>> ASSET_STORE`
- `return ASSET_STORE`
- `Trail cached`
- `return cached`
- `SoftReference<Trail> cachedPacket`  
  _protected_
- `Trail> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `Edge end`  
  _protected_
- `Vector2i frameSize`
- `String id`  
  _protected_
- `IntersectionHighlight intersectionHighlight`  
  _protected_
- `int lifeSpan`  
  _protected_
- `float lightInfluence`  
  _protected_
- `Trail packet`
- `return packet`
- `FXRenderMode renderMode`  
  _protected_
- `float roll`  
  _protected_
- `boolean smooth`  
  _protected_
- `Edge start`  
  _protected_
- `String texture`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `Animation getAnimation()`  
  _public_
- **method** `Trail> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `Trail>> getAssetStore()`
- **ctor** `getAssetStore(Trail.class)`
- **method** `Edge getEnd()`  
  _public_
- **ctor** `getFrameLifeSpan()`
- **ctor** `getFrameRange()`
- **ctor** `getFrameSize()`
- **method** `String getId()`  
  _public_
- **method** `IntersectionHighlight getIntersectionHighlight()`  
  _public_
- **method** `int getLifeSpan()`  
  _public_
- **method** `float getLightInfluence()`  
  _public_
- **method** `FXRenderMode getRenderMode()`  
  _public_
- **method** `float getRoll()`  
  _public_
- **method** `Edge getStart()`  
  _public_
- **method** `String getTexture()`  
  _public_
- **ctor** `if(this.start != null)`
- **ctor** `if(this.end != null)`
- **ctor** `if(this.animation != null)`
- **ctor** `if(frameSize != null)`
- **method** `boolean isSmooth()`  
  _public_
- **method** `Trail toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_
- **method** `public Trail(String id, String texture, FXRenderMode renderMode, IntersectionHighlight intersectionHighlight, int lifeSpan, float roll, float lightInfluence, boolean smooth, Edge start, Edge end, Animation animation)`
- **method** `new Trail()`
- **method** `protected Trail()`

