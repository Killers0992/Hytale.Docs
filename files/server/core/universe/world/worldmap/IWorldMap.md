# server/core/universe/world/worldmap/IWorldMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/IWorldMap.java`
- **Package:** `com.hypixel.hytale.server.core.universe.world.worldmap`

## Imports

- `com.hypixel.hytale.protocol.packets.worldmap.MapMarker`
- `com.hypixel.hytale.server.core.universe.world.map.WorldMap`
- `com.hypixel.hytale.server.core.universe.world.World`
- `it.unimi.dsi.fastutil.longs.LongSet`
- `java.util.concurrent.CompletableFuture`
- `java.util.Map`

## Types

### interface `IWorldMap`

```java
public interface IWorldMap
```

#### Methods / Constructors

- **method** `CompletableFuture<WorldMap> generate(World paramWorld, int paramInt1, int paramInt2, LongSet paramLongSet)`
- **method** `MapMarker>> generatePointsOfInterest(World paramWorld)`
- **method** `WorldMapSettings getWorldMapSettings()`
- **method** `void shutdown()`  
  _default_

