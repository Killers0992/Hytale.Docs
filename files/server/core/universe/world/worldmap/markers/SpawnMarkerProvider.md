# server/core/universe/world/worldmap/markers/SpawnMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/markers/SpawnMarkerProvider.java`

## Types

### class `SpawnMarkerProvider`

```java
public class SpawnMarkerProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `SpawnMarkerProvider INSTANCE`  
  _final_
- `Player player`
- `Transform spawnPoint`
- `Vector3d spawnPosition`
- `WorldMapConfig worldMapConfig`

#### Methods / Constructors

- **ctor** `getPlayer()`
- **ctor** `getPosition()`
- **ctor** `getWorldMapConfig()`
- **method** `new SpawnMarkerProvider()`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

