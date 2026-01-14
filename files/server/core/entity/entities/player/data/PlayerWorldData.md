# server/core/entity/entities/player/data/PlayerWorldData.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/entity/entities/player/data/PlayerWorldData.java`

## Types

### class `PlayerWorldData`

```java
final class PlayerWorldData
```

#### Fields

- `BuilderCodec<PlayerWorldData> CODEC`  
  _final_
- `int DEATH_POSITIONS_COUNT_MAX`  
  _final_
- `List<PlayerDeathPositionData> deathPositions`  
  _private_
- `boolean firstSpawn`  
  _private_
- `SavedMovementStates lastMovementStates`  
  _private_
- `Transform lastPosition`  
  _private_
- `PlayerConfigData playerConfigData`  
  _transient_
- `PlayerRespawnPointData[] respawnPoints`  
  _private_
- `MapMarker[] worldMapMarkers`  
  _private_

#### Methods / Constructors

- **method** `void addLastDeath(@Nonnull String markerId, @Nonnull Transform transform, int deathDay)`  
  _public_
- **ctor** `build()`
- **method** `List<PlayerDeathPositionData> getDeathPositions()`  
  _public_
- **method** `SavedMovementStates getLastMovementStates()`  
  _public_
- **method** `Transform getLastPosition()`  
  _public_
- **method** `PlayerRespawnPointData[] getRespawnPoints()`  
  _public_
- **method** `MapMarker[] getWorldMapMarkers()`  
  _public_
- **ctor** `if(save)`
- **method** `boolean isFirstSpawn()`  
  _public_
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **ctor** `markChanged()`
- **method** `new ObjectArrayList()`
- **ctor** `PlayerWorldData(@Nonnull PlayerConfigData playerConfigData)`
- **method** `private PlayerWorldData()`
- **ctor** `removeFirst()`
- **method** `void removeLastDeath(@Nonnull String markerId)`  
  _public_
- **method** `new SavedMovementStates(lastMovementStates.flying)`
- **method** `void setFirstSpawn(boolean firstSpawn)`  
  _public_
- **method** `void setLastMovementStates(@Nonnull MovementStates lastMovementStates, boolean save)`  
  _public_
- **ctor** `setLastMovementStates_internal(lastMovementStates)`
- **method** `void setLastMovementStates_internal(@Nonnull MovementStates lastMovementStates)`  
  _private_
- **method** `void setLastPosition(@Nonnull Transform lastPosition)`  
  _public_
- **method** `void setPlayerConfigData(@Nonnull PlayerConfigData playerConfigData)`  
  _public_
- **method** `void setRespawnPoints(@Nonnull PlayerRespawnPointData[] respawnPoints)`  
  _public_
- **method** `void setWorldMapMarkers(MapMarker[] worldMapMarkers)`  
  _public_

