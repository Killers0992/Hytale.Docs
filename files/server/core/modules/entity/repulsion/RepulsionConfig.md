# server/core/modules/entity/repulsion/RepulsionConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/modules/entity/repulsion/RepulsionConfig.java`

## Types

### class `RepulsionConfig`

```java
public class RepulsionConfig implements JsonAssetWithMap<String, IndexedLookupTableAssetMap<String, RepulsionConfig>>, NetworkSerializable<RepulsionConfig> /* */
```

#### Fields

- `RepulsionConfig>> ASSET_STORE`
- `return ASSET_STORE`
- `RepulsionConfig> CODEC`
- `AssetExtraInfo.Data data`  
  _protected_
- `String id`  
  _protected_
- `float maxForce`  
  _protected_
- `float minForce`  
  _protected_
- `int NO_REPULSION`  
  _final_
- `RepulsionConfig packet`
- `return packet`
- `float radius`  
  _protected_
- `ValidatorCache<String> VALIDATOR_CACHE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `RepulsionConfig> getAssetMap()`
- **ctor** `getAssetMap()`
- **method** `RepulsionConfig>> getAssetStore()`
- **ctor** `getAssetStore(RepulsionConfig.class)`
- **method** `String getId()`  
  _public_
- **method** `public RepulsionConfig()`
- **method** `public RepulsionConfig(String id)`
- **method** `public RepulsionConfig(@Nonnull RepulsionConfig repulsion)`
- **method** `public RepulsionConfig(float radius, float maxForce)`
- **method** `public RepulsionConfig(float radius, float minForce, float maxForce)`
- **method** `new RepulsionConfig()`
- **ctor** `this(repulsion.radius, repulsion.minForce, repulsion.maxForce)`
- **ctor** `this(radius, 0.0F, maxForce)`
- **method** `RepulsionConfig toPacket()`  
  _public_
- **method** `String toString()`  
  _public_

