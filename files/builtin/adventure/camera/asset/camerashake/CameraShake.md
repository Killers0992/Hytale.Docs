# builtin/adventure/camera/asset/camerashake/CameraShake.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/adventure/camera/asset/camerashake/CameraShake.java`

## Types

### class `CameraShake`

```java
public class CameraShake implements NetworkSerializable<CameraShake>, JsonAssetWithMap<String, IndexedAssetMap<String, CameraShake>> /* */
```

#### Fields

- `CameraShake>> ASSET_STORE`
- `return ASSET_STORE`
- `Codec<String> CHILD_ASSET_CODEC`  
  _final_
- `CameraShake> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `CameraShakeConfig firstPerson`  
  _protected_
- `String id`  
  _protected_
- `CameraShakeConfig thirdPerson`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `public CameraShake()`
- **method** `public CameraShake(@Nonnull String id)`
- **method** `CameraShake> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `CameraShake>> getAssetStore()`
- **ctor** `getAssetStore(CameraShake.class)`
- **method** `String getId()`  
  _public_
- **method** `CameraShake toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

