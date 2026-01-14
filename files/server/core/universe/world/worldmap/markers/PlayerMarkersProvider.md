# server/core/universe/world/worldmap/markers/PlayerMarkersProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/markers/PlayerMarkersProvider.java`

## Types

### class `PlayerMarkersProvider`

```java
public class PlayerMarkersProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `PlayerMarkersProvider INSTANCE`  
  _final_
- `PlayerWorldData perWorldData`
- `Player player`
- `MapMarker[] worldMapMarkers`

#### Methods / Constructors

- **ctor** `getPlayer()`
- **ctor** `getWorldMapMarkers()`
- **method** `new PlayerMarkersProvider()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

