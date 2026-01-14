# server/core/asset/type/gameplay/PlayerConfig.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/asset/type/gameplay/PlayerConfig.java`

## Types

### class `PlayerConfig`

```java
public class PlayerConfig
```

#### Fields

- `BuilderCodec<PlayerConfig> CODEC`  
  _final_
- `String hitboxCollisionConfigId`  
  _protected_
- `int hitboxCollisionConfigIndex`  
  _protected_
- `int maxDeployableEntities`  
  _protected_
- `String movementConfigId`  
  _protected_
- `int movementConfigIndex`  
  _protected_
- `String repulsionConfigId`  
  _protected_
- `int repulsionConfigIndex`  
  _protected_

#### Methods / Constructors

- **ctor** `build()`
- **method** `int getHitboxCollisionConfigIndex()`  
  _public_
- **ctor** `getIndexOrDefault(playerConfig.hitboxCollisionConfigId, -1)`
- **ctor** `getIndexOrDefault(playerConfig.repulsionConfigId, -1)`
- **ctor** `getIndexOrDefault(playerConfig.movementConfigId, 0)`
- **method** `int getMaxDeployableEntities()`  
  _public_
- **method** `String getMovementConfigId()`  
  _public_
- **method** `int getMovementConfigIndex()`  
  _public_
- **method** `int getRepulsionConfigIndex()`  
  _public_

