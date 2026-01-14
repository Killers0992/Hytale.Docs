# server/core/universe/world/worldmap/WorldMapManager.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/WorldMapManager.java`

## Types

### class `WorldMapManager`

```java
public class WorldMapManager extends TickingThread /* */
```

#### Fields

- `boolean after`
- `boolean before`
- `CodecMapCodec<MarkerReference> CODEC`  
  _final_
- `BuilderCodec<PlayerMarkerReference> CODEC`  
  _final_
- `PlayerConfigData data`
- `PlayerConfigData data`
- `float DEFAULT_UNLOAD_DELAY`  
  _final_
- `return false`
- `CompletableFuture<MapImage> future`
- `return future`
- `CompletableFuture<MapImage> gen`
- `return gen`
- `Long2ObjectConcurrentHashMap<CompletableFuture<MapImage>> generating`  
  _final_
- `IWorldMap generator`  
  _private_
- `CompletableFuture<Void> generatorLoaded`  
  _private_
- `return holder`
- `int i`
- `MapImage image`
- `MapImage image`  
  _final_
- `int IMAGE_KEEP_ALIVE`  
  _final_
- `Long2ObjectConcurrentHashMap<ImageEntry> images`  
  _final_
- `int imagesCount`
- `int imageSize`
- `int index`
- `AtomicInteger keepAlive`  
  _final_
- `HytaleLogger logger`  
  _final_
- `LongOpenHashSet longOpenHashSet`
- `LongOpenHashSet longOpenHashSet`
- `String markerId`  
  _private_
- `MarkerProvider> markerProviders`
- `return newImage`
- `MapMarker[] newWorldMapMarkers`
- `return null`
- `return null`
- `ImageEntry pair`
- `ImageEntry pair`
- `PlayerWorldData perWorldData`
- `PlayerWorldData perWorldData`
- `UUID player`  
  _private_
- `Player player`
- `Player playerComponent`
- `Player playerComponent`
- `PlayerRef playerRef`
- `List<Player> players`
- `MapMarker> pointsOfInterest`
- `int toRemoveSize`
- `return true`
- `float unloadDelay`  
  _private_
- `UUIDComponent uuidComponent`
- `int viewRadius`
- `World world`  
  _final_
- `String world`  
  _private_
- `String world`
- `String world`
- `World world`
- `MapMarker[] worldMapMarkers`
- `MapMarker[] worldMapMarkers`
- `WorldMapSettings worldMapSettings`  
  _private_

#### Methods / Constructors

- **ctor** `add(index)`
- **ctor** `add(index)`
- **method** `void addMarkerProvider(@Nonnull String key, @Nonnull MarkerProvider provider)`  
  _public_
- **ctor** `arraycopy(worldMapMarkers, 0, newWorldMapMarkers, 0, index)`
- **ctor** `arraycopy(worldMapMarkers, index + 1, newWorldMapMarkers, index, newWorldMapMarkers.length - index)`
- **method** `new AtomicInteger()`
- **ctor** `build()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **ctor** `clear()`
- **method** `void clearImages()`  
  _public_
- **method** `void clearImagesInChunks(@Nonnull LongSet chunkIndices)`  
  _public_
- **method** `new CodecMapCodec()`
- **ctor** `complete(null)`
- **ctor** `completedFuture(image)`
- **method** `PlayerMarkerReference createPlayerMarker(@Nonnull Ref<EntityStore> playerRef, @Nonnull MapMarker marker, @Nonnull ComponentAccessor<EntityStore> componentAccessor)`  
  _static_
- **ctor** `for(Player player : players)`
- **ctor** `for(int i = 0; i < worldMapMarkers.length; i++)`
- **ctor** `forEach(index -> { /* */ this.images.remove(index)`
- **method** `void generate()`  
  _public_
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **ctor** `get(index)`
- **method** `IWorldMap getGenerator()`  
  _public_
- **method** `CompletableFuture<MapImage> getImageAsync(int x, int z)`  
  _public_
- **method** `CompletableFuture<MapImage> getImageAsync(long index)`  
  _public_
- **method** `MapImage getImageIfInMemory(int x, int z)`  
  _public_
- **method** `MapImage getImageIfInMemory(long index)`  
  _public_
- **method** `String getMarkerId()`
- **method** `String getMarkerId()`  
  _public_
- **method** `MarkerProvider> getMarkerProviders()`
- **ctor** `getName()`
- **ctor** `getPerWorldData(worldName)`
- **method** `UUID getPlayer()`  
  _public_
- **ctor** `getPlayer(this.player)`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayers()`
- **method** `MapMarker> getPointsOfInterest()`
- **method** `World getWorld()`  
  _public_
- **ctor** `getWorld()`
- **ctor** `getWorld()`
- **ctor** `getWorldMapMarkers()`
- **ctor** `getWorldMapMarkers()`
- **ctor** `getWorldMapSettings()`
- **method** `WorldMapSettings getWorldMapSettings()`  
  _public_
- **ctor** `if(this.generator != null)`
- **ctor** `if(generator != null)`
- **ctor** `if(this.unloadDelay <= 0.0F)`
- **ctor** `if(toRemoveSize > 0)`
- **ctor** `if(before != after)`
- **ctor** `if(after)`
- **ctor** `if(playerRef != null)`
- **ctor** `if(world == null)`
- **method** `public ImageEntry(MapImage image)`
- **method** `boolean isIdle()`  
  _protected_
- **method** `boolean isWorldMapEnabled()`  
  _public_
- **method** `boolean isWorldMapImageVisibleToAnyPlayer(@Nonnull List<Player> players, long imageIndex, @Nonnull WorldMapSettings settings)`  
  _static_
- **ctor** `log("Generating Points of Interest...")`
- **ctor** `log("Finished Generating Points of Interest!")`
- **ctor** `log("World map disabled!")`
- **ctor** `log("Unloading world map image: %s", value)`
- **ctor** `log("Cleaned %s world map images from memory, with %s images remaining in memory.", toRemoveSize, imagesCount - toRemoveSize)`
- **method** `new LongOpenHashSet()`
- **method** `new LongOpenHashSet()`
- **method** `void onShutdown()`  
  _protected_
- **method** `private PlayerMarkerReference()`
- **method** `public PlayerMarkerReference(@Nonnull UUID player, @Nonnull String world, @Nonnull String markerId)`
- **ctor** `put(key, provider)`
- **ctor** `put(index, future)`
- **ctor** `remove(value)`
- **ctor** `remove(index)`
- **method** `void remove()`
- **method** `void remove()`  
  _public_
- **ctor** `removeMarkerFromData(data, world, this.markerId)`
- **ctor** `removeMarkerFromData(data, world, this.markerId)`
- **method** `MapMarker removeMarkerFromData(@Nonnull PlayerConfigData data, @Nonnull String worldName, @Nonnull String markerId)`  
  _static_
- **ctor** `removeMarkerFromOfflinePlayer()`
- **method** `void removeMarkerFromOfflinePlayer()`  
  _private_
- **ctor** `removeMarkerFromOnlinePlayer(playerComponent)`
- **method** `void removeMarkerFromOnlinePlayer(@Nonnull Player player)`  
  _private_
- **ctor** `sendSettings()`
- **ctor** `sendSettings()`
- **method** `void sendSettings()`  
  _public_
- **ctor** `sendSettings(this.world)`
- **ctor** `set(60)`
- **method** `void setGenerator(@Nullable IWorldMap generator)`  
  _public_
- **ctor** `setWorldMapMarkers(newWorldMapMarkers)`
- **ctor** `shouldTick()`
- **method** `boolean shouldTick()`  
  _public_
- **ctor** `shouldTick()`
- **ctor** `shutdown()`
- **ctor** `size()`
- **ctor** `size()`
- **ctor** `start()`
- **ctor** `stop()`
- **ctor** `thenAcceptAsync(pointsOfInterest -> { /* */ this.pointsOfInterest.putAll(pointsOfInterest)`
- **method** `void tick(float dt)`  
  _protected_
- **ctor** `tick(dt)`
- **ctor** `unloadImages()`
- **method** `void unloadImages()`  
  _public_
- **method** `void update(World param1World, GameplayConfig param1GameplayConfig, WorldMapTracker param1WorldMapTracker, int param1Int1, int param1Int2, int param1Int3)`
- **ctor** `updateTickingState(before)`
- **method** `void updateTickingState(boolean before)`  
  _public_
- **method** `public WorldMapManager(@Nonnull World world)`

### interface `MarkerReference`

```java
static interface MarkerReference
```

#### Fields

- `CodecMapCodec<MarkerReference> CODEC`  
  _final_

#### Methods / Constructors

- **method** `new CodecMapCodec()`
- **method** `String getMarkerId()`
- **method** `void remove()`

### class `PlayerMarkerReference`

```java
static class PlayerMarkerReference implements MarkerReference /* */
```

#### Fields

- `BuilderCodec<PlayerMarkerReference> CODEC`  
  _final_
- `PlayerConfigData data`
- `PlayerConfigData data`
- `return holder`
- `int i`
- `int index`
- `String markerId`  
  _private_
- `MapMarker[] newWorldMapMarkers`
- `return null`
- `return null`
- `PlayerWorldData perWorldData`
- `UUID player`  
  _private_
- `Player player`
- `Player playerComponent`
- `PlayerRef playerRef`
- `String world`  
  _private_
- `String world`
- `String world`
- `MapMarker[] worldMapMarkers`

#### Methods / Constructors

- **ctor** `arraycopy(worldMapMarkers, 0, newWorldMapMarkers, 0, index)`
- **ctor** `arraycopy(worldMapMarkers, index + 1, newWorldMapMarkers, index, newWorldMapMarkers.length - index)`
- **ctor** `build()`
- **ctor** `for(int i = 0; i < worldMapMarkers.length; i++)`
- **method** `String getMarkerId()`  
  _public_
- **ctor** `getName()`
- **ctor** `getPerWorldData(worldName)`
- **method** `UUID getPlayer()`  
  _public_
- **ctor** `getPlayer(this.player)`
- **ctor** `getPlayerConfigData()`
- **ctor** `getPlayerConfigData()`
- **ctor** `getWorld()`
- **ctor** `getWorldMapMarkers()`
- **ctor** `if(playerRef != null)`
- **ctor** `if(world == null)`
- **method** `private PlayerMarkerReference()`
- **method** `public PlayerMarkerReference(@Nonnull UUID player, @Nonnull String world, @Nonnull String markerId)`
- **method** `void remove()`  
  _public_
- **ctor** `removeMarkerFromData(data, world, this.markerId)`
- **ctor** `removeMarkerFromData(data, world, this.markerId)`
- **method** `MapMarker removeMarkerFromData(@Nonnull PlayerConfigData data, @Nonnull String worldName, @Nonnull String markerId)`  
  _static_
- **ctor** `removeMarkerFromOfflinePlayer()`
- **method** `void removeMarkerFromOfflinePlayer()`  
  _private_
- **ctor** `removeMarkerFromOnlinePlayer(playerComponent)`
- **method** `void removeMarkerFromOnlinePlayer(@Nonnull Player player)`  
  _private_
- **ctor** `setWorldMapMarkers(newWorldMapMarkers)`

### class `ImageEntry`

```java
static class ImageEntry
```

#### Fields

- `MapImage image`  
  _final_
- `AtomicInteger keepAlive`  
  _final_

#### Methods / Constructors

- **method** `new AtomicInteger()`
- **method** `public ImageEntry(MapImage image)`

### interface `MarkerProvider`

```java
static interface MarkerProvider
```

#### Methods / Constructors

- **method** `void update(World param1World, GameplayConfig param1GameplayConfig, WorldMapTracker param1WorldMapTracker, int param1Int1, int param1Int2, int param1Int3)`

