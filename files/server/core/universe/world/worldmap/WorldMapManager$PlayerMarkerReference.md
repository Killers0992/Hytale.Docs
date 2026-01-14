# server/core/universe/world/worldmap/WorldMapManager$PlayerMarkerReference.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/WorldMapManager$PlayerMarkerReference.java`

## Types

### class `PlayerMarkerReference`

```java
public class PlayerMarkerReference implements WorldMapManager.MarkerReference /* */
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

