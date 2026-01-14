# server/core/asset/type/blockparticle/config/BlockParticleSet.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/blockparticle/config/BlockParticleSet.java`

## Types

### class `BlockParticleSet`

```java
public class BlockParticleSet implements JsonAssetWithMap<String, DefaultAssetMap<String, BlockParticleSet>>, NetworkSerializable<BlockParticleSet> /* */
```

#### Fields

- `BlockParticleSet>> ASSET_STORE`
- `return ASSET_STORE`
- `BlockParticleSet cached`
- `return cached`
- `SoftReference<BlockParticleSet> cachedPacket`  
  _private_
- `BlockParticleSet> CODEC`
- `Color color`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `BlockParticleSet packet`
- `return packet`
- `String> particleSystemIds`
- `Vector3f positionOffset`  
  _protected_
- `Direction rotationOffset`  
  _protected_
- `float scale`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **method** `public BlockParticleSet(String id, Color color, float scale, Vector3f positionOffset, Direction rotationOffset, Map<BlockParticleEvent, String> particleSystemIds)`
- **method** `new BlockParticleSet()`
- **method** `protected BlockParticleSet()`
- **ctor** `build()`
- **ctor** `get()`
- **method** `BlockParticleSet> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `BlockParticleSet>> getAssetStore()`
- **ctor** `getAssetStore(BlockParticleSet.class)`
- **method** `Color getColor()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `String> getParticleSystemIds()`
- **method** `Vector3f getPositionOffset()`  
  _public_
- **method** `Direction getRotationOffset()`  
  _public_
- **method** `float getScale()`  
  _public_
- **method** `BlockParticleSet toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

