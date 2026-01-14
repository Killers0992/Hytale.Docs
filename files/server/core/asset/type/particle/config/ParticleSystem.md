# server/core/asset/type/particle/config/ParticleSystem.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/particle/config/ParticleSystem.java`

## Types

### class `ParticleSystem`

```java
public class ParticleSystem implements JsonAssetWithMap<String, DefaultAssetMap<String, ParticleSystem>>, NetworkSerializable<ParticleSystem> /* */
```

#### Fields

- `ParticleSystem>> ASSET_STORE`
- `return ASSET_STORE`
- `float boundingRadius`  
  _protected_
- `ParticleSystem cached`
- `return cached`
- `SoftReference<ParticleSystem> cachedPacket`  
  _private_
- `ParticleSystem> CODEC`
- `float cullDistance`  
  _protected_
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `boolean isImportant`  
  _protected_
- `float lifeSpan`  
  _protected_
- `ParticleSystem packet`
- `return packet`
- `ParticleSpawnerGroup[] spawners`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **ctor** `get()`
- **method** `ParticleSystem> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `ParticleSystem>> getAssetStore()`
- **ctor** `getAssetStore(ParticleSystem.class)`
- **method** `float getBoundingRadius()`  
  _public_
- **method** `float getCullDistance()`  
  _public_
- **method** `String getId()`  
  _public_
- **method** `float getLifeSpan()`  
  _public_
- **method** `ParticleSpawnerGroup[] getSpawners()`  
  _public_
- **ctor** `if(this.spawners != null && this.spawners.length > 0)`
- **method** `boolean isImportant()`  
  _public_
- **method** `public ParticleSystem(String id, float lifeSpan, ParticleSpawnerGroup[] spawners, float cullDistance, float boundingRadius, boolean isImportant)`
- **method** `protected ParticleSystem()`
- **method** `new ParticleSystem()`
- **method** `ParticleSystem toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

