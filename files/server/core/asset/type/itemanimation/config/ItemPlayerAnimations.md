# server/core/asset/type/itemanimation/config/ItemPlayerAnimations.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/itemanimation/config/ItemPlayerAnimations.java`

## Types

### class `ItemPlayerAnimations`

```java
public class ItemPlayerAnimations implements JsonAssetWithMap<String, DefaultAssetMap<String, ItemPlayerAnimations>>, NetworkSerializable<ItemPlayerAnimations> /* */
```

#### Fields

- `ItemAnimation> animations`
- `ItemPlayerAnimations>> ASSET_STORE`
- `return ASSET_STORE`
- `ItemPlayerAnimations cached`
- `return cached`
- `SoftReference<ItemPlayerAnimations> cachedPacket`  
  _private_
- `CameraSettings camera`  
  _protected_
- `Codec<String> CHILD_CODEC`  
  _final_
- `ItemPlayerAnimations> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String DEFAULT_ID`  
  _final_
- `String id`  
  _protected_
- `ItemPlayerAnimations packet`
- `return packet`
- `ItemPullbackConfig pullbackConfig`  
  _protected_
- `boolean useFirstPersonOverrides`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_
- `BuilderCodec<WiggleWeights> WIGGLE_WEIGHTS_CODEC`  
  _final_
- `WiggleWeights wiggleWeights`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `build()`
- **ctor** `emptyMap()`
- **ctor** `get()`
- **method** `ItemAnimation> getAnimations()`
- **method** `ItemPlayerAnimations> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ItemPlayerAnimations>> getAssetStore()`
- **ctor** `getAssetStore(ItemPlayerAnimations.class)`
- **method** `CameraSettings getCamera()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `WiggleWeights getWiggleWeights()`  
  _public_
- **method** `public ItemPlayerAnimations(String id, Map<String, ItemAnimation> animations, WiggleWeights wiggleWeights, CameraSettings camera, ItemPullbackConfig pullbackConfig, boolean useFirstPersonOverrides)`
- **method** `new ItemPlayerAnimations()`
- **method** `protected ItemPlayerAnimations()`
- **method** `ItemPlayerAnimations toPacket()`  
  _public_
- **ctor** `toPacket()`
- **ctor** `toPacket()`
- **method** `String toString()`  
  _public_

