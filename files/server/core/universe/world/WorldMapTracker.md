# server/core/universe/world/WorldMapTracker.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/WorldMapTracker.java`

## Types

### class `WorldMapTracker`

```java
public class WorldMapTracker implements Tickable
```

### class `ZoneDiscoveryInfo`

```java
final class ZoneDiscoveryInfo extends Record
```

#### Fields

- `MapMarker[] addedMarkers`
- `List<List<MapChunk>> allLoadLists`
- `List<List<MapChunk>> allLoadLists`
- `List<List<MapChunk>> allUnloadLists`
- `boolean areAllLoaded`
- `long chunkCoordinates`
- `long chunkCoordinates`
- `long chunkCoordinates`
- `long chunkCoordinates`
- `int chunkMoveDistance`
- `List<MapChunk> chunksToSend`
- `int chunkX`
- `int chunkZ`
- `List<MapChunk> currentLoadList`
- `List<MapChunk> currentLoadList`
- `List<MapChunk> currentUnloadList`
- `Set<String> discoveredZones`
- `Set<String> discoveredZones`
- `Set<String> discoveredZones`
- `Set<String> discoveredZones`
- `String discoverySoundEventId`  
  _final_
- `boolean display`  
  _final_
- `double distance`
- `double distance`
- `int distanceSq`
- `float duration`  
  _final_
- `float fadeInDuration`  
  _final_
- `float fadeOutDuration`  
  _final_
- `return false`
- `return false`
- `return false`
- `return false`
- `return false`
- `int fullMapChunkSize`
- `int fullMapChunkSize`
- `int fullMapChunkSize`
- `CompletableFuture<MapImage> future`
- `CompletableFuture<MapImage> future`
- `CompletableFuture<MapImage> future`
- `String icon`  
  _final_
- `int imageSize`
- `int imageSize`
- `int imageSize`
- `LongIterator iterator`
- `LongIterator iterator`
- `boolean major`  
  _final_
- `int mapChunkX`
- `int mapChunkX`
- `int mapChunkX`
- `int mapChunkX`
- `int mapChunkZ`
- `int mapChunkZ`
- `int mapChunkZ`
- `int mapChunkZ`
- `MapMarker marker`
- `WorldMapManager.MarkerProvider> markerProviders`
- `int markerXBlock`
- `int markerZBlock`
- `return maxGeneration`
- `return maxGeneration`
- `boolean needsUpdate`
- `ObjectArrayList<MapChunk> objectArrayList`
- `ObjectArrayList<MapChunk> objectArrayList`
- `ObjectArrayList<MapChunk> objectArrayList`
- `ObjectArrayList<MapChunk> objectArrayList`
- `ObjectArrayList<ObjectArrayList<MapChunk>> objectArrayList1`
- `ObjectArrayList<ObjectArrayList<MapChunk>> objectArrayList1`
- `ObjectArrayList<ObjectArrayList<MapChunk>> objectArrayList1`
- `MapMarker oldMarker`
- `Position oldPosition`
- `UpdateWorldMap packet`
- `int packetSize`
- `int packetSize`
- `int packetSize`
- `int packetSize`
- `Player playerComponent`
- `PlayerRef playerRefComponent`
- `Vector3d position`
- `Ref<EntityStore> ref`
- `String regionName`  
  _final_
- `String[] removedMarkers`
- `boolean shouldBeVisible`
- `Store<EntityStore> store`
- `return true`
- `return true`
- `return true`
- `return true`
- `Box2D worldMapArea`
- `WorldMapManager worldMapManager`
- `UpdateWorldMapSettings worldMapSettingsPacket`
- `int x`
- `int xDiff`
- `int xDiff`
- `int z`
- `int zDiff`
- `int zDiff`
- `String zoneName`  
  _final_

#### Methods / Constructors

- **ctor** `abs(this.lastChunkX - playerChunkX)`
- **ctor** `abs(this.lastChunkZ - playerChunkZ)`
- **ctor** `abs(oldMarker.transform.orientation.yaw - markerYaw)`
- **ctor** `abs(x - chunkX)`
- **ctor** `abs(z - chunkZ)`
- **ctor** `add(markerId)`
- **ctor** `add(marker)`
- **ctor** `add(objectArrayList)`
- **ctor** `add(chunkCoordinates)`
- **ctor** `add(objectArrayList)`
- **ctor** `add(chunkCoordinates)`
- **ctor** `add(objectArrayList)`
- **ctor** `add(index)`
- **ctor** `add(zoneName)`
- **ctor** `addAll(zoneNames)`
- **ctor** `apply(markerId, markerName, param)`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clear()`  
  _public_
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearChunks(@Nonnull LongSet chunkIndices)`  
  _public_
- **method** `ZoneDiscoveryInfo clone()`  
  _public_
- **ctor** `contains(zoneName)`
- **method** `void copyFrom(@Nonnull WorldMapTracker worldMapTracker)`  
  _public_
- **method** `String discoverySoundEventId()`  
  _public_
- **method** `boolean discoverZone(@Nonnull World world, @Nonnull String zoneName)`  
  _public_
- **method** `boolean discoverZones(@Nonnull World world, @Nonnull Set<String> zoneNames)`  
  _public_
- **method** `boolean display()`  
  _public_
- **ctor** `distance(oldPosition.x, oldPosition.z, markerX, markerZ)`
- **method** `float duration()`  
  _public_
- **method** `boolean equals(Object o)`  
  _final_
- **method** `float fadeInDuration()`  
  _public_
- **method** `float fadeOutDuration()`  
  _public_
- **ctor** `floor(markerX)`
- **ctor** `floor(markerZ)`
- **ctor** `for(String removedMarkerId : this.tempToRemove)`
- **ctor** `for(List<MapChunk> unloadList : objectArrayList1)`
- **ctor** `for(List<MapChunk> unloadList : objectArrayList1)`
- **ctor** `for(int mapChunkX = MathUtil.floor(worldMapArea.min.x)`
- **ctor** `for(int mapChunkZ = MathUtil.floor(worldMapArea.min.y)`
- **ctor** `for(List<MapChunk> unloadList : objectArrayList1)`
- **ctor** `forEach(index -> { /* */ this.loaded.remove(index)`
- **ctor** `get(markerId)`
- **ctor** `get(chunkCoordinates)`
- **ctor** `getCompletedRadius()`
- **ctor** `getCompletedRadius()`
- **method** `String getCurrentBiomeName()`  
  _public_
- **method** `ZoneDiscoveryInfo getCurrentZone()`  
  _public_
- **ctor** `getDiscoveredZones()`
- **ctor** `getDiscoveredZones()`
- **ctor** `getDiscoveredZones()`
- **ctor** `getDiscoveredZones()`
- **method** `int getEffectiveViewRadius(@Nonnull World world)`  
  _public_
- **ctor** `getImageAsync(chunkCoordinates)`
- **ctor** `getImageAsync(chunkCoordinates)`
- **ctor** `getMarkerProviders()`
- **method** `Player getPlayer()`  
  _public_
- **method** `Predicate<PlayerRef> getPlayerMapFilter()`  
  _public_
- **ctor** `getPosition()`
- **ctor** `getReference()`
- **method** `MapMarker> getSentMarkers()`
- **ctor** `getStore()`
- **method** `Integer getViewRadiusOverride()`  
  _public_
- **ctor** `getWorldMapArea()`
- **ctor** `getWorldMapManager()`
- **method** `boolean hasDiscoveredZone(@Nonnull String zoneName)`  
  _private_
- **method** `int hashCode()`  
  _final_
- **method** `String icon()`  
  _public_
- **ctor** `if(worldMapArea == null)`
- **ctor** `if(this.updateTimer > 0.0F)`
- **ctor** `if(this.sentViewRadius != chunkViewRadius)`
- **ctor** `if(this.sentViewRadius < chunkViewRadius)`
- **ctor** `if(this.updateTimer > 0.0F)`
- **ctor** `if(oldMarker != null)`
- **ctor** `if(!needsUpdate)`
- **ctor** `if(!needsUpdate)`
- **ctor** `if(currentUnloadList == null)`
- **ctor** `if(packetSize < 10)`
- **ctor** `if(allUnloadLists == null)`
- **ctor** `if(objectArrayList1 != null)`
- **ctor** `if(future == null)`
- **ctor** `if(chunksToSend == null)`
- **ctor** `if(packetSize < fullMapChunkSize)`
- **ctor** `if(currentLoadList == null)`
- **ctor** `if(packetSize < fullMapChunkSize)`
- **ctor** `if(allLoadLists == null)`
- **ctor** `if(areAllLoaded)`
- **ctor** `if(areAllLoaded)`
- **ctor** `if(objectArrayList1 != null)`
- **ctor** `if(currentLoadList == null)`
- **ctor** `if(packetSize < fullMapChunkSize)`
- **ctor** `if(allLoadLists == null)`
- **ctor** `if(objectArrayList1 != null)`
- **ctor** `if(list != null)`
- **ctor** `if(ref == null)`
- **ctor** `if(this.viewRadiusOverride != null)`
- **ctor** `indexChunk(mapChunkX, mapChunkZ)`
- **ctor** `init(playerChunkX, playerChunkZ, this.sentViewRadius, chunkViewRadius)`
- **ctor** `intValue()`
- **method** `boolean isAllowTeleportToCoordinates()`  
  _public_
- **method** `boolean isAllowTeleportToMarkers()`  
  _public_
- **ctor** `iterator()`
- **ctor** `iterator()`
- **ctor** `loadImages(world, chunkViewRadius, playerChunkX, playerChunkZ, 20)`
- **method** `int loadImages(@Nonnull World world, int chunkViewRadius, int playerChunkX, int playerChunkZ, int maxGeneration)`  
  _private_
- **ctor** `loadWorldMap(world, worldMapArea, 20)`
- **method** `int loadWorldMap(@Nonnull World world, @Nonnull Box2D worldMapArea, int maxGeneration)`  
  _private_
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **ctor** `lock()`
- **method** `boolean major()`  
  _public_
- **ctor** `max(0, this.sentViewRadius - chunkMoveDistance)`
- **ctor** `next()`
- **ctor** `nextLong()`
- **ctor** `nextLong()`
- **method** `new ObjectArrayList(packetSize / 10)`
- **method** `new ObjectArrayList(packetSize / 10)`
- **method** `new ObjectArrayList(packetSize / fullMapChunkSize)`
- **method** `new ObjectArrayList(2621440 - 13 / fullMapChunkSize)`
- **method** `new ObjectArrayList(packetSize / fullMapChunkSize)`
- **method** `new ObjectArrayList()`
- **method** `new ObjectArrayList(packetSize / fullMapChunkSize)`
- **method** `new ObjectArrayList(packetSize / fullMapChunkSize)`
- **method** `new ObjectArrayList(packetSize / fullMapChunkSize)`
- **ctor** `processPendingReloadChunks(world)`
- **method** `void processPendingReloadChunks(@Nonnull World world)`  
  _private_
- **ctor** `put(markerId, marker)`
- **ctor** `put(chunkCoordinates, future)`
- **method** `String regionName()`  
  _public_
- **ctor** `remove(removedMarkerId)`
- **ctor** `remove()`
- **ctor** `remove()`
- **ctor** `remove(chunkCoordinates)`
- **ctor** `remove(index)`
- **ctor** `remove(zoneName)`
- **ctor** `removeAll(this.tempTestedMarkers)`
- **ctor** `removeAll(zoneNames)`
- **method** `void resetPlayerMarkersUpdateTimer()`  
  _public_
- **ctor** `return(this.clientHasWorldMapVisible || this.playerMarkersUpdateTimer < 0.0F)`
- **ctor** `return(distanceSq <= chunkViewRadius * chunkViewRadius)`
- **method** `void sendSettings(@Nonnull World world)`  
  _public_
- **ctor** `sendSettings(world)`
- **ctor** `sendSettings(world)`
- **ctor** `sendSettings(world)`
- **ctor** `sendSettings(world)`
- **ctor** `sendSettings(world)`
- **ctor** `sendSettings(world)`
- **method** `void setAllowTeleportToCoordinates(@Nonnull World world, boolean allowTeleportToCoordinates)`  
  _public_
- **method** `void setAllowTeleportToMarkers(@Nonnull World world, boolean allowTeleportToMarkers)`  
  _public_
- **method** `void setClientHasWorldMapVisible(boolean visible)`  
  _public_
- **ctor** `setDiscoveredZones(discoveredZones)`
- **ctor** `setDiscoveredZones(discoveredZones)`
- **ctor** `setDiscoveredZones(discoveredZones)`
- **ctor** `setDiscoveredZones(discoveredZones)`
- **method** `void setPlayerMapFilter(Predicate<PlayerRef> playerMapFilter)`  
  _public_
- **method** `void setViewRadiusOverride(@Nullable Integer viewRadiusOverride)`  
  _public_
- **method** `boolean shouldBeVisible(int chunkViewRadius, long chunkCoordinates)`  
  _public_
- **method** `return shouldBeVisible(chunkViewRadius, chunkX, chunkZ, x, z)`
- **method** `boolean shouldBeVisible(int chunkViewRadius, int chunkX, int chunkZ, int x, int z)`  
  _static_
- **method** `boolean shouldUpdatePlayerMarkers()`  
  _public_
- **method** `String toString()`  
  _final_
- **method** `void trySendMarker(int chunkViewRadius, int playerChunkX, int playerChunkZ, @Nonnull MapMarker marker)`  
  _public_
- **method** `void trySendMarker(int chunkViewRadius, int playerChunkX, int playerChunkZ, @Nonnull Vector3d markerPos, float markerYaw, @Nonnull String markerId, @Nonnull String markerDisplayName, @Nonnull T param, @Nonnull TriFunction<String, String, T, MapMarker> markerSupplier)`
- **ctor** `trySendMarker(chunkViewRadius, playerChunkX, playerChunkZ, markerPos.x, markerPos.z, markerYaw, markerId, markerDisplayName, param, markerSupplier)`
- **method** `void trySendMarker(int chunkViewRadius, int playerChunkX, int playerChunkZ, double markerX, double markerZ, float markerYaw, @Nonnull String markerId, @Nonnull String markerName, @Nonnull T param, @Nonnull TriFunction<String, String, T, MapMarker> markerSupplier)`
- **method** `boolean undiscoverZone(@Nonnull World world, @Nonnull String zoneName)`  
  _public_
- **method** `boolean undiscoverZones(@Nonnull World world, @Nonnull Set<String> zoneNames)`  
  _public_
- **ctor** `unloadImages(chunkViewRadius, playerChunkX, playerChunkZ)`
- **method** `void unloadImages(int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _private_
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **ctor** `unlock()`
- **method** `void updatePointsOfInterest(@Nonnull World world, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _private_
- **method** `void updateWorldMap(@Nonnull World world, float dt, @Nonnull WorldMapSettings worldMapSettings, int chunkViewRadius, int playerChunkX, int playerChunkZ)`  
  _private_
- **ctor** `writeUpdatePacket(unloadList)`
- **ctor** `writeUpdatePacket(unloadList)`
- **ctor** `writeUpdatePacket(unloadList)`
- **method** `void writeUpdatePacket(@Nullable List<MapChunk> list)`  
  _private_
- **ctor** `xOfChunkIndex(chunkCoordinates)`
- **ctor** `xOfChunkIndex(chunkCoordinates)`
- **ctor** `xOfChunkIndex(chunkCoordinates)`
- **ctor** `xOfChunkIndex(chunkCoordinates)`
- **ctor** `zOfChunkIndex(chunkCoordinates)`
- **ctor** `zOfChunkIndex(chunkCoordinates)`
- **ctor** `zOfChunkIndex(chunkCoordinates)`
- **ctor** `zOfChunkIndex(chunkCoordinates)`
- **method** `public ZoneDiscoveryInfo(@Nonnull String zoneName, @Nonnull String regionName, boolean display, @Nullable String discoverySoundEventId, @Nullable String icon, boolean major, float duration, float fadeInDuration, float fadeOutDuration)`
- **method** `new ZoneDiscoveryInfo(this.zoneName, this.regionName, this.display, this.discoverySoundEventId, this.icon, this.major, this.duration, this.fadeInDuration, this.fadeOutDuration)`
- **method** `String zoneName()`  
  _public_

