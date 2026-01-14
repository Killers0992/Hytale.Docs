# server/core/entity/entities/player/data/PlayerRespawnPointData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/data/PlayerRespawnPointData.java`

## Types

### class `PlayerRespawnPointData`

```java
final class PlayerRespawnPointData
```

#### Fields

- `Vector3i blockPosition`  
  _private_
- `BuilderCodec<PlayerRespawnPointData> CODEC`  
  _final_
- `String name`  
  _private_
- `Vector3d respawnPosition`  
  _private_

#### Methods / Constructors

- **ctor** `build()`
- **method** `Vector3i getBlockPosition()`  
  _public_
- **method** `String getName()`  
  _public_
- **method** `Vector3d getRespawnPosition()`  
  _public_
- **method** `public PlayerRespawnPointData(@Nonnull Vector3i blockPosition, @Nonnull Vector3d respawnPosition, @Nonnull String name)`
- **method** `private PlayerRespawnPointData()`
- **method** `void setName(@Nonnull String name)`  
  _public_

