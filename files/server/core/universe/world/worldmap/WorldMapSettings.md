# server/core/universe/world/worldmap/WorldMapSettings.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/WorldMapSettings.java`

## Types

### class `WorldMapSettings`

```java
public class WorldMapSettings
```

#### Fields

- `WorldMapSettings DISABLED`  
  _final_
- `float imageScale`  
  _private_
- `UpdateWorldMapSettings settingsPacket`  
  _private_
- `int viewRadiusMax`  
  _private_
- `int viewRadiusMin`  
  _private_
- `float viewRadiusMultiplier`  
  _private_
- `Box2D worldMapArea`  
  _private_

#### Methods / Constructors

- **method** `float getImageScale()`  
  _public_
- **method** `UpdateWorldMapSettings getSettingsPacket()`  
  _public_
- **method** `int getViewRadius(int viewRadius)`  
  _public_
- **method** `Box2D getWorldMapArea()`  
  _public_
- **method** `String toString()`  
  _public_
- **method** `new UpdateWorldMapSettings()`
- **method** `new WorldMapSettings()`
- **method** `public WorldMapSettings()`
- **method** `public WorldMapSettings(Box2D worldMapArea, float imageScale, float viewRadiusMultiplier, int viewRadiusMin, int viewRadiusMax, @Nonnull UpdateWorldMapSettings settingsPacket)`

