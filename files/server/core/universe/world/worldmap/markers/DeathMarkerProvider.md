# server/core/universe/world/worldmap/markers/DeathMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/markers/DeathMarkerProvider.java`

## Types

### class `DeathMarkerProvider`

```java
public class DeathMarkerProvider implements WorldMapManager.MarkerProvider
```

#### Fields

- `int deathDay`
- `List<PlayerDeathPositionData> deathPositions`
- `DeathMarkerProvider INSTANCE`  
  _final_
- `String markerId`
- `PlayerWorldData perWorldData`
- `Player player`
- `Transform transform`
- `WorldMapConfig worldMapConfig`

#### Methods / Constructors

- **ctor** `addDeathMarker(tracker, playerChunkX, playerChunkZ, deathPosition)`
- **method** `void addDeathMarker(@Nonnull WorldMapTracker tracker, int playerChunkX, int playerChunkZ, @Nonnull PlayerDeathPositionData deathPosition)`  
  _static_
- **method** `new DeathMarkerProvider()`
- **ctor** `for(PlayerDeathPositionData deathPosition : deathPositions)`
- **ctor** `getDay()`
- **ctor** `getDeathPositions()`
- **ctor** `getMarkerId()`
- **ctor** `getPlayer()`
- **ctor** `getTransform()`
- **ctor** `getWorldMapConfig()`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

