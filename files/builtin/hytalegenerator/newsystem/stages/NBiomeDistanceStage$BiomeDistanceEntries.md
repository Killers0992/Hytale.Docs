# builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage$BiomeDistanceEntries.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage$BiomeDistanceEntries.java`

## Types

### class `BiomeDistanceEntries`

```java
public class BiomeDistanceEntries
```

#### Fields

- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `double smallestDistance`
- `return smallestDistance`

#### Methods / Constructors

- **method** `public BiomeDistanceEntries(@Nonnull List<NBiomeDistanceStage.BiomeDistanceEntry> entries)`
- **method** `double distanceToClosestOtherBiome(@Nonnull BiomeType thisBiome)`  
  _public_
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `min(smallestDistance, entry.distance_voxelGrid)`

