# server/core/modules/entity/hitboxcollision/HitboxCollisionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/hitboxcollision/HitboxCollisionConfig.java`

## Types

### class `HitboxCollisionConfig`

```java
public class HitboxCollisionConfig implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, HitboxCollisionConfig>>, NetworkSerializable<HitboxCollisionConfig> /* */
```

#### Fields

- `HitboxCollisionConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `HitboxCollisionConfig> CODEC`
- `CollisionType collisionType`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `int NO_HITBOX`  
  _final_
- `HitboxCollisionConfig packet`
- `return packet`
- `float softOffsetRatio`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `HitboxCollisionConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `HitboxCollisionConfig>> getAssetStore()`
- **ctor** `getAssetStore(HitboxCollisionConfig.class)`
- **method** `CollisionType getCollisionType()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `float getSoftOffsetRatio()`  
  _public_
- **method** `public HitboxCollisionConfig(String id)`
- **method** `new HitboxCollisionConfig()`
- **method** `public HitboxCollisionConfig()`
- **method** `HitboxCollisionConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

