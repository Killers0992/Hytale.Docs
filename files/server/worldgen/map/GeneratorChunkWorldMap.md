# server/worldgen/map/GeneratorChunkWorldMap.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/server/worldgen/map/GeneratorChunkWorldMap.java`

## Types

### class `GeneratorChunkWorldMap`

```java
public class GeneratorChunkWorldMap extends ChunkWorldMap /* */
```

#### Fields

- `BiomeData biomeData`
- `BiomeData> biomeDataMap`
- `int biomeId`
- `WorldMap EMPTY`  
  _final_
- `Executor executor`  
  _final_
- `ChunkGenerator generator`  
  _final_
- `BiomeData old`
- `int seed`
- `UpdateWorldMapSettings settingsPacket`
- `UniquePrefabContainer.UniquePrefabEntry[] uniquePrefabs`
- `WorldMap worldMap`

#### Methods / Constructors

- **ctor** `exceptionally(t -> { /* */ throw new SkipSentryException(t)`
- **ctor** `for(UniquePrefabContainer.UniquePrefabEntry entry : uniquePrefabs)`
- **method** `MapMarker>> generatePointsOfInterest(@Nonnull World world)`
- **method** `public GeneratorChunkWorldMap(@Nonnull ChunkGenerator generator, @Nonnull Executor executor)`
- **ctor** `getId()`
- **ctor** `getPointsOfInterest()`
- **ctor** `getSeed()`
- **ctor** `getUniquePrefabs(seed)`
- **method** `WorldMapSettings getWorldMapSettings()`  
  _public_
- **ctor** `if(uniquePrefabs == null || uniquePrefabs.length == 0)`
- **ctor** `if(biomeId < 0 || biomeId > 32767)`
- **ctor** `if(old != null)`
- **method** `new IllegalArgumentException("Biome Id can't be < 0 || > 32767! BiomeId: " + biomeId)`
- **method** `new UpdateWorldMapSettings()`
- **method** `new WorldMap(0)`
- **method** `new WorldMap(0)`
- **method** `new WorldMapSettings(null, 3.0F, 2.0F, 3, 32, settingsPacket)`

