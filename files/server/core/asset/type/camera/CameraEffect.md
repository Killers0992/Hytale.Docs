# server/core/asset/type/camera/CameraEffect.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/camera/CameraEffect.java`

## Types

### class `CameraEffect`

```java
abstract class CameraEffect implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, CameraEffect>> /* */
```

#### Fields

- `CameraEffect>> ASSET_STORE`
- `return ASSET_STORE`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `CameraEffect> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `new CameraShakeEffect()`
- **method** `new CameraShakeEffect()`
- **method** `CameraShakeEffect createCameraShakePacket()`  
  _abstract_
- **method** `CameraShakeEffect createCameraShakePacket(float paramFloat)`  
  _abstract_
- **method** `CameraShakeEffect createCameraShakePacket()`  
  _public_
- **method** `CameraShakeEffect createCameraShakePacket(float intensityContext)`  
  _public_
- **method** `CameraEffect> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `CameraEffect>> getAssetStore()`
- **ctor** `getAssetStore(CameraEffect.class)`
- **method** `String getId()`  
  _public_
- **method** `public MissingCameraEffect(@Nonnull String id)`
- **method** `String toString()`  
  _public_

### class `MissingCameraEffect`

```java
static class MissingCameraEffect extends CameraEffect /* */
```

#### Methods / Constructors

- **method** `new CameraShakeEffect()`
- **method** `new CameraShakeEffect()`
- **method** `CameraShakeEffect createCameraShakePacket()`  
  _public_
- **method** `CameraShakeEffect createCameraShakePacket(float intensityContext)`  
  _public_
- **method** `public MissingCameraEffect(@Nonnull String id)`
- **method** `String toString()`  
  _public_

