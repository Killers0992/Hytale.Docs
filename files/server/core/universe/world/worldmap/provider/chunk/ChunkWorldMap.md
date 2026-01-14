# server/core/universe/world/worldmap/provider/chunk/ChunkWorldMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/provider/chunk/ChunkWorldMap.java`

## Types

### class `ChunkWorldMap`

```java
public class ChunkWorldMap implements IWorldMap /* */
```

#### Fields

- `CompletableFuture[] arrayOfCompletableFuture`
- `ImageBuilder builder`
- `int futureIndex`
- `ChunkWorldMap INSTANCE`  
  _final_
- `LongIterator iterator`
- `UpdateWorldMapSettings settingsPacket`
- `WorldMap worldMap`
- `return worldMap`

#### Methods / Constructors

- **method** `new ChunkWorldMap()`
- **ctor** `for(CompletableFuture<ImageBuilder> future : futures)`
- **method** `CompletableFuture<WorldMap> generate(World world, int imageWidth, int imageHeight, @Nonnull LongSet chunksToGenerate)`  
  _public_
- **method** `MapMarker>> generatePointsOfInterest(World world)`
- **ctor** `getNow(null)`
- **method** `WorldMapSettings getWorldMapSettings()`  
  _public_
- **ctor** `if(builder != null)`
- **ctor** `iterator()`
- **ctor** `thenApply(unused -> { /* */ WorldMap worldMap = new WorldMap(futures.length)`
- **method** `new UpdateWorldMapSettings()`
- **method** `new WorldMapSettings(null, 3.0F, 2.0F, 3, 32, settingsPacket)`

