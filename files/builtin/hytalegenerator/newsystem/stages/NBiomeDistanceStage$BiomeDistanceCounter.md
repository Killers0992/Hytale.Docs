# builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage$BiomeDistanceCounter.java

- **Source:** `C:/Users/Kille/Downloads/HytaleServer.jar.src/com/hypixel/hytale/builtin/hytalegenerator/newsystem/stages/NBiomeDistanceStage$BiomeDistanceCounter.java`

## Types

### class `BiomeDistanceCounter`

```java
class BiomeDistanceCounter
```

#### Fields

- `NBiomeDistanceStage.BiomeDistanceEntry cachedEntry`
- `List<NBiomeDistanceStage.BiomeDistanceEntry> entries`  
  _final_
- `NBiomeDistanceStage.BiomeDistanceEntry entry`
- `return true`

#### Methods / Constructors

- **method** `void accountFor(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `add(entry)`
- **ctor** `BiomeDistanceEntry()`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry entry : this.entries)`
- **ctor** `for(NBiomeDistanceStage.BiomeDistanceEntry biomeDistanceEntry : this.entries)`
- **ctor** `if(entry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry != null && this.cachedEntry.biomeType == biomeType)`
- **ctor** `if(this.cachedEntry.distance_voxelGrid <= distance_voxelGrid)`
- **ctor** `if(biomeDistanceEntry.biomeType == biomeType)`
- **ctor** `if(biomeDistanceEntry.distance_voxelGrid <= distance_voxelGrid)`
- **method** `boolean isCloserThanCounted(@Nonnull BiomeType biomeType, double distance_voxelGrid)`
- **ctor** `return(distance_voxelGrid < entry.distance_voxelGrid)`

