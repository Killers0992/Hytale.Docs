# server/core/universe/world/worldmap/markers/RespawnMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/markers/RespawnMarkerProvider.java`

## Types

### class `RespawnMarkerProvider`

```java
public class RespawnMarkerProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `int i`
- `RespawnMarkerProvider INSTANCE`  
  _final_
- `String respawnPointName`
- `Vector3i respawnPointPosition`
- `PlayerRespawnPointData[] respawnPoints`
- `WorldMapConfig worldMapConfig`

#### Methods / Constructors

- **ctor** `addRespawnMarker(tracker, playerChunkX, playerChunkZ, respawnPoints[i], i)`
- **method** `void addRespawnMarker(@Nonnull WorldMapTracker tracker, int playerChunkX, int playerChunkZ, @Nonnull PlayerRespawnPointData respawnPoint, int index)`  
  _static_
- **ctor** `for(int i = 0; i < respawnPoints.length; i++)`
- **ctor** `getBlockPosition()`
- **ctor** `getName()`
- **ctor** `getRespawnPoints()`
- **ctor** `getWorldMapConfig()`
- **method** `new RespawnMarkerProvider()`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

