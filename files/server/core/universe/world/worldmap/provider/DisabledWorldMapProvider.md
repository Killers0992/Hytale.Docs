# server/core/universe/world/worldmap/provider/DisabledWorldMapProvider.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/core/universe/world/worldmap/provider/DisabledWorldMapProvider.java`

## Types

### class `DisabledWorldMapProvider`

```java
public class DisabledWorldMapProvider implements IWorldMapProvider /* */
```

#### Fields

- `BuilderCodec<DisabledWorldMapProvider> CODEC`  
  _final_
- `String ID`  
  _final_
- `IWorldMap INSTANCE`  
  _final_

#### Methods / Constructors

- **ctor** `build()`
- **method** `new DisabledWorldMap()`
- **method** `CompletableFuture<WorldMap> generate(World world, int imageWidth, int imageHeight, LongSet chunksToGenerate)`  
  _public_
- **method** `MapMarker>> generatePointsOfInterest(World world)`
- **method** `IWorldMap getGenerator(World world)`  
  _public_
- **method** `WorldMapSettings getWorldMapSettings()`  
  _public_
- **method** `String toString()`  
  _public_

### class `DisabledWorldMap`

```java
static class DisabledWorldMap implements IWorldMap
```

#### Fields

- `IWorldMap INSTANCE`  
  _final_

#### Methods / Constructors

- **method** `new DisabledWorldMap()`
- **method** `CompletableFuture<WorldMap> generate(World world, int imageWidth, int imageHeight, LongSet chunksToGenerate)`  
  _public_
- **method** `MapMarker>> generatePointsOfInterest(World world)`
- **method** `WorldMapSettings getWorldMapSettings()`  
  _public_

