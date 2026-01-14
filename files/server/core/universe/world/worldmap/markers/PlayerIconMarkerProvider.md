# server/core/universe/world/worldmap/markers/PlayerIconMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/markers/PlayerIconMarkerProvider.java`

## Types

### class `PlayerIconMarkerProvider`

```java
public class PlayerIconMarkerProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `int chunkDiffX`
- `int chunkDiffZ`
- `int chunkDistSq`
- `int chunkViewRadiusSq`
- `PlayerIconMarkerProvider INSTANCE`  
  _final_
- `int otherChunkX`
- `int otherChunkZ`
- `Transform otherPlayerTransform`
- `Vector3d otherPos`
- `Player player`
- `Predicate<PlayerRef> playerMapFilter`
- `WorldMapConfig worldMapConfig`

#### Methods / Constructors

- **ctor** `getPlayer()`
- **ctor** `getPlayerMapFilter()`
- **ctor** `getPosition()`
- **ctor** `getTransform()`
- **ctor** `getWorldMapConfig()`
- **method** `new PlayerIconMarkerProvider()`
- **ctor** `resetPlayerMarkersUpdateTimer()`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

