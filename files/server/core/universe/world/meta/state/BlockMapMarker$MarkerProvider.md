# server/core/universe/world/meta/state/BlockMapMarker$MarkerProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/meta/state/BlockMapMarker$MarkerProvider.java`

## Types

### class `MarkerProvider`

```java
public class MarkerProvider implements WorldMapManager.MarkerProvider /* */
```

#### Fields

- `MarkerProvider INSTANCE`  
  _final_
- `MapMarker marker`
- `BlockMapMarkersResource.BlockMapMarkerData markerData`
- `Long2ObjectMap<BlockMapMarkersResource.BlockMapMarkerData> markers`
- `ObjectIterator<BlockMapMarkersResource.BlockMapMarkerData> objectIterator`
- `Vector3i position`
- `BlockMapMarkersResource resource`
- `Transform transform`

#### Methods / Constructors

- **method** `new Direction(0.0F, 0.0F, 0.0F)`
- **ctor** `getMarkers()`
- **ctor** `getPosition()`
- **ctor** `hasNext()`
- **ctor** `iterator()`
- **method** `new MarkerProvider()`
- **ctor** `next()`
- **method** `new Transform()`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, marker)`
- **method** `void update(World world, GameplayConfig gameplayConfig, WorldMapTracker tracker, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _public_

