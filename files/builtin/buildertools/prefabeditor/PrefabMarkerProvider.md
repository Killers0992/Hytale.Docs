# builtin/buildertools/prefabeditor/PrefabMarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/buildertools/prefabeditor/PrefabMarkerProvider.java`

## Types

### class `PrefabMarkerProvider`

```java
public class PrefabMarkerProvider implements WorldMapManager.MarkerProvider
```

#### Fields

- `PrefabMarkerProvider INSTANCE`  
  _final_
- `MapMarker marker`
- `Player player`
- `PrefabEditSession session`
- `PrefabEditSessionManager sessionManager`

#### Methods / Constructors

- **ctor** `createPrefabMarker(metadata)`
- **ctor** `getPlayer()`
- **ctor** `getPrefabEditSessionManager()`
- **method** `new PrefabMarkerProvider()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(@Nonnull World world, @Nonnull GameplayConfig gameplayConfig, @Nonnull WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

